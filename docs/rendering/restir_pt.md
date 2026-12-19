# Unified ReSTIR PT Enhanced (`v0.4.0–v0.4.1`)

Architecture guide for MaksimEngine's **100% full-resolution Unified ReSTIR PT Enhanced** real-time path tracer and its companion **4096-spp N-bounce Monte Carlo ground-truth reference**, updated for Phase 6.1 (`v0.4.1`, December 18, 2026) with Auto Cluster LOD, Dual RT (`VK_NV_cluster_acceleration_structure` + Portable `VK_KHR`), Infinite Reverse-Z, WBOIT, and the 4-stage flame pipeline.

- **Related:** [Phase 6.1 Overview](../phase-6.1/README.md) · [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) · [Phase 6 Benchmarks & Verification](../6/task8-optimization-and-verification-report.md) · [ReSTIR DI (`Direct Only`)](restir_di.md)

---

## 1. Design Policy & Bounce Presets

1. **Full Internal Resolution:** Unified ReSTIR PT Enhanced runs strictly at **100% internal resolution** — no half-resolution GI/PT, no required spatial upscaling (`Off (100%)`), and no biased radiance-cache shortcuts (NRC/SHaRC are planned for Phase 7).
2. **Real-Time Bounce Presets:**
   - **`2` Bounces (`Real-Time PT`, default):** Matches the 2-bounce real-time path-tracing budget and captures `96.2%–96.4%` of 4-bounce indirect energy.
   - **`1` Bounce (`Real-Time GI`):** Single-bounce diffuse/glossy GI (`90.6%–90.7%` energy) for higher frame rates on heavy scenes.
   - **`4` Bounces (`Accuracy / Reference`):** Deep multi-bounce validation preset.
3. **Zero-Overlap Pool Switching:** `Direct Only (ReSTIR DI)` and `ReSTIR PT Enhanced` share the 48-byte packed primary surface cache and O(1) light alias tables while releasing each other's reservoir/wavefront buffers completely (`0 MiB` overlap; `0.00 MiB` drift across a 3-cycle VRAM soak).

---

## 2. Secondary Ray-Hit Shading, Dual RT & Ground-Truth Reference

- **Dual RT Backend (`CLAS` vs. Portable `VK_KHR`):**
  - **NVIDIA CLAS (`-DVKE_RT_CLAS=1`):** Uses `VK_NV_cluster_acceleration_structure` with LOD-bucketed shared CBLASes, 16-bit alpha dictionaries, and `O(1)` `rayQueryGetIntersectionClusterIdNV` triangle/attribute fetches directly from MLOD v3 (`meshoptimizer v1.3` + `clusterlod.h`) clusters. On Sponza, CLAS LOD 0 cuts Geometry+AS VRAM to **`609.06 MiB` `withTlas`** (**`-624.41 MiB`** vs. `v0.4.0`'s `1,233.47 MiB`) and **`667.87 MiB` `withScene`** (**`-649.08 MiB`** vs. `v0.4.0`'s `1,316.95 MiB`).
  - **Portable Vulkan 1.3 `VK_KHR` Fallback (`-DVKE_RT_CLAS=0` / `VKE_DISABLE_CLAS=1`):** Traces static finest-cut BLASes with `0` inline builds, achieving 100% bit-exact LOD 0 parity (`881.18 MiB` `withTlas` / `939.99 MiB` `withScene` on Sponza Auto).
