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
| **Phase 6.1** | [In progress](phase-6.1/task-1.md) | GPU-driven MLOD v3 Cluster LOD DAG (`meshoptimizer v1.3` + `clusterlod.h`), `FAST_TRACE` CLAS / portable KHR dual RT, root-cause Auto-LOD temporal stability + Hanika/Chiang shadow terminator, Infinite Reverse-Z + shifted homogeneous VisBuffer, `24 B` vertex compression (`-600–750 MiB` Sponza), candle tile/Hi-Z culling, and `10 km` Large-World stress suite |
| **Phase 6.2** | Planned | Software Virtual Texturing (`144×144` BC7/BC5 atlases, O(1) BDA page table, `.vtex` async Queue Family 1 DMA, asymmetric `16×` aniso + secondary STF), OpenUSD importer & two-level spatial cell streaming, and **Intel Jungle Ruins** (`>1T` instanced tris, `~9M` instances) |
| **Phase 7** | Planned | Optional NRC (`VK_NV_cooperative_vector`) & SHaRC radiance caches, RTX NTC-to-BC7 on-load transcoding, FP64/camera-relative floating origin (`10 km`–`100 km+`), wind-animated Jungle Ruins + PTLAS / `TetCageAPI` / Ada+ OMM, ReSTCV, reservoir splatting, refractive glass & volumetrics |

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

## Phase 6.1 — Dynamic Cluster LOD, Temporal Stability, Large-World Precision & Geometry Scaling

**Status:** **Completed (December 17, 2026 — Tasks 1–8)** · [Executive Plan & Triage Matrix](phase-6.1/README.md) · [Task 8 Shipping Audit & Benchmarks](phase-6.1/task-8.md) · [Cluster LOD & Live RTX 3090 CLAS Audit](phase-6.1/cluster-lod-and-clas.md) · [Temporal Stability & ReSTIR Audit](phase-6.1/temporal-stability-and-restir.md) · [Infinite Reverse-Z & Precision Audit](phase-6.1/infinite-reverse-z-and-precision.md) · [2025–2026 Literature Survey](phase-6.1/literature-review-2025-2026.md)

