# Engine Roadmap

This roadmap tracks MaksimEngine's architectural milestones from offline asset compilation and bindless mesh shaders through hardware ray tracing, ReSTIR DI, NVIDIA NRD / DLSS 4.5 Ray Reconstruction, **full-resolution Unified ReSTIR PT Enhanced (`v0.4.0`)**, and **GPU-driven Auto Cluster LOD, dual CLAS/KHR ray tracing, Infinite Reverse-Z, WBOIT, and the 1.067B-triangle Large-World (`v0.4.1`)**.

## Milestone Summary

| Release / Phase | Status | Highlights |
| :--- | :--- | :--- |
| **Phases 0–3.7** | Completed | KTX2/GLB asset compiler, bindless PBR, Task/Mesh shaders, 64-bit Visibility Buffer, 6 discrete meshlet LODs, analytical UV derivatives, VFS (`engine.pak`), HUD/profiler |
| **Phase 4 / 4.1** | Completed | Hardware ray-traced shadows (`VK_KHR_ray_query`), per-LOD BLAS/TLAS swapping, conservative two-pass Hi-Z repair, temporal HDR foundation, Model K DLAA/DLSS, NVIDIA Reflex |
| **Phase 5 (`v0.3.0`)** | Completed *(2026-11-14)* | Multi-instance opaque scenes, emissive area lighting, 48B packed surfaces, 32B reservoirs, full ReSTIR DI, 4096-spp direct reference |
| **Phase 5.1 (`v0.3.1`)** | Completed *(2026-11-25)* | DLSS 4.5 Ray Reconstruction (`preset F`), statically linked native Vulkan NVIDIA NRD (`RELAX`/`REBLUR`), Two-Room Sandbox (`0.53°` sun), Cornell Box, Intel New Sponza (2022), Win32 Mailbox pacing fix, EASU/RCAS spatial scaling + live Advisor |
| **Phase 6 (`v0.4.0`)** | Completed *(2026-12-08)* | Independent 4096-spp N-bounce MC-PT reference, **100% full-resolution Wavefront Unified ReSTIR PT Enhanced**, non-neural 4-lobe vMF **ReSTIR-PG**, uncorrelated 32-cand RR inputs, output-res 4×→16× SSAA primary + mirror-reflected candle composite, persistent PT settings & 11-view F5 diagnostics |
| **Phase 6.1 (`v0.4.1`)** | **Completed *(2026-12-18)*** ([Audit](phase-6.1/task-8.md)) | GPU-driven MLOD v3 Cluster LOD DAG (**Auto Cluster LOD** shipping default), `20/24/28 B` adaptive vertex compression (`-624.41 MiB` Sponza VRAM), dual `FAST_TRACE` CLAS / Portable static DAG KHR RT, 7-cascade temporal stability + Hanika/Chiang shadow terminator, Infinite Reverse-Z + shared `vis_barycentrics.glsl`, 4-stage GPU Sponza candle flames (`0.63–1.01 ms`), general `AlphaMode::Blend` WBOIT pass, **1.067B-triangle Large-World (10 km)**, non-RTX Advisor, and `25/25` `VKE_LOD_STABILITY_AUDIT` |
| **Phase 6.2** | Planned | Software Virtual Texturing (`144×144` BC7/BC5 atlases, O(1) BDA page table, `.vtex` async Queue Family 1 DMA, asymmetric `16×` aniso + secondary STF), OpenUSD importer & two-level spatial cell streaming, and **Intel Jungle Ruins** (`>1T` instanced tris, `~9M` instances) |
| **Phase 7** | Planned | Optional NRC (`VK_NV_cooperative_vector`) & SHaRC radiance caches, RTX NTC-to-BC7 on-load transcoding, FP64/camera-relative floating origin (`10 km`–`100 km+`), wind-animated Jungle Ruins + PTLAS / `TetCageAPI` / Ada+ OMM, ReSTCV, reservoir splatting, refractive glass & volumetrics |

---

## Completed Foundation (Phases 0–4.1)

- **Phases 0–2 (Asset Pipeline, Bindless & PBR):** Built `tools/model_compiler.cpp` (`fastgltf`, `tinyobjloader`, `toktx` KTX2 BC7/BC5 embedded inside self-contained `.glb` files), unbounded Vulkan 1.2 descriptor arrays, global material/vertex SSBOs, and Cook-Torrance PBR shading.
- **Phases 3–3.7 (Meshlets, Visibility Buffer, LODs & Ergonomics):** Replaced vertex pipelines with Task/Mesh shaders (`meshoptimizer` 64v/124t clusters), decoupled rasterization via a 64-bit `R32G32_UINT` visibility buffer with analytical compute barycentrics and closed-form screen-space UV derivatives (`textureGrad` + 16× anisotropy), added 6 border-locked discrete meshlet LODs selected by sub-pixel projected geometric error ($\le 1.0\text{ px}$), added a memory-mapped VFS (`engine.pak`), and built `settings.ini` persistence, ESC menus, `F3` HUD, and `F4` rolling frame-time graphs.
- **Phase 4 (Hardware Ray-Traced Shadows):** Enabled `VK_KHR_acceleration_structure` and `VK_KHR_ray_query` inline in deferred compute shading, with per-LOD BLASes (`lodBlas[0..5]`) dynamically swapped into the TLAS to match visible geometry silhouettes.
- **Phase 4.1 (Temporal Foundation, DLSS & Reflex):** Built the linear HDR temporal foundation (unjittered motion vectors, camera/object transforms, surface identity, two-pass conservative Hi-Z culling with byte-for-byte depth/HDR parity), pinned Streamline `2.14.16` for Model K DLAA / DLSS Super Resolution, added independent NVIDIA Reflex (`Off` / `On` / `On + Boost`), and split `F4` performance telemetry from the `F5` diagnostics inspector.

