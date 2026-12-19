# Phase 6.1 Research: Dynamic LOD Temporal Stability, ReSTIR PT/DI, NRD & DLSS 4.5 RR

This document presents a line-by-line root-cause audit of why `Auto LOD` (`0` key) currently breaks temporal stability in MaksimEngine `v0.4.0`, a critical evaluation of *Real-Time Level-of-Detail Rendering with ReSTIR* (Wang et al., SIGGRAPH 2026), and the complete Phase 6.1 temporal-stability stack and automated test specification.

See [Phase 6.1 Overview](README.md) and [Task 8 Stability Audit](task-8.md) for the implemented fixes and verified 25/25 `VKE_LOD_STABILITY_AUDIT` results. The source line references in Section 1 document the pre-fix `v0.4.0` baseline.

---

## 1. Root-Cause Audit: The 7 Auto-LOD Breakage Cascades in `v0.4.0`

Pressing `0` sets `manual_lod_override = -1` (`demo/main.cpp:305, 791`). Whenever camera motion causes **even a single instance** anywhere in the scene to switch `lod` or `rtLod` between frame `t-1` and frame `t`, **seven distinct failure cascades** fire across the engine:

### Cascade 1 — Global `geometryKey` Includes `(lod, rtLod)` → Full-Screen History Wipe
- `demo/main.cpp:2727` hashes `e`, `mesh->model_handle`, **`lod`**, and **`rtLod`** into global `geometryKey`, copied into `scene.geometryKey` and `snapshot.geometryKey` (`demo/main.cpp:2863, 2873`, plus `snapshot.rtLod` from instance 0 at `:2857`).
- `src/renderer/temporal.cpp:326, 329` resets `state.history.resetPending = true` whenever `geometryKey` OR `rtLod` changes.
- **Full-screen blast radius** (even when 99.9% of pixels belong to unchanged instances):
  - **DLSS 4.5 RR (`preset F`) & DLSS-SR/DLAA:** `src/renderer/reconstruction.cpp:774` sets `constants.reset = eTrue` → **100% full-screen neural history wipe** → visible 1-spp flash + re-convergence wave.
  - **NVIDIA NRD (`RELAX`/`REBLUR`):** `src/renderer/engine.cpp:826-827` → `src/renderer/nrd_denoiser.cpp:747, 780` forces `AccumulationMode::CLEAR_AND_RESTART` → **100% full-screen denoiser wipe**.
  - **Hi-Z Occlusion:** `src/renderer/occlusion.hpp:19` requires `rasterLod` and `geometryKey` equality → demotes Hi-Z from `Predict + recover` to `Single` pass (`occlusion.cpp:88-94`).
  - **GPU Timing:** `src/renderer/gpu_timing.cpp:130, 134` resets RT timing windows.

### Cascade 2 — Global ReSTIR PT, ReSTIR DI, 22 MiB ReSTIR-PG & Light Alias Resets
- `src/renderer/restir_pt.cpp:585-599` and `src/renderer/restir_full.cpp:211-217` hash `{identity.x, identity.y, identity.z /*rasterLod*/, work.x /*rtLod*/}` into `frame.geometry`.
- `restir_pt.cpp:766, 789` and `restir_full.cpp:242, 246` set `pt.flags.y = 0` / `di.flags.y = 0`, globally wiping 100% of PT and DI temporal reservoirs and dumping the entire viewport into `disoccQueue`.
- **22 MiB ReSTIR-PG Wipe (Hurts DLSS-RR Too!):** `restir_pt.cpp:745-747` calls `restir_pt_pg::mark_reset(state.pg)` → `vkCmdFillBuffer(0)` on the entire 22 MiB world-space 4-lobe vMF hash grid (`restir_pt_pg.cpp:123-135`). Because ReSTIR-PG is **world-space** (100% mesh/LOD-agnostic) and runs at elevated **`0.80` guiding weight under DLSS-RR** (`restir_pt.cpp:738-740`) where reservoir reuse is bypassed, wiping it spikes Bounce-0/1 GI variance under DLSS-RR for 10–20 frames for zero reason.
- **Redundant Vose Light Alias Rebuild:** `restir_pt.cpp:607-615` and `restir_full.cpp:288` hash `scene.geometryKey` into `aliasKey` / `srcLightKey`, forcing a full CPU Vose global + `32×12×16` local alias rebuild + upload + `pt_pack_fast_lights` dispatch on every LOD switch, even though emissive models are already locked to LOD 0 (`demo/main.cpp:2428`).

