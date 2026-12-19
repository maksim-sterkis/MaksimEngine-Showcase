# Temporal Rendering Foundation (`v0.4.1`)

MaksimEngine's temporal foundation manages dual-slot linear HDR targets, camera/object/sky motion vectors, infinite Reverse-Z depth (`0.01 m` near plane), surface identity validation, and demand-driven guide images shared across **ReSTIR DI**, **Unified ReSTIR PT Enhanced**, **NVIDIA NRD**, **Model K DLAA/DLSS**, **DLSS 4.5 Ray Reconstruction**, and Phase 6.1 **Auto Cluster LOD** (`v0.4.1`, December 18, 2026). Ordinary Native rendering presents current HDR directly with no temporal color blending.

- **Related:** [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) · [Phase 6.1 Temporal Stability & ReSTIR](../phase-6.1/temporal-stability-and-restir.md) · [Infinite Reverse-Z & Precision](../phase-6.1/infinite-reverse-z-and-precision.md)

---

## Frame Order & Resource Ownership (`v0.4.1`)

1. **GPU Cluster LOD, Visibility & Ray-Tracing AS Update:** Runs GPU instance pre-culling + balanced 2D tile grids (`> 65,535` tiles), `clod_traverse.comp` MLOD v3 selection, two-pass conservative Hi-Z culling (`clod_cull_predict.comp` / `clod_cull_recover.comp`) + 3-stage deterministic `clod_compact.comp`, and **3-`RasterClass` indirect mesh-shader draws** (Opaque, Two-Sided, AlphaMask/Mixed) into the 64-bit `R32G32_UINT` visibility buffer and Infinite Reverse-Z depth attachment. In parallel with the geometry cut, updates LOD-bucketed shared CBLASes + zero-copy motion TLAS (NVIDIA CLAS `-DVKE_RT_CLAS=1`) or binds the static finest-cut BLASes (Portable `VK_KHR` fallback `-DVKE_RT_CLAS=0`).
2. **Lighting, Demand-Driven Guides & WBOIT Draw:** Evaluates ReSTIR PT, ReSTIR DI, or the 4096-spp MC-PT reference into linear HDR (`R16G16B16A16_SFLOAT`), writing only the guides required by the active denoiser, reconstruction mode, or diagnostic view. When `pt_wf_gbuffer` overwrites every pixel, `temporal::begin_frame` skips redundant guide clears and coalesces initial layout transitions into a single `COMPUTE | TRANSFER` barrier. Directly after lighting, **`blend::record_draw`** renders `AlphaMode::Blend` surfaces via mesh-shader McGuire–Bavoil WBOIT into `2× R16G16B16A16_SFLOAT` accumulation/transmittance targets.
3. **Denoising, Reconstruction, WBOIT Composite & 4-Stage Flame Pipeline:** Runs optional [NVIDIA NRD](nrd_integration.md) (`RELAX`/`REBLUR`) or [DLSS / Ray Reconstruction](dlss_integration.md), followed by **`blend::record_composite`** (`blend_composite.comp`), the Task 6 **4-stage flame pipeline** (`candle_flame_cull` + `candle_flame_classify` + dual 1D indirect `candle_flame_fg` 64t compacted + `candle_flame_composite` mirror tiles, `0.63–1.01 ms`), optional EASU+RCAS spatial scaling, ACES tone mapping / emitters, pre-ImGui Hi-Z finalization (`hiz_fast.comp` / `hiz.comp`), and output-resolution ImGui.
4. **History Commitment:** Two independent frame slots rotate on a monotonic submission counter decoupled from acquired swapchain indices. Only successful graphics submissions advance camera/object snapshots, jitter phases, and temporal history.

---

## Projection and Reprojection

The camera builds its rotation at the origin. Primary rays start in view space and rotate into world space. Sky motion uses only the change in orientation and projection. Streamline receives a **camera-centered `clipToPrevClip`** transform and a finite `cameraFar >= 100 km` sentinel. That SDK value does not clip raster geometry.

The renderer caches transformed scene bounds and derives a dynamic `rayTMax` limit each frame. NRD keeps its sky depth above the denoising range, while its 5 `100.0 m` sun-miss sentinels remain decoupled from ray length. See [Infinite Reverse-Z & Precision](../phase-6.1/infinite-reverse-z-and-precision.md) for the equations and precision analysis.

## Target & Input Contracts

