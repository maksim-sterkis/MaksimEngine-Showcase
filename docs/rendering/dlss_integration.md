# DLAA, DLSS Super Resolution, DLSS 4.5 Ray Reconstruction & Reflex (`v0.4.1`)

MaksimEngine integrates NVIDIA Streamline (`2.14.16` / NGX `310.9.16`) manually on Vulkan 1.3/1.4 for **Model K DLAA / DLSS Super Resolution**, **Preset F DLSS 4.5 Ray Reconstruction**, and **NVIDIA Reflex**, while retaining full Native Vulkan + [NVIDIA NRD](nrd_integration.md) + EASU/RCAS fallback on non-RTX hardware.

- **Related:** [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) · [Ray Reconstruction Performance & Memory](rr_performance.md) · [NVIDIA NRD Integration](nrd_integration.md)

---

## Supported Reconstruction Modes

- **Native (first-launch default):** Unjittered direct rendering with no temporal color accumulation. Pairs optionally with [NVIDIA NRD](nrd_integration.md) (`RELAX` or `REBLUR`) and EASU/RCAS spatial upscaling.
- **DLAA & DLSS Super Resolution (Model K):** Fixed Model K across `DLAA`, `Quality`, `Balanced`, and `Performance`. Auto-exposure is disabled with an explicit `1.0` exposure tag, and texture sampling applies `max(mipBias, 0.0)` attribute hygiene. Pairs optionally with NRD.
- **DLSS 4.5 Ray Reconstruction (`preset F`):** Neural denoising + upscaling across `RR DLAA`, `RR Quality`, `RR Balanced`, `RR Performance`, and `RR Ultra Performance`. Mutually exclusive with NRD (`0 MiB` NRD pools when RR is active).

Settings persist the requested mode separately from the effective mode. Missing/untrusted runtimes, unsupported GPUs, or interactive evaluation failures fall back cleanly to **Native** and report the reason in **Settings** and **F5**.

---

## DLSS 4.5 Ray Reconstruction