### Cascade 3 — Per-Instance `previousModel` & Valid-History Destruction
- `src/scene/scene.hpp:44-45` (`restore_previous`) and `:67` (`restore_previous_fast`) require:
  `match->identity.y == next.identity.y && match->identity.z == next.identity.z && match->work.x == next.work.x`.
- Any instance switching LOD sets `next.identity.w = 0` and overwrites `next.previousModel = next.model`:
  1. **Corrupts motion vectors on moving objects** (`deferred.comp:219-224`, `pt_wf_gbuffer.comp:361-367`), zeroing rigid velocity for 1 frame and causing DLSS-RR/NRD ghosting.
  2. **Hard-rejects 100% of pixels on the transitioning instance** in `pt_temporal.comp:86`, `pt_temporal_prep.comp:101, 112`, `restir_temporal_reuse.glsl:21`, and `deferred.comp:239`.

### Cascade 4 — Synchronous `vkDeviceWaitIdle` Stutters & `StaticSceneCache` CPU Thrash
- `demo/main.cpp:2572-2575` invalidates `StaticSceneCache` on **every camera frame** when `manual_lod_override < 0`, rebuilding all CPU instance arrays and bumping `tlasKey` even when `rtLod` didn't change (`demo/main.cpp:3047-3057`).
- `demo/main.cpp:2481` (`ensure_active_rt_lods`) executes `vkDeviceWaitIdle` + synchronous BLAS build/compaction (`asset_pool.cpp:444, 466`; `raytracing.cpp:245, 327`) causing multi-10 ms hard freezes on first LOD 1..5 use.
- `shaders/cull.comp:159` hardcodes `tan(radians(45.0) * 0.5)`, disagreeing with CPU SSE LOD calculation.

### Cascade 5 — The Lethal `_static` (`PT_NO_PREV_TLAS=1`) MIS Bias Trap
- **Critical hidden hazard discovered in `src/renderer/restir_pt.cpp:803-817`:**
  `useStaticTemporal` is enabled whenever `!dynamicSceneMotion && canSkipLightMap`, where `dynamicSceneMotion = history && (scene.motionKey != previous.motionKey || !reuseStaticPose)`.
- If global `geometryKey` is decoupled from LOD so `history` stays true during camera motion in a static scene (e.g., Sponza), `motionKey` and `poseKey` do **not** change → **`useStaticTemporal = true`** → dispatches `_static` shaders compiled with **`-DPT_NO_PREV_TLAS=1`**!
- Those shaders trace **both** forward and inverse temporal visibility shifts against `topLevelAS` only (ignoring `previousLevelAS`). When a surface switches RT LOD between `t-1` and `t`, tracing inverse visibility `T_{q→p}` from frame `t-1`'s `prevPos` against frame `t`'s *new-LOD* `topLevelAS` causes `prevPos` to self-intersect (`offsetRayOrigin` is only ~256 ULPs) → falsely marks `invValid = false` → **biases pairwise MIS (`mCur = 1.0` instead of `pCur / (pCur + pPrev)`) → bright firefly energy spikes!**
- **Mandatory Fix:** Track `rtTopologyChanged = (tlas[slot].builtKey != tlas[1 - slot].builtKey)` and force `useStaticTemporal = false` (bind `previousLevelAS`) on any frame where the active RT LOD/cluster cut changed!

### Cascade 6 — Remaining Shader `rasterLod` Rejections & Unwired Validity
- **Good news:** `pt_temporal.comp:124`, `pt_temporal_prep.comp:157`, `restir_temporal_reuse.glsl:52`, `restir_spatial*.comp`, and `ptCgnsCompatibility` (`pt_common.glsl:588-618`) **already ignore `rasterLod`** and match strictly on `(entity, material)` + plane/normal geometry!
- **Must fix:**
  - `shaders/deferred.comp:241` compares full `surface` (rejecting on `rasterLod` and submesh `owner.x`).
  - `shaders/pt_final_shade.comp:208` compares full `ptSurfaceIdentity` (rejecting Stagnancy EMA fallback on `rasterLod`).
  - `shaders/pt_wf_gbuffer.comp:350-351` writes constant `0` to `historyValidity`.
  - `tests/temporal_gpu_smoke.hpp:123` / `demo/main.cpp:340-342` assert that manual LOD `0 → 3` triggers a reset; split into a separate manual-jump test vs. continuous Auto-LOD zero-reset test.

