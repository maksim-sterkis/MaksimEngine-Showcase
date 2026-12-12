# DLAA, DLSS Super Resolution, DLSS 4.5 Ray Reconstruction & Reflex

MaksimEngine integrates NVIDIA Streamline (`2.14.16` / NGX `310.9.16`) manually on Vulkan 1.3 for **Model K DLAA / DLSS Super Resolution**, **Preset F DLSS 4.5 Ray Reconstruction**, and **NVIDIA Reflex**, while retaining full Native Vulkan + [NVIDIA NRD](nrd_integration.md) fallback on non-RTX hardware.

---

## Supported Reconstruction Modes

- **Native (first-launch default):** Unjittered direct rendering with no temporal color accumulation. Pairs optionally with [NVIDIA NRD](nrd_integration.md) (`RELAX` or `REBLUR`).
- **DLAA & DLSS Super Resolution (Model K):** Fixed Model K across `DLAA`, `Quality`, `Balanced`, and `Performance`. Auto-exposure is disabled with an explicit `1.0` exposure tag, and texture sampling applies `max(mipBias, 0.0)` attribute hygiene. Pairs optionally with NRD.
- **DLSS 4.5 Ray Reconstruction (`preset F`):** Neural denoising + upscaling across `RR DLAA`, `RR Quality`, `RR Balanced`, `RR Performance`, and `RR Ultra Performance`. Mutually exclusive with NRD (`0 MiB` NRD pools when RR is active).

Settings persist the requested mode separately from the effective mode. Missing/untrusted runtimes, unsupported GPUs, or interactive evaluation failures fall back cleanly to **Native** and report the reason in **Settings** and **F5**.

---

## DLSS 4.5 Ray Reconstruction

### Input Policy & Phase 6 Path Tracing Integration
- **Temporally Uncorrelated Inputs (`v0.4.0`):** Because DLSS 4.5 RR (`preset F`) performs deep multi-frame neural temporal accumulation internally, feeding it multi-frame resampled reservoirs creates sticky sample clumps ("boiling"). When RR is active, both [Unified ReSTIR PT Enhanced](restir_pt.md) and [ReSTIR DI](restir_di.md) bypass temporal/spatial reservoir reuse while boosting initial DI RIS to **`32` candidates** and keeping **ReSTIR-PG** 4-lobe vMF guiding and **Bitterli initial visibility reuse** enabled.
- **Guides & Matrix Hygiene:** Uses Streamline's row-vector matrix convention (`sl_matrix_rows`), demand-driven RR guides (linear diffuse/specular albedo, world shading normals + roughness, reverse-Z depth, unjittered motion vectors; `32`/`72` jitter phases; specular motion vectors omitted by default), `+1.0` RR albedo mip-bias offset, analytic infinite-distance camera-rotation sky motion (`temporalSkyMotion`), and `(0, 0, 0)` sky guides.
- **Sponza Candle Stability & Shadow-Edge Polish:** Toroidal `16×16` STBN QMC sampling and ReSTIR-PG multi-LOD hash fallback eliminate shadow-edge crawl and RR wiggle, while `candle_flame_composite.comp` composites adaptive `4×→16×` SSAA primary and mirror-reflected flames after RR so all 30 Sponza windows reflect candles cleanly without sub-pixel flicker.
- **History Continuity:** Continuous emitter motion retains RR history (`0` resets in dynamic audits), while camera cuts, scene switches, and mode changes reset cleanly.