| Resource | Format | Contract |
| :--- | :--- | :--- |
| **HDR Lighting / Resolved HDR** | `R16G16B16A16_SFLOAT` | Linear scene HDR before tone mapping (alpha encodes background, lit surface, candle-composite preserve, or diagnostic color) |
| **WBOIT Accum / Transmittance** | `2× R16G16B16A16_SFLOAT` | `AlphaMode::Blend` weighted accumulation and transmittance buffers written in `blend::record_draw`, composited post-NRD/DLSS/RR by `blend_composite.comp`, and cleanly resized/released with the swapchain/scene |
| **Motion Vectors** | `R16G16_SFLOAT` | Previous minus current unjittered surface position in internal pixels (+X right, +Y down), including rigid-object transforms and analytic infinite-distance sky rotation (`temporalSkyMotion`) |
| **Hardware Depth** | `D32_SFLOAT` | Infinite Reverse-Z with `depth = 0.01 / -viewZ`. Near maps to `1` and the sky clears to `0` |
| **Linear Depth (`viewZ`)** | `R32_SFLOAT` | Positive eye-space distance (`0` / sky sentinel for background) |
| **Surface Normals** | `R16G16_SFLOAT` | Octahedral world-space smooth normal (`R10G10B10A2_UNORM` normal + linear roughness for NRD/RR guides) |
| **Surface Identity** | `R32G32B32A32_UINT` | Exact `(entity, model surface, raster LOD, global material)` tuple (allocated on demand for diagnostics) |
| **Validity** | `R8_UINT` | `1` when reprojected history surface matches within depth (`max(0.01 m, 1% expected depth)`) and normal (`dot >= 0.9`) gates; `0` otherwise |
| **Reference Accumulator** | `R32G32B32A32_SFLOAT` | Progressive unjittered RGBA32f sums for the independent 4096-spp direct and N-bounce MC-PT references |

Camera and object matrices are uploaded once per frame in descriptor-backed `FrameGpu` (`832 B`), keeping draw push constants within `256 B`. Active DLAA/DLSS/RR automatically manages Halton jitter phases (`8`/`18`/`24`/`32`/`72` depending on scale and mode).

---

## Cluster LOD Transitions

**Auto Cluster LOD** (`manual_lod_override = -1`, `geometryQuality = 8` = `1.00 px`) is the shipping default in `v0.4.1`. A change in cluster tessellation preserves entity and model identity:

- **Decoupled Raster & RT Cut Tracking:** The renderer tracks raster and ray-tracing cuts (`rtCutKey` / `rtTopologyChanged`) separately. Motion vectors use the last submitted transform even when an instance transitions across DAG levels. The validity diagnostic compares entity and global material at the reprojected pixel, then tests depth and normal agreement, while keeping surface and raster LOD fields inspectable.
- **Zero-Copy Motion TLAS & `PT_NO_PREV_TLAS` Control:** Whenever the RT topology changes across frames (`rtTopologyChanged`), the path tracer automatically disables `PT_NO_PREV_TLAS=1` and binds the preceding submission's zero-copy motion TLAS for inverse temporal visibility queries, preserving temporal reservoirs and denoiser history without a reset. Progressive 4096-spp reference accumulation restarts cleanly when either cut changes.
- **Hi-Z Cross-Cut Prediction:** Two-pass Hi-Z predicts visibility across raster cuts because the recovery pass retests rejected meshlets; frozen (`F2`) and single-pass depth tests require a matching cut.
- **Verified Stability (`VKE_LOD_STABILITY_AUDIT`):** **`25/25`** Auto Cluster LOD pairs passed with **`0` resets** across DLSS RR, NRD REBLUR, NRD RELAX, Raw PT, and ReSTIR DI — measuring **`0.026%` RR / `0.002%` REBLUR / `0.011%` RELAX** boiling across 10 DAG levels on Sponza and **`42.32 dB` RR / `0.020%` boil** across 8 DAG levels on the 1.067B Large-World scene. Live `RR resets` and `NRD resets` counters are shown in `F5 → Geometry and culling → Temporal history`.

---

## Synchronization & `v0.4.0–v0.4.1` Upgrades

- **Independent Reset Contracts & Clean Pool Lifecycle:** Physical pose snapshots, ReSTIR DI/PT reservoirs, ReSTIR-PG guiding grid, NRD/RR history, WBOIT targets, and Hi-Z depth metadata maintain separate invalidation rules. Switching between `Direct Only` and `ReSTIR PT Enhanced` retires in-flight work cleanly and releases inactive pools with `0 MiB` overlap; WBOIT `2× R16G16B16A16_SFLOAT` targets resize and release cleanly alongside temporal targets (`0.00 MiB` drift across a 3-cycle VRAM soak).
- **Zero-WFI Timestamp Aliasing:** Adjacent GPU timing scopes share boundary timestamps (`gpu_timing::alias()`), cutting pipeline flushes from `37 → 0` `BOTTOM_OF_PIPE` WFIs across path-traced frames.
- **Analytic Sky Motion & Guide Hygiene:** Sky pixels emit exact camera-rotation motion vectors (bit-exact `0` when stationary) and `(0, 0, 0)` albedo/normal guides so DLSS RR and NRD never smear sky edges.
- **Validation:** **`23/23`** `ctest` unit suites, **`143/143`** `spirv-val` shader checks, **`25/25`** `VKE_LOD_STABILITY_AUDIT` pairs, and forced Vulkan Synchronization Validation suites across Native, EASU+RCAS, DLAA, DLSS SR, DLSS 4.5 RR, NRD, ReSTIR DI, and ReSTIR PT pass with `0` engine hazards. See [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md).