### Cascade 7 — Coarse Normal Warping & Zero Shadow-Terminator Mitigation in PT/DI
- `meshlet_builder.hpp:53-55` omits vertex normals during simplification (`weights = {0.05f, 0.05f}` UV only), causing shading-normal jumps and UV stretch on LOD > 0.
- All PT and DI shaders (`pt_wf_sun.comp:62`, `pt_wf_di.comp:149, 236`, `pt_common.glsl:1045, 1092, 1302`, `restir_full.glsl`) **hard-clip `dot(primaryGeomN, L) <= 0`** with zero shadow-terminator mitigation (only legacy `deferred.comp:126-144` had a Hermite lift), producing harsh black polygonal stripes on curved low-LOD geometry.

---

## 2. Mode-by-Mode Analysis: DLSS 4.5 RR vs. NRD vs. Raw PT

| Rendering Mode | ReSTIR Reuse Active? | Primary Failure Modes After Global Resets Are Fixed (Discrete Whole-Mesh LODs) | How Phase 6.1 Cluster LOD Solves Them |
| :--- | :---: | :--- | :--- |
| **DLSS 4.5 RR (`preset F`)** | **NO** (`effectiveAblation = 1`, 32-cand initial RIS + `0.80` PG) | Guide steps (`depth`, `rrNormalRoughness`, `rrDiffuseAlbedo`/`SpecularAlbedo` UV drift); severe self-intersection blotches if Raster != RT LOD; faceted shadow terminators; ReSTIR-PG wipe. | Zero neural resets; ReSTIR-PG never wiped; `<= 0.5–1.0 px` unjittered CLOD + normal/UV weights keeps guides smooth; exact Raster==RT cut (CLAS) + Hanika/Chiang terminator fix eliminates blotches & faceting. |
| **NRD (`RELAX` / `REBLUR`)** | **YES** | Tight disocclusion gates (`RELAX depthThreshold = 0.005f` [0.5%], `REBLUR planeDistanceSensitivity = 0.010f`) drop 30–63 frames locally on coarse depth steps; ReSTIR geometric normal (`dot >= 0.85`) & plane rejection; `PT_NO_PREV_TLAS=1` MIS firefly bias. | Zero global clears; `< 0.5–1.0 px` cluster cut keeps $\Delta z \ll 0.5\%$ across transitions; `rtTopologyChanged` binds `previousLevelAS` preventing MIS bias; `< 1%` of pixels transition per frame. |
| **Raw ReSTIR PT / ReSTIR DI** | **YES** | Same as NRD minus NRD disocclusion, plus `pt_final_shade.comp:208` Stagnancy EMA `rasterLod` rejection & Bitterli initial-vis self-intersection when `Y` OFF. | Fixed EMA identity match; matched Raster==RT cut; emissive alias key decoupled from LOD; exact GRIS defensive MIS handles rare `rcPos` shifts unbiasedly. |

---

## 3. Critical Evaluation of Roadmap Item 2: Wang et al. (SIGGRAPH 2026)

