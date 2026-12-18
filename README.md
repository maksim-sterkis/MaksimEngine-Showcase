# MaksimEngine

<p align="center">
  <img src="docs/6/images/gallery/sponza-01-main-atrium-pt-rrq.jpg" alt="Intel New Sponza Main Atrium — 2-Bounce ReSTIR PT Enhanced + DLSS 4.5 RR Quality (3440x1440)" width="48.5%" />
  <img src="docs/6/images/gallery/sponza-03-lion-archway-pt-rrq.jpg" alt="Intel New Sponza Lion Archway — 2-Bounce ReSTIR PT Enhanced + DLSS 4.5 RR Quality (3440x1440)" width="48.5%" />
  <br/>
  <img src="docs/6/images/gallery/sponza-04-upper-colonnade-pt-rrq.jpg" alt="Intel New Sponza Upper Colonnade — 2-Bounce ReSTIR PT Enhanced + DLSS 4.5 RR Quality (3440x1440)" width="48.5%" />
  <img src="docs/6/images/gallery/two-room-04-pt-2b-rrq.jpg" alt="Two-Room Sandbox Doorway Sun Bounce — 2-Bounce ReSTIR PT Enhanced + DLSS 4.5 RR Quality (3440x1440)" width="48.5%" />
</p>
<p align="center">
  <sub><b>v0.4.0</b> — Full-Resolution 2-Bounce Unified ReSTIR PT Enhanced + ReSTIR-PG + DLSS 4.5 Ray Reconstruction (3440×1440, Intel New Sponza 32.4M tris + 10k candles &amp; Two-Room Sandbox) · <a href="docs/6/6-images.md">Phase 6 Path Tracing Gallery (95 captures) →</a> · <a href="docs/5.1/5.1-images.md">Phase 5.1 Gallery →</a></sub>
  <br/>
  <sub>Uncompressed PNGs: <a href="docs/6/images/gallery/sponza-01-main-atrium-pt-rrq.png">Main Atrium</a> · <a href="docs/6/images/gallery/sponza-03-lion-archway-pt-rrq.png">Lion Archway</a> · <a href="docs/6/images/gallery/sponza-04-upper-colonnade-pt-rrq.png">Upper Colonnade</a> · <a href="docs/6/images/gallery/two-room-04-pt-2b-rrq.png">Two-Room 04</a></sub>
</p>

