# Engine Roadmap

This roadmap tracks MaksimEngine's architectural milestones from offline asset compilation and bindless mesh shaders through hardware ray tracing, ReSTIR DI, NVIDIA NRD / DLSS 4.5 Ray Reconstruction, and **full-resolution Unified ReSTIR PT Enhanced (`v0.4.0`)**.

## Milestone Summary

| Release / Phase | Status | Highlights |
| :--- | :--- | :--- |
| **Phases 0–3.7** | Completed | KTX2/GLB asset compiler, bindless PBR, Task/Mesh shaders, 64-bit Visibility Buffer, 6 discrete meshlet LODs, analytical UV derivatives, VFS (`engine.pak`), HUD/profiler |
| **Phase 4 / 4.1** | Completed | Hardware ray-traced shadows (`VK_KHR_ray_query`), per-LOD BLAS/TLAS swapping, conservative two-pass Hi-Z repair, temporal HDR foundation, Model K DLAA/DLSS, NVIDIA Reflex |
| **Phase 5 (`v0.3.0`)** | Completed *(2026-11-14)* | Multi-instance opaque scenes, emissive area lighting, 48B packed surfaces, 32B reservoirs, full ReSTIR DI, 4096-spp direct reference |
| **Phase 5.1 (`v0.3.1`)** | Completed *(2026-11-25)* | DLSS 4.5 Ray Reconstruction (`preset F`), statically linked native Vulkan NVIDIA NRD (`RELAX`/`REBLUR`), Two-Room Sandbox (`0.53°` sun), Cornell Box, Intel New Sponza (2022), Win32 Mailbox pacing fix, EASU/RCAS spatial scaling + live Advisor |
| **Phase 6 (`v0.4.0`)** | **Completed *(2026-12-08)*** | Independent 4096-spp N-bounce MC-PT reference, **100% full-resolution Wavefront Unified ReSTIR PT Enhanced**, non-neural 4-lobe vMF **ReSTIR-PG**, uncorrelated 32-cand RR inputs, output-res 4×→16× SSAA primary + mirror-reflected candle composite, persistent PT settings & 11-view F5 diagnostics |
| **Phase 6.1** | Planned | Dynamic LOD temporal stability (Cluster LOD DAG / RTX Mega Geometry / LOD-aware ReSTIR) & infinite Reverse-Z / large-world camera & culling precision |
| **Phase 6.2** | Planned | Virtual textures |
| **Phase 7** | Planned | Optional NRC (`VK_NV_cooperative_vector`) & SHaRC radiance caches, FP64/camera-relative floating origin (`10 km`–`100 km+`), ReSTCV, refractive glass & volumetrics |

---

## Completed Foundation (Phases 0–4.1)

- **Phases 0–2 (Asset Pipeline, Bindless & PBR):** Built `tools/model_compiler.cpp` (`fastgltf`, `tinyobjloader`, `toktx` KTX2 BC7/BC5 embedded inside self-contained `.glb` files), unbounded Vulkan 1.2 descriptor arrays, global material/vertex SSBOs, and Cook-Torrance PBR shading.
- **Phases 3–3.7 (Meshlets, Visibility Buffer, LODs & Ergonomics):** Replaced vertex pipelines with Task/Mesh shaders (`meshoptimizer` 64v/124t clusters), decoupled rasterization via a 64-bit `R32G32_UINT` visibility buffer with analytical compute barycentrics and closed-form screen-space UV derivatives (`textureGrad` + 16× anisotropy), added 6 border-locked discrete meshlet LODs selected by sub-pixel projected geometric error ($\le 1.0\text{ px}$), added a memory-mapped VFS (`engine.pak`), and built `settings.ini` persistence, ESC menus, `F3` HUD, and `F4` rolling frame-time graphs.
- **Phase 4 (Hardware Ray-Traced Shadows):** Enabled `VK_KHR_acceleration_structure` and `VK_KHR_ray_query` inline in deferred compute shading, with per-LOD BLASes (`lodBlas[0..5]`) dynamically swapped into the TLAS (`Y` toggle) to match visible geometry silhouettes.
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

**Status:** **Completed (December 8, 2026)** · [Architecture Guide](rendering/restir_pt.md) · [Benchmarks & Verification](6/task8-optimization-and-verification-report.md) · [Photo Collection (95 Captures)](6/6-images.md)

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
7. **Distribution (`v0.4.0`):**
   - **December 9 refresh:** Switched clean-install default lighting to `Direct Only (ReSTIR DI)` at 1920×1080 Native (with `1B`/`2B`/`4B` ReSTIR PT selectable in Settings), fixed non-uniform `EmitMeshTasksEXT` control flow in `shader.task`, added AS scratch offset alignment, degenerate visibility ray guards, one-time GPU buffer zero-initialization, per-dispatch `VK_NV_device_diagnostic_checkpoints` + `VK_EXT_device_fault` buffer-range matching in `crash.log`, and GPU driver-update guidance in the `VK_ERROR_DEVICE_LOST` (`VkResult -4`) dialog. Verified on the RTX 3090 across 120-frame clean startups under Core + Synchronization Validation, 3-scene ReSTIR PT smoke suites, `72/72` bit-exact Hi-Z checks, `81/81` Release SPIR-V validations, and `15/15` CPU tests.
   - `MaksimEngine-v0.4.0-Portable.zip` (`79.51 MiB`, SHA-256 `5B2F840936BF3A09A7B6F8EFE25B0493164FB56727BED4BD14B3E8B49B6E6EFB`) — stripped `17.97 MiB` Release binary (zero external MinGW DLLs), `40.24 MiB` `engine.pak` (`92` files: `81` SPIR-V shaders, `10` GLBs, `1` KTX2), NVIDIA Streamline/DLSS/RR/Reflex DLLs, notices, and MSVC runtimes.
   - `MaksimEngine-v0.4.0-Portable-Sponza.zip` (`835.07 MiB`, SHA-256 `FF9740E546100F38E1AD3719D081AEC2120F6D2B3B1A322170AF93F1CD5D45EF`) — everything above plus Intel New Sponza (2022) (`base`, `curtains`, `ivy`, `trees`, `candles` + CC BY 4.0 credits).