### Verified Paper Details
- **Title:** *Real-Time Level-of-Detail Rendering with ReSTIR*
- **Authors:** Yu-Chen Wang, Markus Kettunen, Daqi Lin, Chris Wyman, Lifan Wu, Shuang Zhao (UC Irvine / NVIDIA / UIUC)
- **Venue:** ACM SIGGRAPH 2026 (**Best Paper Award Honorable Mention**), `DOI: 10.1145/3799902.3811100`
- **Resources:** [NVIDIA Research](https://research.nvidia.com/labs/rtr/publication/wang2026levelofdetail/) · [Official Falcor 8.0 Code](https://github.com/elite-sheep/ReSTIR-LoD)
- **Method:** Maps primary and reconnection vertices across differing LoD mesh topologies via a (non-invertible) UV partial bijection (`geometricLoDShift`) with a differential-area Jacobian ratio, coupled with scatter-based temporal resampling (`ScatterTemporalResampling`, extending Liu et al., SIGGRAPH 2025 *Reservoir Splatting*).

### Verdict: **DROP Full UV Scatter-Splatting from Phase 6.1** (Park as Telemetry-Gated Phase 7 Option)
1. **Zero benefit in flagship DLSS 4.5 RR (`preset F`) mode:** MaksimEngine bypasses ReSTIR temporal/spatial reuse (`effectiveAblation = 1`) under RR; Wang et al. does nothing for RR guide stability, motion vectors, or shadow terminators.
2. **Breaks the `64 B` cache-line-aligned `PtPackedReservoir` (`pt_common.glsl:38-49`):** Storing `(instanceId, uv)` for `x_k` bloats reservoirs to `80–96 B` (`+25–50%` PT bandwidth, `+200–400 MiB` VRAM at `3440×1440`) and requires building/traversing GPU 2D UV inverse-lookup acceleration structures that struggle with repeating/tiled architectural UVs (ubiquitous in Sponza).
3. **Conflicts with zero-atomic Split-Temporal gather:** MaksimEngine's deterministic gather pipeline (`pt_temporal_prep` + `pt_temporal_vis_resolve` + `pt_temporal_slow`, VGPR-capped `<= 96`) avoids atomic contention; forward Reservoir Splatting (Liu et al. 2025 / Hong et al. 2026) is already deferred to Phase 7.
4. **Sub-pixel Cluster LOD (`<= 0.5–1.0 px`) removes the root cause ~95% cheaper:** Wang et al. targets aggressive discrete/prefiltered LoDs where surfaces jump significantly. Under a `<= 0.5–1.0 px` unjittered Cluster LOD DAG with hysteresis, `< 1%` of pixels transition on any given frame, depth shifts stay well inside NRD's `0.5%` threshold, and rare secondary `rcPos` shifts on transitioning clusters reject cleanly via GRIS defensive MIS (100% unbiased, zero fireflies).
5. **What we DO adopt from Wang et al. (2026):** Decoupling temporal surface identity from mesh/LOD topology IDs (already present in MaksimEngine's PT/DI shaders, now fixed on the CPU and remaining shader paths).

---

## 4. Phase 6.1 Temporal Stability & Shadow-Terminator Stack

1. **Decouple Dynamic LOD from History, PG, Alias & Hi-Z Keys:**
   - Remove `lod`/`rtLod` from `geometryKey`, `temporal.cpp:329`, `frame.geometry`, `ReSTIR-PG` reset, light alias keys, `occlusion.hpp`, and `restore_previous_fast` (`scene.hpp:44-67`, matching `(entity, model)` only).
   - Maintain a separate **`rtCutKey`** for `tlasKey` and pass **`rtTopologyChanged`** to `restir_pt.cpp:803-817` to disable `PT_NO_PREV_TLAS=1` on any frame where the active RT cut changed.
2. **Unjittered Sub-Pixel Cluster LOD + Error Hysteresis Deadband:**
   - Always evaluate Cluster DAG screen-space error using the **unjittered** view-projection matrix so Halton/TAA/DLSS jitter never causes marginal clusters to oscillate across LOD levels every frame!
   - Apply a hysteresis deadband (e.g., refine at `error > 1.0 px`, coarsen at `error < 0.75 px`; optional `0.5 px` high-precision profile) so camera micro-movements produce zero LOD ping-pong.
3. **One Unified Non-Frustum-Culled RT Cut (No Separate Secondary-Ray TLAS):**
   - Enforce **Raster == RT geometric cut parity** in-frustum (deprecate mismatched `Y` OFF for Auto LOD; keep only as a legacy debug toggle).
   - **Never frustum-cull or Hi-Z-cull the RT cut:** select behind-camera/off-screen clusters by isotropic camera distance with a bounded error floor (`<= 2.0–4.0 px`) so Sponza window mirror reflections and Bounce-1/2 GI never lose occluders or leak sky light. Do NOT maintain a second ray-cone-coarsened secondary TLAS (doubles build cost and re-introduces Bounce-1 self-intersection; `ray_cone.glsl` already filters secondary textures).
4. **Dual Shadow-Terminator Mitigation (~15 FLOPs across ALL PT & DI Passes):**
   - **Convex Tangent-Plane Shadow-Origin Lift — Johannes Hanika (2021, *Ray Tracing Gems II*, Ch. 4):**
     Computed in `pt_wf_gbuffer.comp` / `deferred.comp` while `(v0, v1, v2, n0, n1, n2, bary)` are live in registers:
     ```glsl
     vec3 tmp0 = (P - v0) - min(0.0, dot(P - v0, n0)) * n0;
     vec3 tmp1 = (P - v1) - min(0.0, dot(P - v1, n1)) * n1;
     vec3 tmp2 = (P - v2) - min(0.0, dot(P - v2, n2)) * n2;
     vec3 lift = bary.x * tmp0 + bary.y * tmp1 + bary.z * tmp2;
     float liftDist = min(dot(lift, geomN), 0.25 * maxEdgeLen); // zero on flat/concave triangles
     ```
     Keep `positionDepth.xyz` exact (unshifted!) for depth, motion vectors, NRD viewZ, and reconnection Jacobians; stack `offsetRayOrigin(P + max(0.0, liftDist) * geomN, geomN)` (Hanika + Wächter–Binder 2019) strictly on shadow/NEE/visibility rays.
   - **Smooth Horizon Attenuation — Chiang, Li & Burley (SIGGRAPH 2019, *Taming the Shadow Terminator*):**
     Replace hard `dot(primaryGeomN, L) <= 0` clipping in `pt_wf_sun.comp`, `pt_wf_di.comp`, `pt_wf_b1_nee.comp`, `pt_common.glsl`, and `restir_full.glsl` with:
     ```glsl
     float G = min(1.0, max(0.0, dot(geomN, L)) / max(1e-4, dot(shadeN, L) * dot(geomN, shadeN)));
     float terminatorFactor = (-G * G + G + 1.0) * G; // -G^3 + G^2 + G
     ```

---

## 5. Automated Verification Gate: `VKE_LOD_STABILITY_AUDIT`

Extend `tests/restir_pt_audit.hpp`, `tests/ray_reconstruction_dynamic_audit.hpp`, and `tests/temporal_gpu_smoke.hpp` to run a 180-frame continuous zoom/orbit + moving-object trajectory traversing every DAG level across **Sponza**, **Boulder**, **Two-Room**, **Sandbox64**, and **Large-World** in all 5 production modes (**DLSS 4.5 RR**, **NRD REBLUR**, **NRD RELAX**, **Raw ReSTIR PT**, **ReSTIR DI**):

| Metric / Assertion | Hard Phase 6.1 Pass Gate | What It Catches |
| :--- | :--- | :--- |
| **Temporal / Denoiser / PG Reset Counters** | Exact **`0`** (`temporal`, `RR`, `NRD`, `PT`, `DI`, `PG`) | Any leak of dynamic `lod`/`clusterCut` back into history keys. |
| **Lazy BLAS Stalls & Frame Pacing** | `lazyBlasStalls == 0`, max single-frame spike `< 1.5×` median | Synchronous `vkDeviceWaitIdle` / CPU cache thrashing. |
| **Paired `Auto Cluster LOD` vs. `Force LOD 0` PSNR** | **`>= 40 dB`** steady-state (`<= 0.3 dB` vs. 4096-spp MC-PT); max single-frame dip **`<= 1.5 dB`** | Any visible transition flash, silhouette pop, or local disocclusion wave. |
| **Motion-Compensated Temporal Popping & Boundary Boil** | `p99_pop(Auto) <= 1.10 × p99_pop(LOD0)`; stationary threshold-straddle `boilAll <= LOD0 + 0.05%` | Missing hysteresis / jitter-induced cluster ping-pong. |
| **Fireflies & MIS Bias** | **`ff10x == 0`**, `ff5xPct <= LOD0 + 0.01%`, `nanCount == 0` | Any regression of the `PT_NO_PREV_TLAS=1` inverse-visibility MIS bias trap. |
| **Dark-Blotch & Light-Leak Checks** | Lit-region `> 50%` luminance drops **`<= 0.1%`**; Two-Room closed dark-room mean delta **`<= 2%`** | Raster-vs-RT self-intersection, unmitigated shadow terminators, cracks, or excessive Hanika lift through thin walls. |