**All 8 tasks of Phase 6.1 are complete & verified:** [Task 1](phase-6.1/task-1.md) covers Infinite Reverse-Z, precision core, renderer extraction, shader build rules, feature queries, and initial VT prep; [Task 2](phase-6.1/task-2.md) fixes all 7 Auto-LOD temporal cascades + dual shadow terminators; [Task 3](phase-6.1/task-3.md) adds the offline MLOD v3 hierarchy, alpha-coverage mipmaps, and 24 B packed vertices; [Task 4](phase-6.1/task-4.md) adds GPU cluster DAG traversal, 3-stage compaction, 4-mip shared-memory Hi-Z, and 3-class indirect mesh draws; [Task 5](phase-6.1/task-5.md) delivers the dual RT backend (NVIDIA CLAS + Portable Static DAG KHR with 100% bit-exact LOD 0 parity and `-621.73 MiB` Sponza VRAM); [Task 6](phase-6.1/task-6.md) adds GPU per-flame culling, tile classify, and compacted foreground/mirror compositing (`2.075–3.644 ms` saved at `3440×1440`, [benchmarks](phase-6.1/task-6-benchmarks.md)); [Task 7](phase-6.1/task-7.md) delivers the **1.067B-triangle** (`75,894`-instance) Large-World + embedded Sponza scene, 50K+ scaling + zero-copy TLAS motion updates (`78–80 FPS` rotating/moving), F5 diagnostics + live `1–10` Geometry quality slider, and non-RTX Advisor ([benchmarks](phase-6.1/task-7-benchmarks.md)); and [Task 8](phase-6.1/task-8.md) passes the **25/25** 5-scene × 5-mode `VKE_LOD_STABILITY_AUDIT` (`0` resets, `0` stalls, `0` NaNs), migrates root `assets/models/sponza` to MLOD v3, flips the shipping default to **Auto Cluster LOD**, and completes final `3440×1440` shipping benchmarks (Sponza 01 2B PT RR Perf **`14.39 ms` / `69.48 FPS`**, `-6.21 ms` vs `v0.4.0`; 1.067B Large-World **`85.5–85.7 FPS`** RR Perf / **`100.6–107.1 FPS`** DLSS Perf + REBLUR), `23/23` CTest, `143/143` `spirv-val`, `0.00 MiB` 3-cycle soak drift, and `0` engine Vulkan/SyncVal messages. Follow the [ordered plan](phase-6.1/README.md#6-ordered-phase-61-implementation-plan-tasks-18) for full details.

**Strategic Pivots (Research-Verified Before Coding):**
- **Promoted on Live RTX 3090 Proof:** A live `980,000`-triangle / `8.38M`-ray microbenchmark on this machine's RTX 3090 (Ampere, Driver `621.47`) proved **`PREFER_FAST_TRACE_BIT_KHR` CLAS + Cluster-BLAS** beats compacted `VK_KHR` BLAS across every axis (`-24.6%` AS VRAM, `2.47×` initial build, `35.0×` per-frame `61 µs`/10k-cluster cut rebuild, and `+17.6%` faster incoherent path-tracing traversal), while exposing `-42%` `FAST_BUILD` and `2.53×` worst-case-allocation traps. NVIDIA archived `nv_cluster_lod_builder` in late 2025 in favor of **`meshoptimizer v1.x` + `demo/clusterlod.h`**.
- **Dropped from Original 6.1 Draft:**
  - **Full Wang et al. (SIGGRAPH 2026) UV-space scatter splatting (`ReSTIR-LoD`):** Zero benefit under DLSS 4.5 RR (`effectiveAblation = 1`), bloats the `64 B` cache-line `PtPackedReservoir` to `80–96 B`, struggles with tiled architectural UVs, and conflicts with zero-atomic split-temporal gather. Replaced by fixing the **7 concrete Auto-LOD breakage cascades** in the engine + sub-pixel unjittered Cluster LOD (`<= 0.5–1.0 px`) + hysteresis + dual shadow-terminator mitigation (retaining only identity decoupling from Wang et al., and parking scatter-splatting as a telemetry-gated Phase 7 option).
  - **`1 mm` (`0.001 m`) Default Near Plane:** Yields zero FP32 Reverse-Z depth precision gain while tightening Streamline's `minRelativeLinearDepthObjectSeparation = 40.0` (`viewZ / near`) 10× to `4 cm`. Keep `0.01 m` default (optional down to `0.005 m`).
- **Evaluated During Research & Excluded from Phase 6.1:**
  - **Compute Software Rasterization:** HW mesh shaders already cost `1.26–1.79 ms` at Force LOD 0 (`32.4M` tris) and drop under `0.7 ms` with Cluster LOD; SW raster breaks clean `D32_SFLOAT` / DLSS-RR integration for `< 0.2 ms` gain.
  - **`VK_EXT_opacity_micromap` (OMM), `VK_NV_partitioned_acceleration_structure` (PTLAS) & `VK_EXT_device_generated_commands` (DGC):** Deferred to Phase 7 (Ampere lacks hardware OMM silicon and only `4.2%` of Sponza tris are alpha-masked in RT; Sponza's ~380 TLAS instances build in `0.014–0.017 ms`; 3 indirect mesh draws don't need DGC).

### Planned Architecture & Deliverables (Tasks 1–8)
1. **MLOD v3 Cluster LOD DAG, Foliage Integrity & `24 B` Vertex Compression:**
   - Upgrade `meshoptimizer` (`v0.21 → v1.3`) + integrate `demo/clusterlod.h` (`meshopt_buildMeshletsSpatial`, position-aware `meshopt_partitionClusters`, `simplify_dilate_borders`, `<= 64v / 124t` preserving the 64-bit `R32G32_UINT` VisBuffer ABI with `4.29B` cluster / `16.77M` instance capacity).
   - Add normal + stronger `alphaMode=MASK` UV weights, lock **only inter-group & inter-material borders** (fixing the `562,736`-tri Sponza tree LOD 2..5 `SimplifyLockBorder` stall!), add **Castaño (2010) alpha-coverage-preserving mipmaps**, and align primary raster (`shader.frag:16`) with RT foliage mip LOD.
   - Compress `Vertex` (`48 B → 24 B`) and drop dead LOD 1–5 `RayAlphaTri` / meshlet arrays + duplicate `lodIndexBuffers` + permanent host staging — reclaiming **`~600–750 MiB`** (`-50%`) of Sponza geometry+AS VRAM.
2. **Single-Queue GPU-Driven Cluster Traversal & 2-Pass Conservative Hi-Z:**
   - Extract culling/draw/BLAS residency out of 3,424-line `demo/main.cpp` into `src/renderer/{culling,geometry_pass}.{hpp,cpp}` and refactor `CMakeLists.txt`'s 81-shader rules to a table-driven macro.
   - Run `clod_traverse.comp` (unjittered VP, monotonic group error `<= 0.5–1.0 px` with `0.75 px` coarsen hysteresis, bounded `<= 2–4 px` non-frustum-culled off-screen cut for RT) feeding Predict/Recover conservative Hi-Z into **3 `RasterClass` `vkCmdDrawMeshTasksIndirectEXT` calls** over BDA `ModelRecord` — eliminating 149 per-model CPU binds, the `maxBatches = 64` cap, and `cull.comp:159`'s hardcoded `45°` FOV while preserving `144/144` exact Hi-Z parity.
3. **[Dual RT Backend — `VK_NV_cluster_acceleration_structure` (CLAS) + Portable `VK_KHR` Fallback](phase-6.1/task-5.md):**
   - **NVIDIA Primary (`-DVKE_RT_CLAS=1`):** Persistent `FAST_TRACE` CLAS pool packed tightly via `OP_TYPE_MOVE_OBJECTS_NV` / `EXPLICIT_DESTINATIONS` (avoiding `2.53×` worst-case bloat), transient build-time `vec3` gather (`0 B` persistent vertex duplication), budget-capped async coarse streaming, post-GeoPass GPU-driven CBLAS assembly with **BLAS Sharing, Caching & Merging** (`vk_lod_clusters`), `O(1)` `rayQueryGetIntersectionClusterIdNV` material/vertex fetch eliminating `146.9 MiB` `lodIndexBuffers` & `RtMaterialRun` binary search, and seamless TLAS coexistence with Sponza's `115` wax + `115` flame proxy KHR BLASes.
   - **Portable Vulkan 1.3 Fallback (`-DVKE_RT_CLAS=0`, testable via `VKE_DISABLE_CLAS=1`):** Static compacted LOD-0 `VK_KHR` BLASes extracted from the same MLOD v3 DAG for AMD RDNA / Intel Arc / non-CLAS GPUs — zero interactive `BlasStreamer` or `vkDeviceWaitIdle` stalls, with verified bit-exact LOD 0 hit parity against CLAS.
4. **Root-Cause Dynamic LOD Temporal Stability & Dual Shadow-Terminator Mitigation:**
   - Fix all **7 Auto-LOD breakage cascades**: decouple `lod`/`rtLod` from global `geometryKey`, `temporal.cpp:329`, ReSTIR PT/DI `frame.geometry`, `22 MiB` ReSTIR-PG reset, CPU light-alias rebuild, Hi-Z `occlusion.hpp`, `deferred.comp:241`, `pt_final_shade.comp:208`, and `restore_previous_fast` (`scene.hpp:44-67`, preserving exact `previousModel` rigid motion vectors).
   - Add `rtCutKey` + `rtTopologyChanged` to disable `useStaticTemporal` (`PT_NO_PREV_TLAS=1`) whenever the RT cut changes (eliminating inverse-visibility MIS firefly bias on static-scene camera moves!).
   - Stack **Hanika (2021, *RTG II* Ch. 4)** clamped convex tangent-plane shadow-origin lift under Wächter–Binder (2019) + **Chiang, Li & Burley (SIGGRAPH 2019)** smooth horizon factor $G' = -G^3 + G^2 + G$ across all PT & DI passes (~15 FLOPs, zero G-buffer/MV distortion).
5. **Infinite Reverse-Z, Camera-Centered Reprojection & Shared `vis_barycentrics.glsl`:**
   - Switch to Infinite Reverse-Z (`P22 = 0, P32 = n`, `near = 0.01 m`, finite Streamline `cameraFar` sentinel — verified natively supported in local NRD `v4.18.0` & Streamline `2.14.16` source), 5-plane frustum culling (fixing `cull.comp:96` NaN), relative Hi-Z bias (`shader.task:131` & `cull.comp:140`), translation-free view-space ray/sky unprojection (all 4 GPU `inverse(VP)` sites), **camera-centered `clipToPrevClip`** (`reconstruction_settings.hpp:67-69`), unified dynamic `rayTMax` (31 sites across 13 shaders while keeping 5 NRD sun-miss `100.0` sentinels decoupled), and `ReSTIR-PG` max hash level lift (`restir_pt_pg.hpp:149`).
   - Unify all 4 VisBuffer decoders onto shared `shaders/vis_barycentrics.glsl` using **scale-normalized shifted 2D homogeneous edge equations** (Olano & Greer 1997), fixing `clip.w <= 0` straddling and sky-hole bugs in `mc_pathtrace.comp` and `pt_initial.comp`.
   - Honest FP32 envelope: supports `0.01 m` foreground to **`10+ km` distant vistas** viewed from within `<= 1 km` of world origin; full `10–100 km+` floating-origin camera traversal remains in Phase 7.
6. **Sponza `candle_flame_composite.comp` Tile/Hi-Z Culling & GPU Timer:**
   - Give `candle_flame_composite.comp` (`3.93–5.02 ms` untimed in `v0.4.0`) its own `gpu_timing` slot, fix Infinite Reverse-Z (`tMax=1000`, `inverse(VP)`), and project the `115` flame cluster AABBs into `8×8` screen-tile bitmasks + Hi-Z depth early-reject before `4×`/`16×` SSAA ray loops (**`-2.0 to -3.0 ms`** on `3440×1440` Sponza).
7. **Large-World Stress Scene (`0.05 m → 10 km`), Phase 6.2 VT Prep, Portability & F5 Diagnostics:**
   - Add a procedural **Large-World LOD & Precision Stress Scene** (`0.05 m → 10 km`, high instance count, scripted flythrough) to genuinely validate Infinite Reverse-Z, >5 km Hi-Z, and multi-kilometer Cluster LOD.
   - Prepare Phase 6.2 Virtual Textures & Jungle Ruins at zero 6.1 runtime cost: reserve MLOD v3 UV/texel-density metadata + page-aligned cluster groups, protect exact `dUVdx/dUVdy` in `vis_barycentrics.glsl`, centralize all `27` `textures[...]` calls into `material_sample.glsl`, fix `capacity_for()` (`2^23 → 2^24`), migrate `modelTable`/`materialSSBO` to `DEVICE_LOCAL`, and fix `descriptorPool` sampler overcommit.
   - Replace hardcoded RTX 3090 feature assumptions (`device.cpp:539`) with real `vkGetPhysicalDeviceFeatures2` queries, unlock the **Recommend... Advisor** on non-RTX GPUs, and add F5 Cluster LOD / sub-pixel density / RT-vs-Raster delta / Reverse-Z depth-ULP / live temporal-reset diagnostics.
8. **Automated `VKE_LOD_STABILITY_AUDIT` & Auto-LOD Default Flip:**
   - Enforce `0` temporal/denoiser/PG resets, `0` lazy BLAS stalls, `>= 40 dB` Auto-vs-LOD0 PSNR (`<= 1.5 dB` single-frame dip), motion-compensated popping parity, `ff10x == 0`, `<= 0.1%` dark-blotch, and `<= 2%` light-leak across all 5 render modes — then replace `Force LOD 0` with **`Auto Cluster LOD`** as the default!

### Key Phase 6.1 Research References
- [Kapoulkine (`zeux`, 2025–2026) — `meshoptimizer v1.x` & `clusterlod.h` (*Billions of Triangles in Minutes* / *Redux*)](https://zeux.io/2026/09/30/billions-of-triangles-redux/)
- [NVIDIA (`nvpro-samples`, GDC 2025–2026) — `vk_lod_clusters` & RTX Mega Geometry (`VK_NV_cluster_acceleration_structure` rev 4)](https://github.com/nvpro-samples/vk_lod_clusters)
- [Hanika (*Ray Tracing Gems II*, Ch. 4, 2021) — *Hacking the Shadow Terminator*](https://link.springer.com/chapter/10.1007/978-1-4842-7185-8_4) · [Chiang, Li, & Burley (SIGGRAPH 2019) — *Taming the Shadow Terminator*](https://www.yiningkarlli.com/projects/shadowterminator.html)
- [Castaño (2010) — *Computing Alpha Mipmaps*](http://the-witness.net/news/2010/09/computing-alpha-mipmaps/) · Olano & Greer (*HW Graphics* 1997) — *Triangle Scan Conversion Using 2D Homogeneous Coordinates*
- [Kuth et al. (*Computers & Graphics* 2025) — *Towards Practical Meshlet Compression*](https://arxiv.org/abs/2404.06359)
- Evaluated & Deferred to Phase 7: [Wang et al. (SIGGRAPH 2026 Honorable Mention) — *Real-Time Level-of-Detail Rendering with ReSTIR*](https://research.nvidia.com/labs/rtr/publication/wang2026levelofdetail/) · [van Antwerpen et al. (NVIDIA, HPG 2026 Best Paper) — *Real-Time Path Tracing of Massive Dynamic Foliage*](https://doi.org/10.1145/3820021) · [Gruen et al. (AMD, HPG 2026 Best Paper) — *Ray Tracing Massive Amounts of Animated Geometry*](https://gpuopen.com/learn/ray-tracing-massive-amounts-animated-geometry/)

---

## Phase 6.2 — Virtual Textures, Out-of-Core Streaming & Intel Jungle Ruins (1-Trillion-Triangle Scene)

**Status:** Planned · [Executive Plan & Triage Matrix](phase-6.2/README.md) · [Virtual Textures & Async Streaming](phase-6.2/virtual-textures-and-streaming.md) · [Intel Jungle Ruins (1T Tris) Plan](phase-6.2/intel-jungle-ruins.md) · [2023–2026 Literature & RTX 3090 Hardware Audit](phase-6.2/literature-and-hardware-audit.md)

**Strategic Decisions (Research- & Hardware-Verified Before Coding):**
- **Software Virtual Texturing (SVT) Chosen Over Hardware Sparse Residency (`vkQueueBindSparse`):** Uses **`128×128` logical + `8 px` BC-aligned border (`144×144` physical, `20.25 KiB` raw BC7/BC5)** tiles packed into **3–4 format-typed `9216×9216` 2D-Array physical atlases** (`BC7_SRGB`, `BC7_UNORM`, `BC5_UNORM`, opt. `BC4` alpha masks) + **1 unified flat BDA page table** with O(1) pre-propagated fallback down to a permanently resident **`<= 128×128` mip-tail slab**. Delivers **4× finer spatial granularity** than hardware sparse (`256×256` BC7 64 KiB pages), **zero Windows 11 WDDM `vkQueueBindSparse` stalls**, **O(1) branchless secondary-ray fallback** (no divergent `sparseTexture*ARB` loops), seamless **`16×` anisotropic filtering** on `REPEAT` materials (analytical `vis_barycentrics.glsl` `dUVdx/dUVdy` computed before `fract(uv)`), full Vulkan 1.3 portability, and a zero-shader-change landing pad for Phase 7 RTX NTC-to-BC7 on-load transcoding.
- **Explicitly Excluded / Deferred from Phase 6.2:** Hardware `VK_IMAGE_CREATE_SPARSE_RESIDENCY_BIT` (WDDM stall risk & coarse pages), loose KTX2 runtime tile streaming (KTX2 Zstd compresses whole mips, not tiles), DirectStorage / GPU GDeflate (CPU LZ4/Zstd sustains 4–10+ GB/s without stealing GPU compute from PT), NVIDIA RTX NTC / Cooperative-Vector neural inference-on-sample & Collaborative/Reuse STF (deferred to Phase 7), and wind-animated Jungle Ruins foliage / PTLAS / Ada+ OMM / volumetrics / refractive water (deferred to Phase 7).

### Planned Architecture & Deliverables (Tasks 1–8)
1. **Dedicated Async DMA Transfer Queue, VFS Streaming & Day-0 Jungle Ruins Inspection:**
   - Enable RTX 3090's unused **Queue Family 1 (`VK_QUEUE_TRANSFER_BIT`, 2 dedicated DMA queues)** + unconditional Vulkan 1.2 **Timeline Semaphores** (`device.cpp:517`), rewrite `pak_compiler.cpp` to 2-pass streaming (fixing multi-GB full-RAM OOM & `128 B` path truncation), add `vfs::read_range()` (`FILE_FLAG_OVERLAPPED`), fix `system_telemetry.cpp` to track **Heap 0** (`23.76 GiB` VRAM, excluding `214 MiB` BAR Heap 2), and eliminate per-texture `VkSampler` leaks (`maxSamplerAllocationCount = 4000`).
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

- **NRC (`VK_NV_cooperative_vector`) vs. SHaRC:** Benchmark optional deep-bounce ($k \ge 3$) neural and spatial-hash radiance caches (plus 2026 production baselines such as ORCA and JCGT 2026 BVH-encoded NRC) against `v0.4.0`'s unbiased ReSTIR PT Enhanced baseline and 4096-spp MC reference — including dense rainforest canopy undergrowth in Intel Jungle Ruins.
- **Neural Texture Compression (`RTXNTC` / Cooperative Vectors):** Layer optional **NTC Inference-on-Load (transcode-to-BC7)** directly onto Phase 6.2's SVT BC7 tile cache (zero shader rewrites), plus benchmark Belcour & Benyoub (HPG 2025) and AF-NTC (SIGGRAPH Asia 2026).
- **Floating-Origin Open-World Scale (`10 km`–`100 km+`):** Pair FP64 CPU world transforms with camera-relative FP32 GPU transforms, TLAS matrices, lights, ReSTIR reservoir `rcPos` origin-delta shifts, and multi-kilometer spatial guiding/radiance grids, plus optional **PTLAS** (`VK_NV_partitioned_acceleration_structure`) for `10,000+` dynamic instances.
- **Wind-Animated Jungle Foliage & Ada/Blackwell Hardware RT:** Unlock wind-animated Intel Jungle Ruins via **PTLAS** (`7×` dynamic update speedup) + tetrahedral-cage animated RT (`TetCageAPI`, HPG 2026) and optional hardware-gated **Ada/Blackwell `VK_EXT_opacity_micromap` (OMM)** fast-path (HPG 2026 *Massive Dynamic Foliage*).
- **Advanced Path Transport:** Evaluate **ReSTCV** (*SIGGRAPH 2026*) chromatic control variates, forward & multi-layer reservoir splatting (*SIGGRAPH 2025/2026*, plus telemetry-gated *ReSTIR-LoD* UV shifts if extreme aggressive LODs are ever needed), transmissive/refractive dielectrics (water/glass), participating media (volumetric jungle mist), and bidirectional caustics (*ReSTIR BDPT*, *SIGGRAPH 2026*).

See [Future Work](planning/future-work.md) for full details and open coverage items.