### Verified `v0.4.0` Quality & Performance (`3440×1440`, RTX 3090, NO EASU, Force LOD 0)
- **Accuracy & Stability:** `0.044%–0.134%` unbiased mean luminance error (`1B`/`2B`/`4B` on controlled scenes), **`+7.88` to `+20.54 dB` PSNR** (`6.1×`–`113.3×` lower MSE) over equal-GPU-cost MC-PT, `0.000%` denoised fireflies, `0.01%–0.04%` temporal boiling on Sponza, `15/15` CTest, `81/81` Release engine + `159` NRD SPIR-V validation, `0` engine Vulkan/SyncVal errors, and `0.00 MiB` 3-cycle VRAM soak drift.
- **`2B` Real-Time PT (`RR Balanced`, `1995×835 → 3440×1440`):** Cornell **`90.6 / 102.9`** App/GPU FPS, Sandbox 64 **`76.4 / 84.0`**, Two-Room 01–04 **`74.6–87.7 / 82.7–97.2`**, Sponza 01/03/04 **`37.6–41.9 / 39.4–44.5`** (with `~4–5 ms` `3440×1440` SSAA candle composite).
- **`2B` Real-Time PT (`RR Performance`, `1720×720 → 3440×1440`):** Cornell **`111.9 / 129.0`**, Sandbox 64 **`99.9 / 114.8`**, Two-Room **`94.5–98.0 / 109.3–113.9`**, Sponza 01/03/04 **`45.1–50.8 / 48.6–53.9`** (`55.4–67.0` App / `60.0–73.9` GPU without SSAA candle composite); `1B` GI Sponza runs **`48.5–52.1 / 52.1–55.8`**.

### Key Phase 6 Research References
- [Lin, Kettunen, & Wyman (I3D 2026 Best Paper) — ReSTIR PT Enhanced](https://research.nvidia.com/labs/rtr/publication/lin2026restirptenhanced/)
- [Hedstrom et al. (Eurographics 2026) — Stochastic Pairwise MIS](https://research.nvidia.com/labs/rtr/publication/hedstrom2026stochastic/)
- Junkins et al. (HPG 2026 Best Paper) — *Compatibility-Guided Neighbor Selection for ReSTIR*
- Zeng et al. (SIGGRAPH Asia 2025) — *ReSTIR PG: Path Guiding with Spatiotemporally Resampled Paths*
- [Eto & Tokuyoshi (SIGGRAPH Asia 2023) — Bounded VNDF Sampling for Smith–GGX Reflections](https://gpuopen.com/download/Bounded_VNDF_Sampling_for_Smith-GGX_Reflections.pdf)
- [Akenine-Möller et al. (JCGT 2021) — Improved Shader and Texture Level of Detail Using Ray Cones](https://jcgt.org/published/0010/01/01/)

---

## Phase 6.1 — Dynamic LOD Temporal Stability & Large-World Precision

**Status:** Planned

1. **Cluster LOD DAG & RTX Mega Geometry:** Prototype a crack-free cluster DAG feeding both raster meshlets and optional `VK_NV_cluster_acceleration_structure` (CLAS/cluster BLAS) with automatic fallback to standard `VK_KHR_acceleration_structure`.
2. **LOD-Aware ReSTIR Surface Mapping:** Evaluate *Real-Time Level-of-Detail Rendering with ReSTIR* (SIGGRAPH 2026) to preserve temporal history across dynamic LOD transitions so automatic screen-space LOD can replace the Force LOD 0 default.
3. **Infinite Reverse-Z & Culling/Ray Precision:** Upgrade from finite `0.01–1000` Reverse-Z to infinite Reverse-Z with 5-plane frustum culling, relative Hi-Z depth bias, view-space ray/sky unprojection, unified dynamic ray `tMax`, and optional sub-cm (`1 mm`) near-plane hardening.

---

## Phase 6.2 — Virtual Textures

Add virtual textures. Research the approach when we reach this phase.

---

## Phase 7 — Radiance Caching, Open-World Scale & Advanced Transport

**Status:** Planned

- **NRC (`VK_NV_cooperative_vector`) vs. SHaRC:** Benchmark optional deep-bounce ($k \ge 3$) neural and spatial-hash radiance caches against `v0.4.0`'s unbiased ReSTIR PT Enhanced baseline and 4096-spp MC reference.
- **Floating-Origin Open-World Scale (`10 km`–`100 km+`):** Pair FP64 CPU world transforms with camera-relative FP32 GPU transforms, TLAS matrices, ray-origin offsets, and multi-kilometer spatial guiding/radiance grids.
- **Advanced Path Transport:** Evaluate ReSTCV (*SIGGRAPH 2026*) chromatic control variates, multi-layer reservoir splatting, transmissive/refractive dielectrics, participating media, and bidirectional caustics.

See [Future Work](planning/future-work.md) for full details and open coverage items.