---

## Phase 5 — Emissive Lighting Foundation & ReSTIR DI (`v0.3.0`)

**Status:** Completed (November 14, 2026)

- **Core Delivery:** Implemented MLOD v2 per-primitive material ownership, shared BDA model tables, one-sided emissive triangle lights with cached emission payloads, an independent unjittered 4096-spp direct-light reference, and full spatiotemporal **ReSTIR DI** (`48 B` packed cached surfaces, `32 B` reservoirs, initial RIS, temporal/spatial reuse, fresh final visibility, and dual current/previous TLAS snapshots).
- **Verified RTX 3090 Results (`3440×1440` Mailbox):**
  - Sustained 30-run (`226,201`-frame) benchmarks averaged **`174.3–174.5 FPS` DLAA** (`4.82 ms` GPU), **`250.9–251.1 FPS` DLSS Quality** (`3.07 ms` GPU), and **`267.4–268.3 FPS` Native** (`2.85 ms` GPU) on `Sandbox64Interior`, with `Boulder` exceeding **`320 FPS` DLAA**.
  - Equal-GPU-cost audits (`ReSTIR4` vs. `MC8`) achieved **37.2% lower raw RGB MSE** and **77.9% lower raw luminance MSE** in `Sandbox64Interior` (64 emitters).

---

## Phase 5.1 — DLSS 4.5 RR, NVIDIA NRD & Benchmark Scenes (`v0.3.1`)

**Status:** Completed (November 25, 2026)

- **DLSS 4.5 Ray Reconstruction (`preset F`):** Integrated optional neural denoising + upscaling across `DLAA` through `Ultra Performance` with demand-driven RR guide targets and history retention across continuous emitter motion. Native `3440×1440` RR DLAA spends `~18.5 ms` in NVIDIA tensor kernels, making upscaled RR modes (`Quality`/`Balanced`/`Performance`) the practical real-time targets.
- **Native Vulkan NVIDIA NRD (`v4.18.0`):** Statically linked `RELAX` and `REBLUR` directly on Vulkan (no NRI, `159` embedded DXC SPIR-V shaders, zero extra DLLs) as the lightweight analytical denoiser for Native, DLAA, and DLSS Super Resolution — mutually exclusive with DLSS RR (`0 MiB` NRD pools when inactive).
- **Benchmark Scenes:** Added **Lighting Sandbox (two rooms)** (`0.53°` directional solar disk), the spectrally converted **Cornell Box**, and **Intel New Sponza (2022)** (`32.4M` LOD 0 triangles across Base + Colorful Curtains, Ivy, Trees, and 10,000 Emissive Candles + 10,000 candle point lights with 2K capped KTX2 textures).
- **Spatial Reconstruction Scaling & Live Advisor:** Separated internal `renderExtent`, DLSS `reconstructionExtent` (`Off (100%)`..`50%`), and display `outputViewport`, pairing optional AMD FidelityFX **EASU + RCAS** or **Bilinear** upscaling (`0` bytes / `0` dispatches when `Off`) with a live scene-probing **Recommend... Settings Advisor**.
- **Output-Resolution Emitters & UI Polish:** Added `present_emitters.comp` for crisp native-resolution area emitters, tabbed Settings (`Display`, `Lighting & Upscaling`, `Controls`), collapsed `F5` diagnostics, OS VRAM budget reporting in `F3`, and `crash.log` diagnostics.

### Win32 Mailbox Presentation Pacing