[![Vulkan](https://img.shields.io/badge/Vulkan-1.3-ED1B24?style=for-the-badge&logo=vulkan&logoColor=white)](https://www.vulkan.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases)
[![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://en.cppreference.com/w/cpp/20)
[![Pipeline](https://img.shields.io/badge/Pipeline-Mesh%20Shaders%20%2B%20VisBuffer%20%2B%20ReSTIR%20PT-orange?style=for-the-badge)](docs/rendering/restir_pt.md)
[![Release](https://img.shields.io/badge/Release-v0.4.0-8A2BE2?style=for-the-badge&logo=github)](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases/tag/v0.4.0)

MaksimEngine is an experimental Vulkan 1.3 rendering engine written in C++20. It implements a GPU-driven mesh-shader and visibility-buffer pipeline with conservative Hi-Z culling, hardware ray queries, **full-resolution Unified ReSTIR PT Enhanced** real-time path tracing, an independent **4096-spp N-bounce Monte Carlo ground-truth path tracer**, native Vulkan **NVIDIA NRD**, and **DLSS 4.5 Ray Reconstruction**.

---

## Key Features

- **GPU-Driven Meshlet & Visibility Buffer Pipeline**: Task and Mesh shaders (`VK_EXT_mesh_shader`) render `meshoptimizer` clusters (up to 64 vertices / 124 triangles) across six discrete LOD levels into a 64-bit `R32G32_UINT` visibility buffer. Compute shading reconstructs perspective-correct barycentrics and analytical UV derivatives (`textureGrad` with 16× anisotropy).
- **Two-Pass Conservative Hi-Z Occlusion Culling**: GPU object pre-culling and meshlet frustum/cone/reverse-Z Hi-Z tests predict visibility from prior depth and recover newly exposed meshlets in the same frame, with paired `F2` culling-camera freeze for inspection.
- **Full-Resolution Unified ReSTIR PT Enhanced**: Runs strictly at 100% internal resolution (no half-res GI/PT, no radiance-cache shortcuts) using a 7-stage wavefront pipeline, 64-byte unified DI+GI reservoirs, Smith GGX + Bounded VNDF sampling, Ray-Cone texture LOD, Footprint-Based Hybrid Shift Mapping, Reciprocal CGNS + Disocclusion Stochastic Pairwise MIS spatial reuse, Duplication Maps + Stagnancy Decorrelation, and non-neural 4-lobe vMF **ReSTIR-PG** path guiding. Clean installs default to `Direct Only (ReSTIR DI)` at 1080p Native, with `1B` (RT GI), `2B` (RT PT), and `4B` (Accuracy) path-tracing presets selectable in Settings (`0 MiB` pool overlap).
- **Independent 4096-spp N-Bounce Path-Traced Reference**: Built-in progressive RGBA32f Monte Carlo path tracer (`1..16` bounces, Global + Local Alias Table NEE, `0.53°` solar disk, Power-Heuristic MIS, Russian Roulette) accessible directly in `F5` for ground-truth comparisons.
- **DLSS 4.5 Ray Reconstruction, DLSS Super Resolution & NVIDIA NRD**: Supports model K DLAA / DLSS Super Resolution, **DLSS 4.5 Ray Reconstruction (`preset F`)** via Streamline `2.14.16` with temporally uncorrelated 32-candidate inputs, statically linked native Vulkan **NVIDIA NRD (`v4.18.0`: `RELAX`, `REBLUR`)**, optional EASU/RCAS spatial reconstruction scaling, NVIDIA Reflex, and a live **Recommend... Settings Advisor**.
- **Rich Benchmark Scenes**: Includes **Lighting Sandbox (two rooms)** (startup default, `0.53°` directional sun), **Boulder**, **Lighting Sandbox** (3 / 64 emitters), **Cornell Box**, and **Intel New Sponza (2022)** (32.4M triangles, toggleable Curtains / Ivy / Trees / Emissive Candles + 10,000 candle point lights, and output-resolution adaptive 4×→16× SSAA primary and mirror-reflected candle flame compositing).
- **Offline Asset Pipeline & Memory-Mapped VFS**: Compiles `.gltf`/`.obj` models into self-contained `.glb` files with embedded meshlet LODs and KTX2 BC7/BC5 textures, packed alongside compiled SPIR-V shaders into a single memory-mapped `engine.pak` archive.
- **Telemetry & Diagnostics**: Passive `F3` HUD (FPS, 1% lows, VRAM vs. OS budget), compact `F4` performance overlay (per-pass PT breakdown, frame-time graph, NVML/NVAPI hardware sensors), and a collapsible `F5` research inspector with 11 path-tracing debug views and Direct/Indirect isolation.

---

## Performance Snapshot (`3440×1440`, RTX 3090)

Measured in Release (`-O3 -DNDEBUG`, Mailbox, Force LOD 0, full internal PT resolution, spatial upscaling off) with **2-Bounce Unified ReSTIR PT Enhanced + ReSTIR-PG**:

| Scene | Mode (Render → Output) | App / GPU FPS | PT Time | Notes |
| :--- | :--- | ---: | ---: | :--- |
| **Cornell Box** | DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`) | `90.6 / 102.9` | `1.82 ms` | `111.9 / 129.0` on RR Perf |
| **Lighting Sandbox (64 lights)** | DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`) | `76.4 / 84.0` | `3.82 ms` | `99.9 / 114.8` on RR Perf |
| **Two-Room Sandbox (01–04)** | DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`) | `74.6–87.7 / 82.7–97.2` | `2.10–3.90 ms` | `94.5–98.0 / 109.3–113.9` on RR Perf |
| **Intel New Sponza** *(32.4M tris + 10k candles)* | DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`) | `37.6–41.9 / 39.4–44.5` | `8.61–12.24 ms` | Includes `~4–5 ms` `3440×1440` SSAA candle composite |
| **Intel New Sponza** *(32.4M tris + 10k candles)* | DLSS 4.5 RR Performance (`1720×720 → 3440×1440`) | `45.1–50.8 / 48.6–53.9` | `6.66–9.26 ms` | `55.4–67.0` App / `60.0–73.9` GPU without candle composite |
| **Intel New Sponza (`1B` GI)** | DLSS 4.5 RR Performance (`1720×720 → 3440×1440`) | `48.5–52.1 / 52.1–55.8` | `5.40–8.02 ms` | 1-bounce real-time GI preset |

Controlled unbiasedness audits match the independent 4096-spp MC-PT reference within **`0.044%–0.134%`** mean luminance error across 1, 2, and 4 bounces, achieving **`+7.88` to `+20.54 dB` PSNR** (**`6.1×`–`113.3×` lower MSE**) over equal-GPU-cost Monte Carlo path tracing, **`0.000%`** denoised fireflies, and **`0.01%–0.04%`** frame-to-frame temporal boiling on `3440×1440` Sponza. See the [Phase 6 Benchmarks & Verification Report](docs/6/task8-optimization-and-verification-report.md).

---

## Release Downloads (`v0.4.0`)

**December 9 refresh:** Clean installs now launch in **Direct Only (`ReSTIR DI`)** at 1920×1080 Native (with `1B`/`2B`/`4B` ReSTIR PT Enhanced selectable in **Settings → Lighting & Upscaling**). Both archives also fix a non-uniform `EmitMeshTasksEXT` control-flow spec violation in `shader.task`, add acceleration structure scratch offset alignment, guard degenerate visibility rays, zero-initialize newly allocated GPU buffers at creation time, expand `crash.log` with per-dispatch `VK_NV_device_diagnostic_checkpoints` and `VK_EXT_device_fault` buffer-range matching, and prompt to update GPU drivers on `VK_ERROR_DEVICE_LOST` (`VkResult -4`). Verified on the RTX 3090 across 120-frame clean startups (`Direct Only`, 1920×1080 Native) under Core + Synchronization Validation, 3-scene ReSTIR PT smoke suites, 72/72 bit-exact Hi-Z verification, 81/81 Release SPIR-V validations, and 15/15 CPU tests. Download the refreshed archive if you already have an earlier v0.4.0 build.

The latest release is [**MaksimEngine v0.4.0**](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases/tag/v0.4.0) (December 8, 2026; refreshed December 9, 2026) for 64-bit Windows 10 and 11, packaged as two self-contained portable ZIPs:

| Archive | Size | Included Scenes | SHA-256 |
| :--- | ---: | :--- | :--- |
| [**MaksimEngine-v0.4.0-Portable.zip**](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases/download/v0.4.0/MaksimEngine-v0.4.0-Portable.zip) | `79.51 MiB` | Boulder, Lighting Sandbox (3 & 64 emitters), Two-Room Sandbox, Cornell Box | `5B2F840936BF3A09A7B6F8EFE25B0493164FB56727BED4BD14B3E8B49B6E6EFB` |
| [**MaksimEngine-v0.4.0-Portable-Sponza.zip**](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases/download/v0.4.0/MaksimEngine-v0.4.0-Portable-Sponza.zip) | `835.07 MiB` | Everything above + **Intel New Sponza (2022)** (base, Curtains, Ivy, Trees, Emissive Candles + 10k candle lights, 2K capped textures, CC BY 4.0 credits) | `FF9740E546100F38E1AD3719D081AEC2120F6D2B3B1A322170AF93F1CD5D45EF` |

**Quick start** — Extract the entire ZIP into a writable folder. Double-click the only `.exe` file beside `engine.pak`. Both v0.4.0 downloads predate the rename to `MaksimEngine.exe`. Keep the DLLs, `nvidia-notices/`, and any `assets/` folder in place. Press **Esc** to switch scenes or open **Settings → Lighting & Upscaling**.

**Requirements:** A Vulkan 1.3 GPU with mesh shaders, acceleration structures, and ray queries (8 GB+ VRAM recommended for full Sponza with all add-ons). Direct Only (`ReSTIR DI`) at 1080p Native is selected on first launch; switch to ReSTIR PT Enhanced in Settings, and keep your GPU driver up to date (DLAA, DLSS, Ray Reconstruction, and Reflex require a supported NVIDIA RTX GPU and driver). Both archives ship a stripped `17.97 MiB` Release binary (zero external MinGW dependencies), a `40.24 MiB` `engine.pak` (`92` files: `81` SPIR-V shaders, `10` GLBs, `1` KTX2), NVIDIA Streamline/DLSS/RR/Reflex DLLs, notices, and Microsoft VC++ runtimes.

**Controls:** `WASD` + `Space`/`Left Shift` to move · Mouse wheel for speed · `P` mouse capture · `Esc` Pause/Scenes/Settings · `T` RT shadows · `Y` RT LOD mode · `0` Auto Cluster LOD (default) / `1`–`6` Force LOD 0–5 · `7`/`8`/`9` Frustum/Cone/Hi-Z culling · `F1`/`M` meshlet colors · `F2` freeze culling camera · `F3` HUD · `F4` performance · `F5` diagnostics.

---

## Documentation

| Document | Summary |
| :--- | :--- |
| [File Architecture](docs/file.md) | Module layout across `demo/`, `src/`, `shaders/`, offline tools, and verification limits |
| [Pipeline Flowchart](docs/flow.md) | Interactive Mermaid diagram of the full CPU-to-GPU frame pipeline *(click **Fullscreen** on GitHub)* |
| [ReSTIR PT Enhanced](docs/rendering/restir_pt.md) | Phase 6 unified path-tracing architecture, 64B reservoir layout, wavefront stages, and ReSTIR-PG |
| [Phase 6 Benchmarks & Verification](docs/6/task8-optimization-and-verification-report.md) | `3440×1440` benchmarks, Nsight hardware counter progression, unbiasedness, and stability audits |
| [Phase 6 Photo Collection](docs/6/6-images.md) | 95 visual captures across Sponza, Two-Room, Sandbox, Cornell Box, denoiser shootouts, and 4096-spp references |
| [Phase 6.1 (Complete — Tasks 1–8)](docs/phase-6.1/README.md) | Dynamic Cluster LOD DAG (shipping default), NVIDIA CLAS + Portable KHR RT, temporal stability, Infinite Reverse-Z, Sponza flame culling, and [Task 8 stability audit & `3440×1440` benchmarks](docs/phase-6.1/task-8.md) |
| [Phase 6.1 Task 7 & Benchmarks](docs/phase-6.1/task-7.md) | `1.067B`-triangle Large-World + Sponza scene, 50K+ scaling, F5 Geometry quality & diagnostics, non-RTX Advisor, and [224-job `3440×1440` benchmarks](docs/phase-6.1/task-7-benchmarks.md) |
| [Phase 6.2 Research](docs/phase-6.2/README.md) | Virtual textures, out-of-core streaming, and Intel’s trillion-triangle Jungle Ruins scene |
| [Roadmap](docs/roadmap.md) | Milestone history (Phases 0–6 / `v0.4.0`) and plans for Phases 6.1, 6.2, and 7 |
| [Future Work](docs/planning/future-work.md) | Cluster LOD, geometry memory and large-world validation, NRC/SHaRC, and multi-GPU coverage |
| [Rendering Deep Dives](docs/rendering/dlss_integration.md) | [DLSS & Ray Reconstruction](docs/rendering/dlss_integration.md) · [NRD Denoisers](docs/rendering/nrd_integration.md) · [RR Performance](docs/rendering/rr_performance.md) · [ReSTIR DI](docs/rendering/restir_di.md) · [Temporal Foundation](docs/rendering/temporal_foundation.md) · [Hi-Z Culling](docs/rendering/hiz_repair.md) |
| [Scene & Phase 5.1 Reports](docs/5.1/5.1-images.md) | [Phase 5.1 Gallery](docs/5.1/5.1-images.md) · [Intel New Sponza](docs/5.1/new-sponza.md) · [Cornell Box](docs/5.1/cornell-box.md) · [Spatial Upscaling](docs/5.1/spatial-upscaling.md) · [Integration Validation](docs/5.1/integration-validation.md) |

---

## Credits & Dependencies

- [Vulkan](https://www.vulkan.org/) · [GLFW](https://www.glfw.org/) · [GLM](https://github.com/g-truc/glm) · [Dear ImGui](https://github.com/ocornut/imgui)
- [fastgltf](https://github.com/spnda/fastgltf) · [tinyobjloader](https://github.com/tinyobjloader/tinyobjloader) · [meshoptimizer](https://github.com/zeux/meshoptimizer) · [stb_image](https://github.com/nothings/stb)
- [NVIDIA Streamline](https://github.com/NVIDIA-RTX/Streamline) (DLAA/DLSS, DLSS 4.5 Ray Reconstruction, Reflex, PC Latency Stats)
- [NVIDIA Real-Time Denoisers (NRD)](https://github.com/NVIDIAGameWorks/RayTracingDenoiser) (`RELAX`, `REBLUR`)
- [Intel New Sponza (2022)](https://www.intel.com/content/www/us/en/developer/topic-technology/graphics-research/samples.html) (CC BY 4.0) · [Cornell Box Reference Data](https://bowers.cornell.edu/computer-graphics/data)
