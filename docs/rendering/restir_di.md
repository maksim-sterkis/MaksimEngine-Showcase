# ReSTIR DI: Direct Lighting and Shadows (`v0.4.1`)

MaksimEngine's **ReSTIR DI** pipeline (`Direct Only` mode) computes direct illumination and ray-traced shadows from emissive triangle lights, punctual candle lights, and the `0.53°` directional sun. Introduced in Phase 5 (`v0.3.0`) and hardened through Phases 5.1, 6, and 6.1 (`v0.4.1`, December 18, 2026), it remains fully intact alongside [Unified ReSTIR PT Enhanced](restir_pt.md) as a mutually exclusive lighting mode (`0 MiB` reservoir overlap) for baseline comparisons and high-FPS direct-lighting workloads across Auto Cluster LOD and multi-kilometer worlds.

- **Related:** [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) · [Phase 6.1 Overview](../phase-6.1/README.md) · [Unified ReSTIR PT Enhanced](restir_pt.md)

---

## Architecture & Coexistence with ReSTIR PT

- **Dual RT Backend & Adaptive Vertices (`v0.4.1`):** Both ReSTIR DI and ReSTIR PT trace against the dual RT backend — NVIDIA `VK_NV_cluster_acceleration_structure` (`-DVKE_RT_CLAS=1`) with `O(1)` `rayQueryGetIntersectionClusterIdNV` fetches, 16-bit alpha dictionaries, and LOD-bucketed shared CBLASes, or the portable Vulkan 1.3 static finest-cut `VK_KHR` fallback (`-DVKE_RT_CLAS=0` / `VKE_DISABLE_CLAS=1`, `0` inline builds, 100% bit-exact LOD 0 parity). Adaptive compressed GPU vertices (`20 B CompactVertex` / `24 B PackedVertex` / `28 B WideVertex`, `-210.57 MiB` on Sponza) are decoded through shared `vis_barycentrics.glsl` and centralized `material_sample.glsl`.
- **Shared Lighting Infrastructure & Terminator Hygiene:** Both modes share the **48-byte packed primary surface cache** (`DiPackedSurface`), the **Smith height-correlated GGX ($G_2$) + Bounded VNDF** BSDF, the O(1) Vose Global + `32×12×16` Local Alias Tables, Bit-21 identity TLAS flags, dynamic per-frame `rayTMax` under Infinite Reverse-Z (`near = 0.01 m`), **Hanika (2021) + Chiang (2019)** dual shadow-terminator mitigation, and `clodRayMismatchLift` to suppress shadow-terminator and raster-vs-RT Cluster LOD mismatch artifacts.
- **WBOIT Coexistence & 4-Stage Split Flame Pipeline:** `AlphaMode::Blend` meshes render via mesh-shader McGuire–Bavoil WBOIT (`blend::record_draw` before NRD/DLSS/RR, composited via `blend_composite.comp` after reconstruction). Sponza's `115` LOD-5 wax + `115` LOD-2 `mask = 0x02` flame proxy BLASes skip local-grid point-light RIS on smooth mirrors and dark glass so all 30 windows stay uniform, while the Task 6 **4-stage flame pipeline** (`candle_flame_cull` + `candle_flame_classify` + dual 1D indirect `candle_flame_fg` 64t compacted + `candle_flame_composite` mirror tiles) runs after WBOIT composite in **`0.63–1.01 ms`** (saving **`2.08–3.57 ms`** vs. `v0.4.0`).
- **Mutually Exclusive Memory Pools:** Switching between `Direct Only (ReSTIR DI)` and `ReSTIR PT Enhanced` in `Settings → Lighting & Upscaling` releases the inactive reservoir pool completely (`0 MiB` overlap; `0.00 MiB` drift across 3-cycle VRAM soak).
- **32-Byte Reservoirs & 48-Byte Surfaces:** Each internal pixel uses two 48B surface snapshots and three 32B reservoir slots (`192 B/px` total; `~169 MiB` at `1280×720` and `~907 MiB` at `3440×1440` Native), preserving full FP32 coordinates, targets, and weights with octahedral normals and exact surface/material IDs.

---

## Sampling, Reuse & Denoiser Policies