### Input Policy, Infinite Reverse-Z & Phase 6.1 Pipeline Integration
- **Temporally Uncorrelated Inputs (`v0.4.0–v0.4.1`):** Because DLSS 4.5 RR (`preset F`) performs deep multi-frame neural temporal accumulation internally, feeding it multi-frame resampled reservoirs creates sticky sample clumps ("boiling"). When RR is active, both [Unified ReSTIR PT Enhanced](restir_pt.md) and [ReSTIR DI](restir_di.md) bypass temporal/spatial reservoir reuse while boosting initial DI RIS to **`32` candidates** and keeping **ReSTIR-PG** 4-lobe vMF guiding and **Bitterli initial visibility reuse** enabled.
- **Infinite Reverse-Z & Camera-Centered Matrix Hygiene (`v0.4.1`):** Rasterization uses **Infinite Reverse-Z** (`near = 0.01 m`, sky clear `0.0`). Streamline receives row-vector matrices (`sl_matrix_rows`), a **camera-centered `clipToPrevClip`** reprojection transform to prevent multi-kilometer floating-point drift, and a **finite `cameraFar >= 100 km` sentinel** (which satisfies Streamline's camera contract without clipping raster geometry). Demand-driven RR guides provide linear diffuse/specular albedo (`+1.0` RR albedo mip-bias offset), world shading normals + roughness, reverse-Z depth, unjittered motion vectors (`32`/`72` jitter phases; specular motion vectors omitted by default), analytic infinite-distance camera-rotation sky motion (`temporalSkyMotion`), and `(0, 0, 0)` sky guides.
- **Post-Reconstruction WBOIT & 4-Stage Split Flame Pipeline (`v0.4.1`):** `AlphaMode::Blend` surfaces are drawn before reconstruction (`blend::record_draw` mesh-shader McGuire–Bavoil WBOIT into `2× R16G16B16A16_SFLOAT` accum/trans) and composited immediately **after** NRD / DLSS / RR via **`blend_composite.comp`** (`blend::record_composite`). Directly after WBOIT composite, the Task 6 **4-stage flame pipeline** (`candle_flame_cull` + `candle_flame_classify` + dual 1D indirect `candle_flame_fg` 64t compacted + `candle_flame_composite` mirror tiles, **`0.63–1.01 ms`**, saving **`2.08–3.57 ms`** vs. `v0.4.0`) renders adaptive `4×→16×` SSAA primary and mirror-reflected candles cleanly across all 30 Sponza windows without sub-pixel flicker. Toroidal `16×16` STBN QMC sampling and ReSTIR-PG multi-LOD hash fallback eliminate shadow-edge crawl and RR wiggle.
- **0-Reset Auto Cluster LOD Continuity:** Continuous emitter motion and **Auto Cluster LOD** transitions retain RR history seamlessly via separate raster/RT cut tracking and zero-copy motion TLAS (`rtTopologyChanged`), while camera cuts, scene switches, and mode changes reset cleanly. Live `RR resets` and `NRD resets` counters are exposed in `F5 → Geometry and culling → Temporal history`.

### Verified Quality & Performance (RTX 3090)

#### Phase 6.1 (`v0.4.1`, Dec 18, 2026) — Auto Cluster LOD & 1.067B Large-World (Driver `621.47`)
- **LOD Stability Audit (`VKE_LOD_STABILITY_AUDIT`):** **`25/25`** Auto Cluster LOD pairs passed with **`0` RR history resets** across continuous camera sweeps. Sponza measured **`0.026%` RR boiling** across 10 DAG levels; 1.067B Large-World (`75,894` instances, `18,100` lights) measured **`42.32 dB` RR PSNR** and **`0.020%` boiling** across 8 DAG levels.
- **`3440×1440` Real-Time 2B PT Throughput (Auto Cluster LOD):**
  - **Sponza Cam 01 (`32.4M` tris + 10k candles + WBOIT):** **`19.78 ms` (`50.54 FPS` CLAS)** / **`18.95 ms` (`52.76 FPS` KHR)** on `RR Balanced` (`-5.63 ms` / `+28.5%` vs. `v0.4.0`), **`14.85 ms` (`67.33 FPS` CLAS)** / **`14.92 ms` (`67.01 FPS` KHR)** on `RR Performance` (`-5.75 ms` / `+38.7%` vs. `v0.4.0`), and **`8.98 ms` (`111.30 FPS` CLAS)** on `RR Ultra Performance`.
  - **1.067B Large-World:** **Plaza** hits **`13.26 ms` (`75.44 FPS` CLAS)** on `RR Balanced`, **`11.65 ms` (`85.83 FPS` CLAS)** on `RR Performance`, and **`7.38 ms` (`135.47 FPS`)** on `RR Ultra Performance`; **Vista** hits **`11.38 ms` (`87.86 FPS` CLAS)** on `RR Performance`.

#### Historical Quality Baseline (`v0.4.0`, Force LOD 0)
- **Static Path-Traced Quality (`1280×720`, `2B` vs. 2048-spp MC-PT):** Two-Room 04 reaches **`44.59 dB`** (`RR DLAA`), **`43.86 dB`** (`RR Balanced`), and **`43.21 dB`** (`RR Performance`); Cornell Box reaches **`39.90–40.12 dB`** across all RR modes.
- **Dynamic Motion & Disocclusion (`Sandbox 64`, `960×540`, `2B`):** `32.02 dB` (`RR DLAA`), `31.90 dB` (`RR Balanced`, `28.15 dB` dynamic disocclusion), `31.63 dB` (`RR Performance`), **`0.000%` fireflies**, and **`0` history resets**.
- **`3440×1440` Sponza Stability:** **`0.01%–0.04%`** frame-to-frame temporal boiling, `0` `ff10x` fireflies, `0` NaN.
- **Full Benchmarks:** See [Ray Reconstruction Performance & Memory](rr_performance.md), [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md), and the historical [Phase 6 Report](../6/task8-optimization-and-verification-report.md).

---

## Vulkan Integration & Runtime Staging

- **Pinned SDK (`cmake/Streamline.cmake`):** Uses official Windows x64 [Streamline 2.14.16](https://github.com/NVIDIA-RTX/Streamline/releases/tag/v2.14.16) (SHA-256 verified at configure time). Building with `VKE_ENABLE_DLSS=OFF` compiles a pure native-Vulkan binary with zero NVIDIA dependencies.
- **Dynamic Loading & Notices** — Current Windows builds place the signed NVIDIA runtime DLLs (`sl.interposer.dll`, `sl.common.dll`, `sl.dlss.dll`, `sl.dlss_d.dll`, `sl.reflex.dll`, `sl.pcl.dll`, `nvngx_dlss.dll`, `nvngx_dlssd.dll`, `NvLowLatencyVk.dll`) and `nvidia-notices/` beside `MaksimEngine.exe`. These files stay outside `engine.pak`. The loader verifies DLL signatures at runtime without linking MSVC import libraries.
- **Resource Lifecycle:** Reconstruction switches retire graphics fences and rebuild only affected scene/temporal/guide targets without recreating the swapchain. Switching from RR back to Native frees all engine RR guides (`282.2 MiB` at `3440×1440`) and releases Streamline workspace resources.
- **Known Upstream Notice:** Under forced Vulkan validation layers, `sl.dlss_d` logs pre-existing first-frame internal image layout/sync messages tracked in [Streamline issue #126](https://github.com/NVIDIA-RTX/Streamline/issues/126); all engine-owned passes report `0` validation hazards.

---

## Presentation, Reflex & Live Settings Advisor

- **Presentation Modes (`Settings → Display`):** Supports live switching without restart between **Mailbox** (default, tear-free), **Immediate** (explicit tearing allowed), and **VSync (FIFO)**.
- **Win32 NVIDIA Mailbox Pacing:** Unconditionally applies `VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` (preventing mid-refresh tearing) and waits on the current frame's fence before `vkQueuePresentKHR` (`syncBeforeMailboxPresent`), eliminating DXGI Flip-Model VBlank stalls (`0` stalls in `VK_EXT_present_timing` audits). A separate ~200 FPS ceiling observed in some configurations remains tracked in [Future Work](../planning/future-work.md#win32-mailbox-200-fps-cap).
- **NVIDIA Reflex (`Off`, `On`, `On + Boost`):** Works independently across Native, DLAA, DLSS SR, and DLSS RR using `VK_NV_low_latency2` / `VK_KHR_present_id`, frame-slot scheduling sleep, simulation/submit/present markers, and input-thread PCL pings. `F5` reports effective Reflex status, sleep time, and driver-reported simulation-to-GPU latency (which dropped from `25.48 ms` to `19.24 ms`, `-24.5%`, on `Sandbox64` `RR Balanced`).
- **Independent Reconstruction Scale & Non-RTX Live Advisor (`v0.4.1`):** Supports decoupling reconstruction resolution (`Off (100%)`..`50%`) from display resolution with optional EASU/RCAS spatial upscaling (`0` bytes / `0` passes when `Off`). In `v0.4.1`, the live **Recommend... Settings Advisor** is unlocked for **non-RTX GPUs** (`Native 100%` + `EASU+RCAS 85–50%` × `NRD`) in addition to RTX DLSS/RR calibration for both DI and PT. See [Spatial Upscaling](../5.1/spatial-upscaling.md).