Win32 NVIDIA Mailbox swapchains unconditionally enable `VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` (eliminating mid-refresh tearing) and wait on the current frame fence before `vkQueuePresentKHR` (`syncBeforeMailboxPresent`), eliminating DXGI Flip-Model VBlank stalls (`0` stalls and steady `100.0` displayed FPS on a 100 Hz display in `VK_EXT_present_timing` audits, including live switching between Mailbox, FIFO, and Immediate without restart). A separate ~200 FPS ceiling observed in some configurations remains tracked in [Future Work](planning/future-work.md#win32-mailbox-200-fps-cap).

---

## Phase 6 — ReSTIR PT Enhanced (`v0.4.0`)

**Status:** Completed (December 8, 2026) · [Architecture Guide](rendering/restir_pt.md) · [Benchmarks & Verification](6/task8-optimization-and-verification-report.md) · [Photo Collection (95 Captures)](6/6-images.md)

**Policy:** Strictly **100% full internal path-tracing resolution** (no half-resolution GI/PT, no EASU requirement, and no biased radiance-cache shortcuts). Interactive defaults use **`2` bounces** (`Real-Time PT`, capturing `96.2%–96.4%` of 4-bounce energy), alongside **`1` bounce** (`Real-Time GI`, `90.6%–90.7%` energy) and **`4` bounces** (`Accuracy / Reference`). Phase 5 **ReSTIR DI** stays intact as `Direct Only (ReSTIR DI)` with `0 MiB` reservoir overlap.

### Delivered Architecture
1. **Secondary Ray-Hit Shading & BSDF:** BDA-backed material-sorted `RtGeometryRecord` / `RtMaterialRun` secondary hit lookup with Bit-21 identity TLAS fast-path, exact **Smith height-correlated GGX ($G_2$)** + **Bounded GGX VNDF** sampling, **Wächter & Binder (2019)** ray-origin offsetting, and **Ray-Cone Texture LOD** (*JCGT 2021*).
2. **Independent 4096-spp N-Bounce MC Reference:** Unjittered progressive RGBA32f path tracer (`mc_pathtrace.comp`, `1..16` bounces, Global + `32×12×16` Local Alias NEE + `0.53°` sun + Power-Heuristic MIS, Russian Roulette, white-furnace verified `< 0.1%`), accessible one-click in `F5` with a live progress bar.
3. **Full-Resolution Wavefront Unified ReSTIR PT Enhanced:** 64-byte cache-line-aligned unified DI+GI reservoirs (`PtPackedReservoir`), a **7-stage wavefront pipeline (`WF 1..7`)** with 4 m cell+octant radix-sorted Bounce-2 rays, independent 2D PCG + toroidal `16×16` **STBN QMC** solar/bounce-0 sampling (zero shadow-edge crawl or wiggle), **Footprint-Based Hybrid Shift Mapping** (*I3D 2026*), **0-ULP FP32 Split Temporal Reuse** with unjittered deterministic reprojection and Bitterli visibility, **2-Wave Concurrent Spatial Reuse** (**Reciprocal CGNS** *I3D/HPG 2026* + **Disocclusion Stochastic Pairwise MIS** *EG 2026*), and **Fused `16×16` Duplication Maps + Stagnancy Decorrelation + Final Shade**.
4. **Non-Neural Path Guiding (ReSTIR-PG):** Fixed `22.0 MiB` (`131,072`-cell) world-space spatial hash grid of online **4-lobe von Mises-Fisher (vMF)** mixtures (*SIGGRAPH Asia 2025*) with multi-LOD hash fallback and defensive 50% BSDF + 50% vMF MIS.
5. **Denoiser Integration & Candle Flame Compositing:**
   - **DLSS 4.5 RR (`preset F`):** Bypasses temporal/spatial reservoir reuse under RR while boosting initial DI RIS to `32` candidates (preserving ReSTIR-PG and Bitterli visibility), delivering clean uncorrelated inputs with analytic sky motion and `0.01%–0.04%` frame-to-frame boiling at `3440×1440`.
   - **NVIDIA NRD (`RELAX` / `REBLUR`):** Demodulated diffuse/specular split with restored ReBLUR PT prepass, `AREA_3X3` hit-distance reconstruction, `maxStabilizedFrameNum = 63`, anti-firefly, and `0.000%` denoised fireflies.
   - **Output-Resolution Sponza Candle Composite:** `115` LOD-5 wax + `115` LOD-2 `mask = 0x02` flame proxy BLASes (`14.99 MiB`) paired with `Flame_MAT` task culling and adaptive `4×→16×` SSAA `candle_flame_composite.comp` resolving both primary flames and tile-detected exact-mirror Fresnel reflections across all 30 Sponza dark-glass windows in both PT and DI.
6. **UI, Persistence, Diagnostics & Reverse-Z Baseline:** Persistent `[Lighting]` settings (`Direct Only` / `ReSTIR PT Enhanced` + `1B`/`2B`/`4B`) in `Settings → Lighting & Upscaling`, live PT-calibrated monotonic **Recommend... Advisor**, `11` F5 PT debug views with inline legends + `Direct / Indirect / Combined` isolation, `0.01–1000` finite Reverse-Z clip planes, zero-WFI aliased GPU timestamps, and pre-ImGui Hi-Z finalization.
7. **Distribution (`v0.4.0`):** Published December 8, 2026 (refreshed December 9, 2026 with `Direct Only (ReSTIR DI)` 1080p Native clean-install default, `shader.task` control-flow hardening, AS scratch alignment, buffer zero-initialization, and `VK_NV_device_diagnostic_checkpoints` / `VK_EXT_device_fault` `crash.log` diagnostics; subsequently renamed to `MaksimEngine` on `main`).

### Verified `v0.4.0` Quality & Performance (`3440×1440`, RTX 3090, NO EASU, Force LOD 0)
- **Accuracy & Stability:** `0.044%–0.134%` unbiased mean luminance error (`1B`/`2B`/`4B` on controlled scenes), **`+7.88` to `+20.54 dB` PSNR** (`6.1×`–`113.3×` lower MSE) over equal-GPU-cost MC-PT, `0.000%` denoised fireflies, `0.01%–0.04%` temporal boiling on Sponza, `15/15` CTest, `81/81` Release engine + `159` NRD SPIR-V validation, `0` engine Vulkan/SyncVal errors, and `0.00 MiB` 3-cycle VRAM soak drift.
- **`2B` Real-Time PT (`RR Balanced`, `1995×835 → 3440×1440`):** Cornell **`90.6 / 102.9`** App/GPU FPS, Sandbox 64 **`76.4 / 84.0`**, Two-Room 01–04 **`74.6–87.7 / 82.7–97.2`**, Sponza 01/03/04 **`37.6–41.9 / 39.4–44.5`** (with `~4–5 ms` `3440×1440` SSAA candle composite).
- **`2B` Real-Time PT (`RR Performance`, `1720×720 → 3440×1440`):** Cornell **`111.9 / 129.0`**, Sandbox 64 **`99.9 / 114.8`**, Two-Room **`94.5–98.0 / 109.3–113.9`**, Sponza 01/03/04 **`45.1–50.8 / 48.6–53.9`** (`55.4–67.0` App / `60.0–73.9` GPU without SSAA candle composite); `1B` GI Sponza ran **`48.5–52.1 / 52.1–55.8`**.

### Key Phase 6 Research References
- [Lin, Kettunen, & Wyman (I3D 2026 Best Paper) — ReSTIR PT Enhanced](https://research.nvidia.com/labs/rtr/publication/lin2026restirptenhanced/)
- [Hedstrom et al. (Eurographics 2026) — Stochastic Pairwise MIS](https://research.nvidia.com/labs/rtr/publication/hedstrom2026stochastic/)
- Junkins et al. (HPG 2026 Best Paper) — *Compatibility-Guided Neighbor Selection for ReSTIR*
- Zeng et al. (SIGGRAPH Asia 2025) — *ReSTIR PG: Path Guiding with Spatiotemporally Resampled Paths*
- [Eto & Tokuyoshi (SIGGRAPH Asia 2023) — Bounded VNDF Sampling for Smith–GGX Reflections](https://gpuopen.com/download/Bounded_VNDF_Sampling_for_Smith-GGX_Reflections.pdf)
- [Akenine-Möller et al. (JCGT 2021) — Improved Shader and Texture Level of Detail Using Ray Cones](https://jcgt.org/published/0010/01/01/)

---

## Phase 6.1 — Dynamic Cluster LOD, Temporal Stability, Large-World Precision & Geometry Scaling (`v0.4.1`)

**Status:** **Completed (December 18, 2026 — `v0.4.1`)** · [Executive Plan & Triage Matrix](phase-6.1/README.md) · [Task 8 Shipping Audit & Benchmarks](phase-6.1/task-8.md) · [Phase 6.1 Photo Collection](phase-6.1/6.1-images.md) · [Cluster LOD & Live RTX 3090 CLAS Audit](phase-6.1/cluster-lod-and-clas.md) · [Temporal Stability & ReSTIR Audit](phase-6.1/temporal-stability-and-restir.md) · [Infinite Reverse-Z & Precision Audit](phase-6.1/infinite-reverse-z-and-precision.md) · [2025–2026 Literature Survey](phase-6.1/literature-review-2025-2026.md)

**Strategic Decisions (Research-Verified Before Coding):**
- **Promoted on Live RTX 3090 Proof:** A live `980,000`-triangle / `8.38M`-ray microbenchmark on the baseline RTX 3090 (Ampere, Driver `621.47`) proved **`PREFER_FAST_TRACE_BIT_KHR` CLAS + Cluster-BLAS** beats compacted `VK_KHR` BLAS across every axis (`-24.6%` AS VRAM, `2.47×` initial build, `35.0×` per-frame `61 µs`/10k-cluster cut rebuild, and `+17.6%` faster incoherent path-tracing traversal), while exposing `-42%` `FAST_BUILD` and `2.53×` worst-case-allocation traps. Replaced NVIDIA's archived `nv_cluster_lod_builder` with **`meshoptimizer v1.3` + `clusterlod.h`**.
- **Dropped / Deferred:** Full Wang et al. (SIGGRAPH 2026, `ReSTIR-LoD`) UV-space scatter splatting was dropped from 6.1 (zero benefit under DLSS 4.5 RR, `80–96 B` reservoir bloat, tiled-UV conflicts) in favor of fixing all 7 engine Auto-LOD temporal cascades + sub-pixel hysteresis + dual shadow-terminator mitigation (parked as an optional Phase 7 check). Kept `near = 0.01 m` to preserve Streamline's `minRelativeLinearDepthObjectSeparation`. Compute software rasterization, `VK_EXT_opacity_micromap`, PTLAS, and DGC remain out of scope / deferred to Phase 7.

### Delivered Architecture (Tasks 1–8 & Post-Task-8 `v0.4.1` Polish)
1. **Infinite Reverse-Z, VisBuffer Precision & Phase 6.2 VT Prep ([Precision Dossier](phase-6.1/infinite-reverse-z-and-precision.md)):**
   - Upgraded to Infinite Reverse-Z (`P22 = 0, P32 = n`, `near = 0.01 m`), 5-plane frustum culling, relative Hi-Z bias, translation-free view-space ray/sky unprojection, camera-centered `clipToPrevClip`, unified dynamic scene-derived `rayTMax`, and lifted `ReSTIR-PG` max hash level.
   - Unified all VisBuffer decoders onto shared `shaders/vis_barycentrics.glsl` (Olano & Greer shifted 2D homogeneous edge equations), centralized `material_sample.glsl`, extracted `src/renderer/{culling,geometry_pass}.{hpp,cpp}`, converted shader builds to `cmake/Shaders.cmake`, and replaced hardcoded device feature assumptions with real `vkGetPhysicalDeviceFeatures2` queries (`device_requirements.hpp`).
2. **Root-Cause Dynamic LOD Temporal Stability & Dual Shadow-Terminator Mitigation ([Temporal Audit](phase-6.1/temporal-stability-and-restir.md)):**
   - Eliminated all **7 Auto-LOD breakage cascades** (decoupled LOD from global `geometryKey`, NRD, DLSS-RR, ReSTIR-PG, Hi-Z, and light alias tables; preserved exact rigid `previousModel` motion vectors across LOD changes).
   - Added `rtTopologyChanged` guarding to disable `PT_NO_PREV_TLAS=1` on RT cut changes, and stacked **Hanika (2021)** clamped convex tangent-plane shadow-origin lift + **Chiang, Li & Burley (SIGGRAPH 2019)** smooth horizon factor + `clodRayMismatchLift` across all PT and DI passes (`shaders/shadow_terminator.glsl`).
3. **MLOD v3 Cluster LOD DAG, Foliage Integrity & Adaptive Vertex Compression ([Cluster LOD & CLAS](phase-6.1/cluster-lod-and-clas.md)):**
   - Built offline MLOD v3 Cluster LOD DAGs (`meshoptimizer v1.3` + `clusterlod.h`, `tools/meshlet_builder.cpp`, `<= 64v / 124t`), **Castaño (2010) alpha-coverage-preserving mipmaps** (`tools/alpha_coverage.hpp`), and adaptive compressed GPU vertices (**`20 B CompactVertex` / `24 B PackedVertex` / `28 B WideVertex`**, saving **`210.57 MiB`** on Sponza: `161.73 MiB` packed vs. `372.30 MiB` 48B).
4. **Single-Queue GPU-Driven Cluster Traversal & 2-Pass Conservative Hi-Z ([Hi-Z Culling](rendering/hiz_repair.md)):**
   - Implemented `clod_instances` → `clod_traverse` (unjittered VP + hysteresis) → `clod_cull_predict` / `clod_compact` → **3-`RasterClass` indirect mesh draws** over BDA `ModelRecord` → 4-mip fused `hiz_fast.comp` → `clod_cull_recover` → 3-`RasterClass` recovery draws, with balanced 2D tile grids scaling past `65,535` tiles (verified at `65429×28` = `1,832,005` Auto tiles). Removed legacy `shaders/cull.comp`.
5. **Dual RT Backend — NVIDIA CLAS + Portable `VK_KHR` Fallback ([CLAS Audit](phase-6.1/cluster-lod-and-clas.md)):**
   - **NVIDIA Primary (`-DVKE_RT_CLAS=1`):** Persistent `FAST_TRACE` CLAS resident pool (`clas_pool.{hpp,cpp}`), `OP_TYPE_MOVE_OBJECTS_NV` tight compaction, budget-capped async coarse streaming, post-GeoPass GPU CBLAS assembly (`clas_assembly.{hpp,cpp}`) with LOD-bucketed sharing/caching, `O(1)` `rayQueryGetIntersectionClusterIdNV` fetch, 16-bit alpha dictionaries, and seamless TLAS coexistence with Sponza candle proxies.
   - **Portable Vulkan 1.3 Fallback (`-DVKE_RT_CLAS=0`, `VKE_DISABLE_CLAS=1`):** Static finest-cut DAG `VK_KHR` BLASes with zero inline `vkDeviceWaitIdle` builds and 100% bit-exact LOD 0 parity against CLAS. Added zero-copy in-place TLAS updates on motion.
6. **4-Stage GPU Sponza Candle Flame Pipeline ([Flame Benchmarks](phase-6.1/task-6-benchmarks.md)):**
   - Replaced the brute-force full-screen candle pass with `candle_flame_cull` (10k exact flame AABBs) → `candle_flame_classify` (foreground vs. mirror tiles) → dual 1D indirect `candle_flame_fg` (64t compacted) + `candle_flame_composite` (mirror tiles), cutting `3440×1440` flame compositing from `~4–5 ms` to **`0.63–1.01 ms`**.
7. **1.067B-Triangle Large-World (`10 km`), Non-RTX Advisor & F5 Diagnostics ([224-Job Benchmarks](phase-6.1/task-7-benchmarks.md)):**
   - Shipped the procedural **Large-World (10 km)** scene (`1,066,718,219` LOD 0 tris, `75,894` instances, `18,100` lights, `20 km × 20 km` valley, 15.4K boulders, arches, monoliths, 10–11 km mountain ring, embedded full Intel New Sponza at `(0,0,0)`, and 4 camera presets: `Sponza Courtyard`, `Boulders & Material Plaza`, `Valley Vista (80 m)`, `10 km Peaks Overlook`).
   - Unlocked capability-filtered live **Settings Advisor** probing on non-RTX GPUs (`Native 100%` + `EASU+RCAS 85–50%` × `NRD`) and added `F5 → Geometry and culling` (`geometry_inspector.hpp`) with `7` geometry debug views and live LOD/reset telemetry.
8. **Stability Audit, Auto Cluster LOD Default Flip & Post-Task-8 `v0.4.1` Polish ([Task 8](phase-6.1/task-8.md)):**
   - Passed **`25/25`** `VKE_LOD_STABILITY_AUDIT` pairs (`0` resets, `0` lazy/WFI stalls, `0` NaNs), migrated Sponza to MLOD v3, and promoted **`Auto Cluster LOD`** (`manual_lod_override = -1`) to the shipping default.
   - Added a general **`AlphaMode::Blend` WBOIT pass** (`src/renderer/blend_pass.{hpp,cpp}`, `shaders/blend.{mesh,frag}`, `shaders/blend_composite.comp`) drawn after lighting into `2× R16G16B16A16_SFLOAT` accum/trans targets (dual-path: surface-hugging decals modulating denoised PT lighting + free-standing translucents evaluating forward GGX PBR + RT sun shadows + hemisphere ambient), composited post-reconstruction before candle flames (`3` blend-only Sponza models excluded from opaque raster & RT TLAS via `skipOpaqueRaster`/`skipRtTlas`).
   - Fixed Large-World bulk RT anchor (`bulkAnchorCam`), persisted `cameraFov = 45°` (`35–100°`) and `geometryQuality = 8` (`1.00 px`, `1–10` = `24.00 → 0.25 px`) in `settings.ini` `[Display]`, cleaned up fixed-width `F3` HUD & sectioned `F4` overlay, trimmed legacy debug hotkeys (`T`, `Y`, `0`–`6`, `7`/`8`/`9`, `F1`/`M`), and mounted Two-Room Sandbox area lights flush to the ceiling (`y = 3.995`).

### Verified `v0.4.1` Quality, VRAM & Performance (`3440×1440`, RTX 3090, Driver `621.47`, Auto Cluster LOD)
- **Verification Gates:** `23/23` Release CTest (`12.33 s`), `143/143` CMake-compiled engine SPIR-V (`93` base/KHR + `50` `.clas.spv`) + `159` embedded DXC NRD SPIR-V (`spirv-val --target-env vulkan1.3`), `25/25` `VKE_LOD_STABILITY_AUDIT` pairs (`0` resets, `0` stalls, `0` NaNs), `0.00 MiB` 3-mode soak drift, and `0` engine Vulkan/SyncVal messages.
- **Sponza Geometry+AS VRAM (`VKE_SPONZA_BENCH=15`):** CLAS LOD 0 `609.06 MiB` (`withTlas`, **`-624.41 MiB`** vs. `v0.4.0`) / `667.87 MiB` (`withScene`, **`-649.08 MiB`**); Portable KHR Auto `881.18 MiB` (`withTlas`) / `939.99 MiB` (`withScene`), `0` inline builds. Native `3440×1440` Sponza Auto raster: **`0.596 ms`** static / **`0.641 ms`** pan.
- **`2B` Unified ReSTIR PT Enhanced + ReSTIR-PG (Auto Cluster LOD):**
  - **Cornell Box:** RR Balanced `97.6 / 115.0` App/GPU FPS (`8.70 ms` / `1.61 ms` PT); RR Perf `123.6 / 147.7` (`6.77 ms` / `1.23 ms` PT).
  - **Two-Room Sandbox (01–04):** RR Balanced `78.2–93.1 / 85.9–104.8` App/GPU FPS (`9.54–11.64 ms`); RR Perf `99.4–112.0 / 116.4–126.6` (`7.90–8.59 ms`).
  - **Intel New Sponza (`32.4M` tris + 10k candles + WBOIT, Cam 01, CLAS / KHR):** RR Quality `42.1 / 42.5 FPS` (`23.75 / 23.53 ms`), RR Balanced **`50.5 / 52.8 FPS`** (`19.78 / 18.95 ms`, **`-5.63 ms`** vs. `v0.4.0`), RR Perf **`67.3 / 67.0 FPS`** (`14.85 / 14.92 ms`, **`-5.75 ms`** vs. `v0.4.0`), RR UltraPerf `111.3 / 115.5 FPS`, DLSS Perf + REBLUR `61.2 / 65.7 FPS`, EASU+RCAS 50% + REBLUR `65.2 / 67.8 FPS`; `1B` GI (01/03/04) RR Perf `60.5–72.2 / 67.7–83.4` App/GPU FPS; `ReSTIR DI` Cam 01 `76.9 FPS` RR Perf / `111.6 FPS` DLSS Perf + REBLUR.
  - **Large-World (`1.067B` tris, `75,894` instances, `18,100` lights, CLAS / KHR):** Plaza RR Balanced `75.4 / 68.2 FPS`, RR Perf **`85.8 / 88.4 FPS`**, DLSS Perf + REBLUR `106.7 / 96.6 FPS`, EASU+RCAS 50% + REBLUR `134.6 FPS`; Vista `80 m` RR Balanced `69.5 / 71.3 FPS`, RR Perf **`87.9 / 80.8 FPS`**, DLSS Perf + REBLUR `96.1 / 101.5 FPS`, EASU+RCAS 50% + REBLUR `128.7 FPS` (`ReSTIR DI`: `131.7` / `172.6 FPS`); Courtyard RR Balanced `44.0 / 43.5 FPS`, RR Perf `54.4 / 58.0 FPS`, RR UltraPerf `88.0 FPS`.

### Key Phase 6.1 Research References
- [Kapoulkine (`zeux`, 2025–2026) — `meshoptimizer v1.x` & `clusterlod.h` (*Billions of Triangles in Minutes* / *Redux*)](https://zeux.io/2026/09/30/billions-of-triangles-redux/)
- [NVIDIA (`nvpro-samples`, GDC 2025–2026) — `vk_lod_clusters` & RTX Mega Geometry (`VK_NV_cluster_acceleration_structure` rev 4)](https://github.com/nvpro-samples/vk_lod_clusters)
- [Hanika (*Ray Tracing Gems II*, Ch. 4, 2021) — *Hacking the Shadow Terminator*](https://link.springer.com/chapter/10.1007/978-1-4842-7185-8_4) · [Chiang, Li, & Burley (SIGGRAPH 2019) — *Taming the Shadow Terminator*](https://www.yiningkarlli.com/projects/shadowterminator.html)
- [Castaño (2010) — *Computing Alpha Mipmaps*](http://the-witness.net/news/2010/09/computing-alpha-mipmaps/) · Olano & Greer (*HW Graphics* 1997) — *Triangle Scan Conversion Using 2D Homogeneous Coordinates* · McGuire & Bavoil (*JCGT* 2013) — *Weighted Blended Order-Independent Transparency*
- [Kuth et al. (*Computers & Graphics* 2025) — *Towards Practical Meshlet Compression*](https://arxiv.org/abs/2404.06359)
- Evaluated & Deferred to Phase 7: [Wang et al. (SIGGRAPH 2026 Honorable Mention) — *Real-Time Level-of-Detail Rendering with ReSTIR*](https://research.nvidia.com/labs/rtr/publication/wang2026levelofdetail/) · [van Antwerpen et al. (NVIDIA, HPG 2026 Best Paper) — *Real-Time Path Tracing of Massive Dynamic Foliage*](https://doi.org/10.1145/3820021) · [Gruen et al. (AMD, HPG 2026 Best Paper) — *Ray Tracing Massive Amounts of Animated Geometry*](https://gpuopen.com/learn/ray-tracing-massive-amounts-animated-geometry/)

---

## Phase 6.2 — Virtual Textures, Out-of-Core Streaming & Intel Jungle Ruins (1-Trillion-Triangle Scene)

**Status:** Planned *(Next Milestone)* · [Executive Plan & Triage Matrix](phase-6.2/README.md) · [Virtual Textures & Async Streaming](phase-6.2/virtual-textures-and-streaming.md) · [Intel Jungle Ruins (1T Tris) Plan](phase-6.2/intel-jungle-ruins.md) · [2023–2026 Literature & RTX 3090 Hardware Audit](phase-6.2/literature-and-hardware-audit.md)

**Strategic Decisions (Research- & Hardware-Verified Before Coding):**
- **Software Virtual Texturing (SVT) Chosen Over Hardware Sparse Residency (`vkQueueBindSparse`):** Uses **`128×128` logical + `8 px` BC-aligned border (`144×144` physical, `20.25 KiB` raw BC7/BC5)** tiles packed into **3–4 format-typed `9216×9216` 2D-Array physical atlases** (`BC7_SRGB`, `BC7_UNORM`, `BC5_UNORM`, opt. `BC4` alpha masks) + **1 unified flat BDA page table** with O(1) pre-propagated fallback down to a permanently resident **`<= 128×128` mip-tail slab**. Delivers **4× finer spatial granularity** than hardware sparse (`256×256` BC7 64 KiB pages), **zero Windows 11 WDDM `vkQueueBindSparse` stalls**, **O(1) branchless secondary-ray fallback** (no divergent `sparseTexture*ARB` loops), seamless **`16×` anisotropic filtering** on `REPEAT` materials (analytical `vis_barycentrics.glsl` `dUVdx/dUVdy` computed before `fract(uv)`), full Vulkan 1.3 portability, and a zero-shader-change landing pad for Phase 7 RTX NTC-to-BC7 on-load transcoding.
- **Explicitly Excluded / Deferred from Phase 6.2:** Hardware `VK_IMAGE_CREATE_SPARSE_RESIDENCY_BIT` (WDDM stall risk & coarse pages), loose KTX2 runtime tile streaming (KTX2 Zstd compresses whole mips, not tiles), DirectStorage / GPU GDeflate (CPU LZ4/Zstd sustains 4–10+ GB/s without stealing GPU compute from PT), NVIDIA RTX NTC / Cooperative-Vector neural inference-on-sample & Collaborative/Reuse STF (deferred to Phase 7), and wind-animated Jungle Ruins foliage / PTLAS / Ada+ OMM / volumetrics / refractive water (deferred to Phase 7).

### Planned Architecture & Deliverables (Tasks 1–8)
1. **Dedicated Async DMA Transfer Queue, VFS Streaming & Day-0 Jungle Ruins Inspection:**
   - Enable RTX 3090's unused **Queue Family 1 (`VK_QUEUE_TRANSFER_BIT`, 2 dedicated DMA queues)** + unconditional Vulkan 1.2 **Timeline Semaphores**, rewrite `pak_compiler.cpp` to 2-pass streaming (fixing multi-GB full-RAM OOM & `128 B` path truncation), add `vfs::read_range()` (`FILE_FLAG_OVERLAPPED`), fix `system_telemetry.cpp` to track **Heap 0** (`23.76 GiB` VRAM, excluding `214 MiB` BAR Heap 2), and eliminate per-texture `VkSampler` leaks (`maxSamplerAllocationCount = 4000`).
   - Download **Intel Jungle Ruins** (`Content ID 844047`, `4.0 GB`, `CC BY 4.0`) and run a Day-0 `pxr.Usd` inspection script locking exact unique mesh/tri/texture/UDIM/mirrored-transform counts.
2. **Offline `.vtex` Paged Tile Compiler & Native 4K Sponza Verification:**
   - Compile sidecar **`.vtex`** archives (outside `engine.pak`) containing a contiguous front-loaded `<= 128×128` mip-tail slab, `16 B` tile directory, and independently **LZ4 / Zstd-compressed `144×144` BC7/BC5/BC4 tiles** with Castaño (2010) alpha-coverage mips. Recompile Intel New Sponza's `88` textures at **full native 4K** (lifting `v0.3.1`'s 2K cap, cutting `1,856 MiB` monolithic 4K into `<= 512 MiB` physical VT cache!).
3. **SVT Runtime, Asymmetric Primary/Secondary Filtering & Zero-Reset Temporal Stability:**
   - **Primary VisBuffer (`material_sample.glsl`):** Exact hardware **`16×` aniso `textureGrad` + deterministic 2-mip trilinear** (`8 px` borders) keeping DLSS 4.5 RR & NRD demodulation guides razor-sharp.
   - **Secondary PT Bounces (`ray_cone.glsl`):** **Stochastic Mip Selection + single-tap bilinear/STF** (*Pharr et al., I3D 2024 Best Paper*) — unbiased for non-linear BSDFs and halves secondary TMU bandwidth — plus elevated-priority pinned alpha masks (`>= 256×256`).
   - **Unified Feedback & Capped LRU (`Disney SIGGRAPH 2025`):** `1/8×1/8` primary + stochastic `1/64` secondary hits write a `128 KiB` deduplicated atomic hash table (`< 0.03 ms` compact); `VK_EXT_memory_budget` Heap-0 auto-sizes the cache (`~512 MiB` on 8 GB / `~1 GiB` on 12–16 GB / `~1.3–1.6 GiB` on 24 GB RTX 3090); per-texture smooth float **`minLod` fade ramp** + 1-mip-step streaming guarantee **0 global DLSS-RR/NRD/ReSTIR history resets**.
4. **OpenUSD Importer (`tools/import_usd.py`), Two-Level Spatial Cell Streaming & Conditional Cluster Paging:**
   - Python `pxr`/OpenUSD importer preserves prototype instancing (never flattening ~9M instances!), bakes `det < 0` mirrored prototypes cleanly, tightens alpha-card leaf polygons offline (helping Ampere RT without HW OMM), compiles unique prototypes → MLOD v3 + `.vtex`, and bins ~9M instances into `16–32 m` spatial cells (`.instbin`) + coarse merged distant cell proxies.
   - GPU **Two-Level `Cell → Active Instance` Culling** (`1K–16K` cell AABBs → active `~50K–300K` raster & TLAS window + 1 merged proxy per distant forest cell) eliminates flat 9M-instance VRAM explosion (`~18–20 GiB`) and `65,535` batched `groupCountY` overflows. Plugs conditional MLOD v3 cluster-page streaming onto the shared DMA/LRU engine if Day-0 `844047` unique geometry exceeds `~1.5–2 GiB` (or for 8 GB GPUs).
5. **Intel Jungle Ruins Integration (`>1T` Instanced Tris), Thin-Walled Foliage Translucency & Verification:**
   - Add a lightweight thin-walled diffuse foliage transmission lobe (preserving `64 B` `PtPackedReservoir` and `< 0.1%` white-furnace conservation) for backlit rainforest canopies.
   - Ship **3 tiered density presets** in the ESC scene menu: **`Hero Temple & Clearing`** (8 GB safe), **`Dense Canopy`** (12–16 GB), and **`Full 1-Trillion-Triangle Jungle`** (24 GB RTX 3090 showcase), alongside F5 VT/streaming diagnostics, Advisor calibration, and `3440×1440` benchmarks vs. 4096-spp MC-PT reference.

### Key Phase 6.2 Research References
- [Intel Labs & Traverse Research (March–June 2025) — *Jungle Ruins Scene Package* (`Content ID 844047`, `CC BY 4.0`) & *Path Tracing a Trillion Triangles*](https://traverse.nl/path-tracing-a-trillion-triangles-with-intel/)
- [Lee, Zeichner, & Li (Walt Disney Animation Studios, SIGGRAPH 2025 Talks) — *A Texture Streaming Pipeline for Real-Time GPU Ray Tracing*](https://doi.org/10.1145/3721239.3734098)
- [Pharr, Wronski, Salvi, & Fajardo (I3D 2024 Best Paper) — *Filtering After Shading with Stochastic Texture Filtering*](https://arxiv.org/abs/2407.06107)
- [Wronski, Pharr, & Akenine-Möller (I3D 2025) — *Improved Stochastic Texture Filtering Through Sample Reuse*](https://arxiv.org/abs/2504.05562) · [Akenine-Möller et al. (HPG 2025) — *Collaborative Texture Filtering*](https://arxiv.org/abs/2506.17770)
- Evaluated & Deferred to Phase 7: [Belcour & Benyoub (Intel, HPG 2025) — *Hardware Accelerated Neural Block Texture Compression with Cooperative Vectors*](https://arxiv.org/abs/2506.06040) · [Fujieda & Harada (AMD, SIGGRAPH Asia 2026) — *AF-NTC*](https://arxiv.org/abs/2611.12650) · NVIDIA RTX NTC (`VK_NV_cooperative_vector`)

---

## Phase 7 — Radiance Caching, Open-World Scale & Advanced Transport

**Status:** Planned

- **NRC (`VK_NV_cooperative_vector`) vs. SHaRC:** Benchmark optional deep-bounce ($k \ge 3$) neural and spatial-hash radiance caches (plus 2026 production baselines such as ORCA and JCGT 2026 BVH-encoded NRC) against `v0.4.1`'s unbiased ReSTIR PT Enhanced baseline and 4096-spp MC reference — including dense rainforest canopy undergrowth in Intel Jungle Ruins.
- **Neural Texture Compression (`RTXNTC` / Cooperative Vectors):** Layer optional **NTC Inference-on-Load (transcode-to-BC7)** directly onto Phase 6.2's SVT BC7 tile cache (zero shader rewrites), plus benchmark Belcour & Benyoub (HPG 2025) and AF-NTC (SIGGRAPH Asia 2026).
- **Floating-Origin Open-World Scale (`10 km`–`100 km+`):** Pair FP64 CPU world transforms with camera-relative FP32 GPU transforms, TLAS matrices, lights, ReSTIR reservoir `rcPos` origin-delta shifts, and multi-kilometer spatial guiding/radiance grids, plus optional **PTLAS** (`VK_NV_partitioned_acceleration_structure`) for `10,000+` dynamic instances.
- **Wind-Animated Jungle Foliage & Ada/Blackwell Hardware RT:** Unlock wind-animated Intel Jungle Ruins via **PTLAS** (`7×` dynamic update speedup) + tetrahedral-cage animated RT (`TetCageAPI`, HPG 2026) and optional hardware-gated **Ada/Blackwell `VK_EXT_opacity_micromap` (OMM)** fast-path (HPG 2026 *Massive Dynamic Foliage*).
- **Advanced Path Transport:** Evaluate **ReSTCV** (*SIGGRAPH 2026*) chromatic control variates, forward & multi-layer reservoir splatting (*SIGGRAPH 2025/2026*, plus telemetry-gated *ReSTIR-LoD* UV shifts if extreme aggressive LODs are ever needed), physically refractive dielectrics (water/glass beyond `v0.4.1` WBOIT), participating media (volumetric jungle mist), and bidirectional caustics (*ReSTIR BDPT*, *SIGGRAPH 2026*).

See [Future Work](planning/future-work.md) for full details and open coverage items.