Following [Bitterli et al. (SIGGRAPH 2020)](https://research.nvidia.com/labs/rtr/publication/bitterli2020spatiotemporal/) and [NVIDIA RTXDI bias guidance](https://github.com/NVIDIA-RTX/RTXDI/blob/main/Doc/NoiseAndBias.md) (implemented natively in GLSL/C++ with no external RTXDI runtime):

1. **Initial RIS & Emission Payload Caching:** Emitter templates cache immutable material emission and global texture indices into world-light records so candidate evaluation avoids dependent material-table lookups. Default Basic mode draws `4` initial candidates (`32` under DLSS 4.5 RR with Bitterli initial visibility reuse).
2. **Temporal Reuse, Zero-Copy Motion TLAS & Cluster LOD Continuity:** Current/previous light mapping matches stable `(entity, model, surface, triangle, material)` keys so moving lights and area/intensity changes reweight smoothly without resetting history. Two frame-owned TLAS snapshots (zero-copy motion TLAS) paired with separate `rtCutKey` / `rtTopologyChanged` tracking preserve prior-frame geometry for source-frame validation across **Auto Cluster LOD** transitions (`0` resets in `25/25` `VKE_LOD_STABILITY_AUDIT` pairs).
3. **Spatial Reuse & Final Shading:** Stable pixels use a register-lean scalar spatial kernel (`restir_spatial_one.comp` for dense scenes), while disoccluded pixels test up to `8` proposals. Final shading traces fresh shadow rays (`Basic` uses unoccluded source targets; `Ray-traced` reference policy evaluates full source visibility). Final spatial reservoirs feed next-frame history by default, with a temporal-only history toggle retained in `F5`.
4. **Denoiser-Aware Policies (`v0.4.0–v0.4.1`):**
   - **DLSS 4.5 RR (`preset F`):** Bypasses temporal/spatial reservoir reuse and boosts initial DI RIS to `32` candidates with Bitterli visibility reuse so neural accumulation receives clean uncorrelated inputs (`0.02%` boiling on `3440×1440` Sponza).
   - **NVIDIA NRD (`RELAX` / `REBLUR`):** Uses unjittered deterministic temporal reprojection, `denoisedHistCap = 8`, `denseNeighbors = 3`, and independent 2D PCG solar-disk sampling (`0.01%` boiling and `0` fireflies on `DLSS Q + REBLUR`), while keeping NRD's 5 `100.0 m` sun-miss sentinels decoupled from dynamic `rayTMax`.

---

## Controls & Diagnostics

- **Settings → Lighting & Upscaling:** Persists `Direct Only (ReSTIR DI)` vs. `ReSTIR PT Enhanced` in `settings.ini`, alongside `geometryQuality` (`1–10`, default `8` = `1.00 px`), `cameraFov` (`35–100°`, default `45°`), and the live **Recommend... Settings Advisor** (calibrated for both RTX DLSS/RR and non-RTX `Native 100%` + `EASU+RCAS 85–50%` × `NRD`).
- **F5 Inspector:**
  - **Lighting / DI:** Switches between `Conventional MC`, `ReSTIR DI`, and the independent unjittered `4096-spp` reference, exposes candidate/radius/history/correction controls, and provides diagnostic views (selected lights, effective `M`, normalized weights, visibility-ray counts, reuse acceptance).
  - **Geometry and culling:** Exposes `7` geometry debug views (`Clusters / Meshlets`, `Triangles`, `Cluster LOD heatmap` [12 levels], `DAG Cluster Groups`, `Instances`, `Sub-pixel triangle density`, `RT vs raster cut delta`), `LOD mode` (`Auto` / `Force LOD 0..5`), and collapsible `Infinite Reverse-Z`, `Temporal history` (live `RR resets` & `NRD resets`), `Occlusion & tiles`, and `Geometry & CLAS residency` panels.

---

## Verified Performance & Accuracy (RTX 3090, `3440×1440`)

### Phase 6.1 (`v0.4.1`, Dec 18, 2026) — Auto Cluster LOD (Driver `621.47`, Release)

| Scene / Configuration | Internal Scale | CLAS GPU (ms / FPS) | Portable KHR (ms / FPS) |
| :--- | :---: | ---: | ---: |
| **Sponza Cam 01** (`32.4M` tris + 10k candles + WBOIT) — `RR Performance` | `50%` | **`13.01 ms` (`76.88 FPS`)** | `13.75 ms` (`72.75 FPS`) |
| **Sponza Cam 01** — `DLSS Performance + NRD REBLUR` | `50%` | **`8.96 ms` (`111.55 FPS`)** | `8.85 ms` (`113.05 FPS`) |
| **Sponza Cam 01** — `EASU+RCAS 50% + NRD REBLUR` | `50%` | **`8.18 ms` (`122.26 FPS`)** | `7.78 ms` (`128.45 FPS`) |
| **1.067B Large-World Vista** (`75,894` inst, `18,100` lights) — `DLSS Perf + REBLUR` | `50%` | **`7.60 ms` (`131.65 FPS`)** | — |
| **1.067B Large-World Vista** — `EASU+RCAS 67% + NRD REBLUR` | `67%` | **`7.29 ms` (`137.13 FPS`)** | — |
| **1.067B Large-World Vista** — `EASU+RCAS 50% + NRD REBLUR` | `50%` | **`5.80 ms` (`172.55 FPS`)** | — |

### Historical Baselines (Phase 5.1 / `v0.4.0`, Force LOD 0)

- **Sustained `3440×1440` Mailbox Benchmarks (`Sandbox64Interior`, 30 runs / 226,201 frames):** Averaged **`174.3–174.5 FPS` DLAA** (`4.82 ms` GPU), **`250.9–251.1 FPS` DLSS Quality** (`3.07 ms` GPU), and **`267.4–268.3 FPS` Native** (`2.85 ms` GPU); **Boulder** exceeded **`320 FPS` DLAA**.
- **Equal-GPU-Cost Audit (`ReSTIR4` vs. `MC8` across 16 trajectories × 256 frames):** `ReSTIR4` (`2.68 ms` lighting) achieved **37.2% lower raw RGB MSE** and **77.9% lower raw luminance MSE** in 64-emitter `Sandbox64Interior`, and **42.3% lower raw luminance MSE** in `Sandbox64Exterior`.
- **Intel New Sponza (`v0.4.0` Force LOD 0, 32.4M tris + 10k candle lights):** **`78.4 GPU FPS`** (`68.9` wall Mailbox / `72.9` Immediate) on `RR Balanced`, **`99.9 GPU FPS`** on `RR Performance`, **`94.3 GPU FPS`** on `DLSS Quality + NRD RELAX`, and **`96.2 GPU FPS`** on `DLSS Quality + NRD REBLUR`. See [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md), [Intel New Sponza](../5.1/new-sponza.md), and [Cornell Box](../5.1/cornell-box.md).