### Verified Quality & Performance (RTX 3090, `v0.4.0`)
- **Static Path-Traced Quality (`1280×720`, `2B` vs. 2048-spp MC-PT):** Two-Room 04 reaches **`44.59 dB`** (`RR DLAA`), **`43.86 dB`** (`RR Balanced`), and **`43.21 dB`** (`RR Performance`); Cornell Box reaches **`39.90–40.12 dB`** across all RR modes.
- **Dynamic Motion & Disocclusion (`Sandbox 64`, `960×540`, `2B`):** `32.02 dB` (`RR DLAA`), `31.90 dB` (`RR Balanced`, `28.15 dB` dynamic disocclusion), `31.63 dB` (`RR Performance`), **`0.000%` fireflies**, and **`0` history resets**.
- **`3440×1440` Sponza Stability:** **`0.01%–0.04%`** frame-to-frame temporal boiling, `0` `ff10x` fireflies, `0` NaN.
- **Real-Time Throughput:** See [Ray Reconstruction Performance & Memory](rr_performance.md) and the [Phase 6 Benchmarks & Verification Report](../6/task8-optimization-and-verification-report.md).

---

## Vulkan Integration & Runtime Staging

- **Pinned SDK (`cmake/Streamline.cmake`):** Uses official Windows x64 [Streamline 2.14.16](https://github.com/NVIDIA-RTX/Streamline/releases/tag/v2.14.16) (SHA-256 verified at configure time). Building with `VKE_ENABLE_DLSS=OFF` compiles a pure native-Vulkan binary with zero NVIDIA dependencies.
- **Dynamic Loading & Notices** — Current Windows builds place the signed NVIDIA runtime DLLs (`sl.interposer.dll`, `sl.common.dll`, `sl.dlss.dll`, `sl.dlss_d.dll`, `sl.reflex.dll`, `sl.pcl.dll`, `nvngx_dlss.dll`, `nvngx_dlssd.dll`, `NvLowLatencyVk.dll`) and `nvidia-notices/` beside `MaksimEngine.exe`. These files stay outside `engine.pak`. The loader verifies DLL signatures at runtime without linking MSVC import libraries.
- **Resource Lifecycle:** Reconstruction switches retire graphics fences and rebuild only affected scene/temporal/guide targets without recreating the swapchain. Switching from RR back to Native frees all engine RR guides (`282.2 MiB` at `3440×1440`) and releases Streamline workspace resources.
- **Known Upstream Notice:** Under forced Vulkan validation layers, `sl.dlss_d` logs pre-existing first-frame internal image layout/sync messages tracked in [Streamline issue #126](https://github.com/NVIDIA-RTX/Streamline/issues/126); all engine-owned passes report `0` validation hazards.

---

## Presentation and Reflex

- **Presentation Modes (`Settings → Display`):** Supports live switching without restart between **Mailbox** (default, tear-free), **Immediate** (explicit tearing allowed), and **VSync (FIFO)**.
- **Win32 NVIDIA Mailbox Pacing:** Unconditionally applies `VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` (preventing mid-refresh tearing) and waits on the current frame's fence before `vkQueuePresentKHR` (`syncBeforeMailboxPresent`), eliminating DXGI Flip-Model VBlank stalls (`0` stalls in `VK_EXT_present_timing` audits). A separate ~200 FPS ceiling observed in some configurations remains tracked in [Future Work](../planning/future-work.md#win32-mailbox-200-fps-cap).
- **NVIDIA Reflex (`Off`, `On`, `On + Boost`):** Works independently across Native, DLAA, DLSS SR, and DLSS RR using `VK_NV_low_latency2` / `VK_KHR_present_id`, frame-slot scheduling sleep, simulation/submit/present markers, and input-thread PCL pings. `F5` reports effective Reflex status, sleep time, and driver-reported simulation-to-GPU latency (which dropped from `25.48 ms` to `19.24 ms`, `-24.5%`, on `Sandbox64` `RR Balanced`).
- **Independent Reconstruction Scale & Live Advisor:** Supports decoupling DLSS reconstruction resolution (`Off (100%)`..`50%`) from display resolution with optional EASU/RCAS spatial upscaling (`0` bytes / `0` passes when `Off`), plus a live **Recommend... Settings Advisor** calibrated for both DI and PT. See [Spatial Upscaling](../5.1/spatial-upscaling.md).
