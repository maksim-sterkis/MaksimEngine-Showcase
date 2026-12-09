# Temporal Rendering Foundation

MaksimEngine's temporal foundation manages dual-slot linear HDR targets, camera/object/sky motion vectors, reverse-Z depth (`0.01–1000 m`), surface identity validation, and demand-driven guide images shared across **ReSTIR DI**, **Unified ReSTIR PT Enhanced**, **NVIDIA NRD**, **Model K DLAA/DLSS**, and **DLSS 4.5 Ray Reconstruction**. Ordinary Native rendering presents current HDR directly with no temporal color blending.

---

## Frame Order & Resource Ownership

1. **Visibility & Depth:** Rasterizes jittered geometry into the 64-bit `R32G32_UINT` visibility buffer and reverse-Z depth attachment (using two-pass conservative Hi-Z culling when enabled).
2. **Lighting & Demand-Driven Guides:** Evaluates ReSTIR PT, ReSTIR DI, or the 4096-spp MC-PT reference into linear HDR (`R16G16B16A16_SFLOAT`), writing only the guides required by the active denoiser, reconstruction mode, or diagnostic view. When `pt_wf_gbuffer` overwrites every pixel, `temporal::begin_frame` skips redundant guide clears and coalesces initial layout transitions into a single `COMPUTE | TRANSFER` barrier.
3. **Denoising, Reconstruction & Post-Composite:** Runs optional [NVIDIA NRD](nrd_integration.md) (`RELAX`/`REBLUR`) or [DLSS / Ray Reconstruction](dlss_integration.md), followed by Sponza's output-resolution `candle_flame_composite.comp`, optional EASU/RCAS spatial scaling, ACES tone mapping, pre-ImGui Hi-Z finalization, and output-resolution ImGui.
4. **History Commitment:** Two independent frame slots rotate on a monotonic submission counter decoupled from acquired swapchain indices. Only successful graphics submissions advance camera/object snapshots, jitter phases, and temporal history.

---

## Target & Input Contracts

| Resource | Format | Contract |
| :--- | :--- | :--- |
| **HDR Lighting / Resolved HDR** | `R16G16B16A16_SFLOAT` | Linear scene HDR before tone mapping (alpha encodes background, lit surface, candle-composite preserve, or diagnostic color) |
| **Motion Vectors** | `R16G16_SFLOAT` | Previous minus current unjittered surface position in internal pixels (+X right, +Y down), including rigid-object transforms and analytic infinite-distance sky rotation (`temporalSkyMotion`) |
| **Hardware Depth** | `D32_SFLOAT` | Reverse-Z (`near = 0.01 m` → `1`, `far = 1000 m` / sky → `0`) |
| **Linear Depth (`viewZ`)** | `R32_SFLOAT` | Positive eye-space distance (`0` / sky sentinel for background) |
| **Surface Normals** | `R16G16_SFLOAT` | Octahedral world-space smooth normal (`R10G10B10A2_UNORM` normal + linear roughness for NRD/RR guides) |
| **Surface Identity** | `R32G32B32A32_UINT` | Exact `(entity, model surface, raster LOD, global material)` tuple (allocated on demand for diagnostics) |
| **Validity** | `R8_UINT` | `1` when reprojected history surface matches within depth (`max(0.01 m, 1% expected depth)`) and normal (`dot >= 0.9`) gates; `0` otherwise |
| **Reference Accumulator** | `R32G32B32A32_SFLOAT` | Progressive unjittered RGBA32f sums for the independent 4096-spp direct and N-bounce MC-PT references |

Camera and object matrices are uploaded once per frame in descriptor-backed `FrameGpu` (`704 B`), keeping draw push constants within `256 B`. Active DLAA/DLSS/RR automatically manages Halton jitter phases (`8`/`18`/`24`/`32`/`72` depending on scale and mode).

---

## Synchronization & `v0.4.0` Upgrades

- **Independent Reset Contracts:** Physical pose snapshots, ReSTIR DI/PT reservoirs, ReSTIR-PG guiding grid, NRD/RR history, and Hi-Z depth metadata maintain separate invalidation rules. Switching between `Direct Only` and `ReSTIR PT Enhanced` retires in-flight work cleanly and releases inactive pools with `0 MiB` overlap (`0.00 MiB` drift across a 3-cycle VRAM soak).
- **Zero-WFI Timestamp Aliasing:** Adjacent GPU timing scopes share boundary timestamps (`gpu_timing::alias()`), cutting pipeline flushes from `37 → 0` `BOTTOM_OF_PIPE` WFIs across path-traced frames.
- **Analytic Sky Motion & Guide Hygiene:** Sky pixels emit exact camera-rotation motion vectors (bit-exact `0` when stationary) and `(0, 0, 0)` albedo/normal guides so DLSS RR and NRD never smear sky edges.
- **Validation:** All temporal math unit tests (`ctest`) and forced Vulkan Synchronization Validation suites across Native, DLAA, DLSS SR, DLSS 4.5 RR, NRD, ReSTIR DI, and ReSTIR PT pass with `0` engine hazards.