- **Adaptive Compressed Vertices & Shared Shading Includes:** GPU vertex streams automatically select `20 B CompactVertex`, `24 B PackedVertex`, or `28 B WideVertex` per mesh (`-210.57 MiB` on Sponza). Primary visibility reconstruction (`vis_barycentrics.glsl`) and secondary `VK_KHR_ray_query` material evaluation (`material_sample.glsl`) share unified attribute decoding, normal mapping, emission, and `hitT`-adaptive alpha-masked foliage LOD. Static world-identity instances set TLAS bit 21 to skip world-to-object matrix multiplies.
- **Physically Consistent BSDF, Terminator Mitigation & Infinite Reverse-Z Precision:** Exact **Smith height-correlated GGX ($G_2$)** paired with **Bounded GGX VNDF** sampling guarantees bounded specular weights ($F \cdot G_2 / G_1 \le 1$). **Wächter & Binder (2019)** integer-ULP ray-origin offsetting is combined with **Hanika (2021) + Chiang (2019)** dual shadow-terminator mitigation and `clodRayMismatchLift` to prevent self-intersection and raster-vs-RT Cluster LOD mismatch artifacts across scales from `0.55 m` Cornell Box to multi-kilometer worlds. **Ray-Cone Texture LOD** (*JCGT 2021*) filters secondary textures cleanly. Under **Infinite Reverse-Z** (`near = 0.01 m`), per-frame **dynamic `rayTMax`** is derived from transformed scene bounds (decoupled from NRD's `100.0 m` sun-miss sentinel) and the **ReSTIR-PG** hash grid raises its maximum cell level to cover kilometer-scale scenes.
- **WBOIT Coexistence & 4-Stage Split Flame Pipeline:** `AlphaMode::Blend` surfaces are routed out of the opaque/masked visibility pipeline into mesh-shader McGuire–Bavoil **WBOIT** (`blend::record_draw` into `2× R16G16B16A16_SFLOAT` accum/trans before NRD/DLSS/RR, composited post-reconstruction via `blend_composite.comp`). Sponza's 10,000 candles remain grouped on an `8×4×4` spatial grid (`115` LOD-5 wax+wick BLASes + `115` LOD-2 `mask = 0x02` flame proxy BLASes; smooth mirrors and dark glass skip local-grid point-light RIS so all 30 windows stay uniform), while `clod_cull_predict.comp` excludes `Flame_MAT` from the low-res visibility buffer. Post-WBOIT, the Task 6 **4-stage flame pipeline** (`candle_flame_cull` → `candle_flame_classify` → dual 1D indirect `candle_flame_fg` 64-thread compacted foreground pass + `candle_flame_composite` mirror-only tiles) cuts output-resolution candle cost by **`2.08–3.57 ms`** down to **`0.63–1.01 ms`** total.
- **Independent 4096-spp MC Path Tracer (`mc_pathtrace.comp`):** Unjittered progressive RGBA32f reference (`1..16` bounces, Russian Roulette, Global + `32×12×16` Local Alias Table NEE + `0.53°` solar disk + Power-Heuristic MIS, component isolation) verified within `< 0.1%` on analytical white-furnace tests and accessible one-click in `F5`.

---

## 3. Unified 64-Byte Reservoir & VRAM Footprint

Each internal pixel stores one **64-byte (`4 × uvec4`) cache-line-aligned `PtPackedReservoir`** unifying direct ($k = 1$) and multi-bounce indirect ($k \ge 2$, or $k = 7$ pure specular replay) paths. The `0.53°` directional sun is evaluated additively outside the reservoir (`WF 2a`) so bright sunlight never starves indoor emitters.

| Word (Bytes) | Fields | Purpose |
| :--- | :--- | :--- |
| `posW` (`0..15`) | `rcPos.xyz` (FP32), `W` (FP32) | Reconnection vertex $x_k$ world position + unbiased GRIS weight $W$ |
| `statsSeeds` (`16..31`) | `targetPdf`, `rcPartialJacobian`, `replaySeed`, `sampleId` | Target $\hat{p}(X)$, cached prefix/geometric Jacobian, deterministic replay seed, Duplication Map lineage ID |
| `radDir` (`32..47`) | `rcInRadianceRGB9E5`, `hitDist` (FP32), `rcNormalPacked`, `rcOutDirPacked` | Full-HDR `RGB9E5` incoming suffix radiance, virtual `hitDist`, 15+15b oct normal, 15+15b suffix direction |
| `matMeta` (`48..63`) | `rcMaterialLo`, `rcMaterialHi`, `metadata`, `rcAuxFlags` | Packed `rcMaterial` for zero-texture glossy BRDF shift re-eval (or moving-light `(lightIndex, bary)` for $k=1$), confidence $M$, age, `rcBounceK`, `pathLength`, and aux flags |

### Total PT Pool VRAM (`3440×1440` Output)

Includes 64B ping-pong reservoirs, 16B/px initial cache, wavefront queues, 80B/px split-temporal ray buffer, duplication/stagnancy maps, `32 B` `PtFastLightAlias` table, and the fixed `22.0 MiB` ReSTIR-PG grid (while freeing Phase 5 DI's reservoir pool):

| Mode | Internal Resolution | Total PT Pool VRAM |
| :--- | ---: | ---: |
| **Native / DLAA** | `3440×1440` | `1,963.6 MiB` |
| **DLSS / RR Quality** | `2293×960` | `903.2 MiB` |
| **DLSS / RR Balanced** | `1995×835` | `696.9 MiB` |
| **DLSS / RR Performance** | `1720×720` | `532.2 MiB` |

---

## 4. Wavefront & Spatiotemporal Pipeline

```mermaid
flowchart LR
    WF1["WF 1: G-Buffer + Guides + Sky MV"] --> WF2["WF 2a Sun (0.53 deg) || WF 2b-RIS (8 / 32-cand RR) -> 1D Shadow"]
    WF1 --> WF3["WF 3: Bounce-1 Trace + STBN QMC + PG vMF"]
    WF3 --> WF4["WF 4: B1 NEE || WF 7 Slow Replay (32t)"]
    WF3 --> WF5["WF 5: 4m Cell+Octant Radix Sort + B2 Trace"]
    WF5 --> WF6["WF 6: B2 NEE"]
    WF2 --> RR{"DLSS 4.5 RR Active?"}
    WF4 --> RR
    WF6 --> RR
    RR -->|"No (Native / NRD)"| TP["Temporal Prep (0-RQ, 80B/px FP32)"]
    TP --> TV["Temporal Slow (32t) || 1D Compact Temporal Vis+Resolve"]
    TV --> SP1["Spatial Wave 1: Disocc Fast || Spatial Fast (Recip CGNS, <=96 VGPR)"]
    SP1 --> SP2["Spatial Wave 2: Disocc Slow || Spatial Slow"]
    SP2 --> FS["Fused 16x16 Final Shade + Duplication + PG Splat -> PG Resolve || Final Slow"]
    RR -->|"Yes (Uncorrelated 1-spp)"| FS
```

1. **Wavefront Initial Paths (`WF 1..7`):**
   - `WF 1` (`pt_wf_gbuffer`) reconstructs primary surfaces, RR/NRD guides, and analytic sky rotation motion (`temporalSkyMotion`) so redundant guide clears are skipped.
   - `WF 2a` evaluates additive `0.53°` sunlight via independent 2D PCG + toroidal `16×16` STBN QMC (eliminating shadow-edge crawl and RR wiggle) alongside `WF 2b` Alias RIS (`8` candidates on Native/NRD, `32` under RR) and 1D compacted shadow rays with Bitterli initial visibility reuse.
   - `WF 3` traces Bounce-1 hits guided by non-neural **ReSTIR-PG** (4-lobe vMF + BSDF defensive MIS with multi-LOD hash fallback) and splits fast ($k = 1, 2$) from slow ($k \ge 3$ specular prefix) paths.
   - `WF 4` evaluates Bounce-1 NEE concurrently with 32-thread `WF 7` slow replay. `WF 5` sorts Bounce-2 rays by **4 m world cell + direction octant** for coherent ray traversal, followed by `WF 6` Bounce-2 NEE.
2. **DLSS 4.5 RR Uncorrelated Path:** Because DLSS 4.5 RR (`preset F`) performs deep multi-frame neural accumulation internally, bypassing PT temporal/spatial reservoir reuse under RR while boosting initial DI RIS to `32` candidates (keeping ReSTIR-PG and Bitterli visibility active) eliminates boiling (`0.026%` across 10 Auto Cluster LOD DAG levels on Sponza; `42.32 dB` / `0.020%` boil across 8 DAG levels on 1.067B Large-World) and saves `~2.3–3.0 ms` on Sponza.
3. **0-ULP FP32 Split Temporal Reuse & Cluster LOD Continuity (Native & NRD):** `pt_temporal_prep` uses unjittered deterministic reprojection, Footprint-Based Hybrid Shift Jacobians (*I3D 2026*), and Duplication-Map history reduction, emitting exact `80 B/px` FP32 visibility rays to a 1D compacted resolver (`pt_temporal_vis_resolve` + `pt_temporal_slow`). A **zero-copy motion TLAS** paired with `rtTopologyChanged` automatically disables `PT_NO_PREV_TLAS=1` whenever the RT cut updates so inverse temporal visibility queries trace the preceding frame's TLAS without resetting history (`25/25` `VKE_LOD_STABILITY_AUDIT` pairs pass with `0` resets across RR, REBLUR, RELAX, Raw PT, and DI).
4. **2-Wave Concurrent Spatial Reuse (Native & NRD):** Stable pixels run **Reciprocal Neighbor Selection** (*I3D 2026*) guided by symmetric **CGNS** (*HPG 2026*, `<= 96` VGPR, `58%` occupancy), halving spatial shift rays. Disoccluded pixels run large-kernel CGNS + **Stochastic Pairwise MIS** (*Eurographics 2026*). Slow-tail specular paths run in a separate concurrent wave.
5. **Fused Final Shade, Duplication Maps & ReSTIR-PG:** `pt_final_shade` computes `16×16` shared-memory `sampleId` **Duplication Maps** + EMA **Stagnancy Maps**, applies unbiased linear decorrelation, splats accepted indirect directions into the fixed `22.0 MiB` (`131,072`-cell) **ReSTIR-PG** 4-lobe vMF hash grid (*SIGGRAPH Asia 2025*, with a lifted max hash level for kilometer-scale worlds), and writes demodulated diffuse/specular channels + hit distances for NRD.

---

## 5. Interactive Controls, Research Diagnostics & `v0.4.1` Throughput

- **Persistent Settings (`Settings → Lighting & Upscaling` & `Display`):** Saves **Path Tracing / GI** mode (`Direct Only (ReSTIR DI)` / `ReSTIR PT Enhanced`), **Bounce preset** (`1B`, `2B`, `4B`), **`geometryQuality`** (`1–10`, default `8` = `1.00 px`), and **`cameraFov`** (`35–100°`, default `45°`) to `settings.ini`. Shipping defaults run **Auto Cluster LOD** (`manual_lod_override = -1`), and the live **Recommend... Settings Advisor** is unlocked on both RTX GPUs and **non-RTX GPUs** (`Native 100%` + `EASU+RCAS 85–50%` × `NRD`).
- **F4 / F5 Diagnostics:**
  - **Path Tracing & Integrator:** Integrator selector (including one-click `4096-spp` reference with progress bar), algorithm toggles (`maxBounces`, Russian Roulette, Hybrid Replay, Spatial Reuse, Reciprocal Selection, CGNS, Duplication Maps, Stagnancy Decorrelation, ReSTIR-PG), `Direct / Indirect / Combined` isolation, live per-pass PT GPU/VRAM telemetry, and **11 PT debug views**: `1.` Reconnection Bounce `k` · `2.` Effective `M` · `3.` Log `W` · `4.` Shift Type · `5.` Temporal Accept/Disocc · `6.` Duplication & Stagnancy · `7.` ReSTIR-PG vMF Direction · `8.` Indirect Diffuse · `9.` Indirect Specular · `10.` CGNS Compatibility Map · `11.` PT Ray Count.
  - **Geometry and Culling (`F5`):** `7` geometry debug views (`Clusters / Meshlets`, `Triangles`, `Cluster LOD heatmap` [12 levels], `DAG Cluster Groups`, `Instances`, `Sub-pixel triangle density`, `RT vs raster cut delta`), `LOD mode` (`Auto` / `Force LOD 0..5`), `1–10` Geometry quality slider + Reset, Frustum/Cone/Hi-Z toggles, `F2` freeze toggle, and collapsible `Infinite Reverse-Z`, `Temporal history` (live `RR resets` & `NRD resets`), `Occlusion & tiles`, and `Geometry & CLAS residency` panels.
- **`v0.4.1` Verified 2B PT Throughput (`3440×1440`, RTX 3090, Driver `621.47`, Auto Cluster LOD):**
  - **Sponza Cam 01 (`32.4M` tris + 10k candles + WBOIT):** **`19.78 ms` (`50.54 FPS` CLAS)** / **`18.95 ms` (`52.76 FPS` KHR)** on `RR Balanced` (`-5.63 ms` / `+28.5%` vs. `v0.4.0`), **`14.85 ms` (`67.33 FPS` CLAS)** / **`14.92 ms` (`67.01 FPS` KHR)** on `RR Performance` (`-5.75 ms` / `+38.7%` vs. `v0.4.0`), **`8.98 ms` (`111.30 FPS` CLAS)** on `RR Ultra Performance`, **`16.35 ms` (`61.17 FPS` CLAS)** on `DLSS Perf + REBLUR`, **`15.51 ms` (`64.48 FPS` CLAS)** on `DLSS Perf + RELAX`, and **`15.35 ms` (`65.15 FPS` CLAS)** on `EASU+RCAS 50% + REBLUR`.
  - **1.067B Large-World (`75,894` instances, `18,100` lights, `3,472–4,541 MiB` VRAM):** **Plaza** reaches **`13.26 ms` (`75.44 FPS` CLAS)** on `RR Balanced`, **`11.65 ms` (`85.83 FPS` CLAS)** on `RR Performance`, **`7.38 ms` (`135.47 FPS`)** on `RR Ultra Performance`, and **`9.37 ms` (`106.71 FPS` CLAS)** on `DLSS Perf + REBLUR`; **Vista** reaches **`11.38 ms` (`87.86 FPS` CLAS)** on `RR Performance` and **`9.94 ms` (`100.65 FPS`)** on `DLSS Perf + RELAX`; **Courtyard** reaches **`18.38 ms` (`54.40 FPS` CLAS)** on `RR Performance`.

Full `v0.4.1` benchmark tables, stability audits (`25/25` `VKE_LOD_STABILITY_AUDIT`, `23/23` CTest, `143/143` `spirv-val`), and CLAS vs. KHR comparisons are documented in [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) and the historical [Phase 6 Report](../6/task8-optimization-and-verification-report.md).
