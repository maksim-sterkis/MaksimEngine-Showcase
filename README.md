# MaksimEngine

<p align="center">
  <img src="docs/phase-6.1/images/lw-03-valley-vista-pt-rrq.jpg" alt="1.067B-Triangle Large-World Valley Vista — Auto Cluster LOD + CLAS + 2-Bounce ReSTIR PT Enhanced + DLSS 4.5 RR Quality (3440x1440)" width="48.5%" />
  <img src="docs/phase-6.1/images/sponza-01-main-atrium-pt-rrq.jpg" alt="Intel New Sponza Main Atrium — Auto Cluster LOD + CLAS + WBOIT + 2-Bounce ReSTIR PT Enhanced + DLSS 4.5 RR Quality (3440x1440)" width="48.5%" />
  <br/>
  <img src="docs/phase-6.1/images/sponza-03-lion-archway-pt-rrq.jpg" alt="Intel New Sponza Lion Archway — Auto Cluster LOD + CLAS + 2-Bounce ReSTIR PT Enhanced + DLSS 4.5 RR Quality (3440x1440)" width="48.5%" />
  <img src="docs/phase-6.1/images/two-room-04-pt-2b-rrq.jpg" alt="Two-Room Sandbox Doorway Sun Bounce — Ceiling-Mounted Lights + 2-Bounce ReSTIR PT Enhanced + DLSS 4.5 RR Quality (3440x1440)" width="48.5%" />
</p>
<p align="center">
  <sub><b>v0.4.1</b> — GPU-Driven Auto Cluster LOD DAG + NVIDIA CLAS / Portable KHR RT + Infinite Reverse-Z + WBOIT + Full-Resolution 2-Bounce Unified ReSTIR PT Enhanced + DLSS 4.5 Ray Reconstruction (3440×1440) · <a href="docs/phase-6.1/6.1-images.md">Phase 6.1 Gallery →</a> · <a href="docs/6/6-images.md">Phase 6 Gallery →</a> · <a href="docs/5.1/5.1-images.md">Phase 5.1 Gallery →</a></sub>
  <br/>
  <sub>Uncompressed PNGs: <a href="docs/phase-6.1/images/lw-03-valley-vista-pt-rrq.png">Large-World Valley Vista</a> · <a href="docs/phase-6.1/images/sponza-01-main-atrium-pt-rrq.png">Sponza Main Atrium</a> · <a href="docs/phase-6.1/images/sponza-03-lion-archway-pt-rrq.png">Sponza Lion Archway</a> · <a href="docs/phase-6.1/images/two-room-04-pt-2b-rrq.png">Two-Room 04</a></sub>
</p>

[![Vulkan](https://img.shields.io/badge/Vulkan-1.3-ED1B24?style=for-the-badge&logo=vulkan&logoColor=white)](https://www.vulkan.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases)
[![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://en.cppreference.com/w/cpp/20)
[![Pipeline](https://img.shields.io/badge/Pipeline-Cluster%20LOD%20%2B%20CLAS%20%2B%20ReSTIR%20PT-orange?style=for-the-badge)](docs/rendering/restir_pt.md)
[![Release](https://img.shields.io/badge/Release-v0.4.1-8A2BE2?style=for-the-badge&logo=github)](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases/tag/v0.4.1)

MaksimEngine is an experimental Vulkan 1.3 rendering engine written in C++20. It implements a GPU-driven **MLOD v3 Cluster LOD DAG** mesh-shader and visibility-buffer pipeline, dual **NVIDIA CLAS (`VK_NV_cluster_acceleration_structure`) + Portable Vulkan 1.3 KHR** ray tracing, **Infinite Reverse-Z**, mesh-shader **WBOIT** transparency, **full-resolution Unified ReSTIR PT Enhanced** real-time path tracing, an independent **4096-spp N-bounce Monte Carlo ground-truth path tracer**, native Vulkan **NVIDIA NRD**, and **DLSS 4.5 Ray Reconstruction**.

---

## Key Features

- **GPU-Driven Cluster LOD DAG & Compressed Visibility Buffer**: Offline MLOD v3 hierarchies (`meshoptimizer v1.3` + `clusterlod.h`) with Castaño (2010) alpha-coverage-preserving mipmaps and adaptive compressed GPU vertices (`20 B` Compact / `24 B` Packed / `28 B` Wide — saving `210.57 MiB` on Sponza). Per-frame GPU cluster traversal (`Auto Cluster LOD` shipping default, persisted `1–10` Geometry Quality `24.00 → 0.25 px` with hysteresis) feeds 3-`RasterClass` indirect mesh draws into a 64-bit `R32G32_UINT` visibility buffer decoded via shared shifted-homogeneous barycentrics (`vis_barycentrics.glsl`) and analytical `textureGrad` UV derivatives (`16×` aniso).
- **Two-Pass Conservative Hi-Z & Infinite Reverse-Z**: `clod_instances` → `clod_traverse` → `clod_cull_predict` / `clod_compact` (balanced 2D tile grids scaling past `65,535` tiles, verified at `1,832,005` Auto tiles) → 4-mip fused `hiz_fast.comp` → `clod_cull_recover`, paired with Infinite Reverse-Z (`near = 0.01 m`), 5-plane frustum culling, translation-free view-space unprojection, camera-centered `clipToPrevClip`, dynamic scene-derived `rayTMax`, and `F2` culling-camera freeze.
- **Dual RT Backend (NVIDIA CLAS + Portable Vulkan 1.3 KHR)**: Primary NVIDIA `VK_NV_cluster_acceleration_structure` (`FAST_TRACE` resident CLAS pool, budget-capped async coarse streaming, post-GeoPass GPU CBLAS assembly with LOD-bucketed sharing/caching, `O(1)` cluster-ID hit fetch, cutting Sponza geometry+AS VRAM by **`-624.41 MiB`** vs. `v0.4.0`) plus a zero-stall Portable Vulkan 1.3 static finest-cut DAG `VK_KHR` fallback (`VKE_DISABLE_CLAS=1`, 100% bit-exact LOD 0 parity), zero-copy in-place TLAS updates on motion, and `rtTopologyChanged` inverse-visibility guarding.
- **Full-Resolution Unified ReSTIR PT Enhanced & 4096-spp Reference**: Runs at 100% internal resolution (`WF 1..7`, `64 B` unified DI+GI reservoirs, Smith GGX + Bounded VNDF, Ray-Cone texture LOD, Hybrid Shift Mapping, Reciprocal CGNS + Disocclusion Pairwise MIS, non-neural 4-lobe vMF **ReSTIR-PG**, Hanika 2021 + Chiang 2019 dual shadow-terminator fix, and 7-cascade Auto-LOD temporal stability) alongside an independent `4096-spp` progressive MC-PT reference. Clean installs launch in `Direct Only (ReSTIR DI)` at `1920×1080` Native, with `1B` (GI), `2B` (PT), and `4B` (Accuracy) selectable in Settings (`0 MiB` pool overlap).
- **General WBOIT Transparency & 4-Stage GPU Sponza Candle Flames**: Mesh-shader McGuire–Bavoil WBOIT (`blend.mesh`/`blend.frag`/`blend_composite.comp`) renders `AlphaMode::Blend` decals (modulating denoised PT lighting) and free-standing translucents (forward GGX PBR + RT sun shadows), composited post-reconstruction ahead of a 4-stage GPU candle flame pipeline (`cull` → `classify` → dual 1D indirect `fg` + `composite`) that cuts `3440×1440` Sponza flame compositing from `~4–5 ms` to `0.63–1.01 ms`.
- **DLSS 4.5 Ray Reconstruction, NVIDIA NRD & Non-RTX Settings Advisor**: Supports Model K DLAA / DLSS Super Resolution, **DLSS 4.5 Ray Reconstruction (`preset F`)** via Streamline `2.14.16`, statically linked native Vulkan **NVIDIA NRD (`v4.18.0`: `RELAX`, `REBLUR`)**, optional EASU/RCAS spatial scaling, NVIDIA Reflex, and a capability-filtered live **Recommend... Settings Advisor** (unlocked on non-RTX GPUs for `Native 100%` + `EASU+RCAS 85–50%` × `NRD`).
- **Four Shipping Interactive Scenes**: **Lighting Sandbox (two rooms)** (startup default, ceiling-mounted area lights + `0.53°` sun), **Cornell Box**, **Intel New Sponza (2022)** (`32.4M` LOD 0 tris, toggleable Curtains / Ivy / Trees / 10k Emissive Candles, WBOIT, MLOD v3), and **Large-World (10 km)** (`1,066,718,219` LOD 0 tris, `75,894` instances, `18,100` lights, `20 km × 20 km` valley + 15.4K boulders + arches + monoliths + 10–11 km mountain ring + embedded full Intel New Sponza, 4 camera presets).
- **Offline Asset Pipeline & Diagnostics**: Compiles `.gltf`/`.obj` models into MLOD v3 `.glb` files with embedded KTX2 BC7/BC5 textures and packs `143` engine SPIR-V shaders into memory-mapped `engine.pak`; ships with a fixed-width `F3` HUD, sectioned `F4` performance overlay, and `F5` diagnostics inspector (`11` PT debug views + `7` Geometry & Culling debug views + live LOD/reset telemetry).

---

## Performance Snapshot (`3440×1440`, RTX 3090)

Measured in Release (`-O3 -DNDEBUG`, Driver `621.47`, **Auto Cluster LOD** default, full internal PT resolution, **2-Bounce Unified ReSTIR PT Enhanced + ReSTIR-PG**, Dec 18, 2026):

| Scene | Mode (Render → Output) | FPS (CLAS / KHR) | Frame / PT Time | Notes |
| :--- | :--- | ---: | ---: | :--- |
| **Cornell Box** | DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`) | `97.6` App / `115.0` GPU | `8.70 ms` / `1.61 ms` | `123.6 / 147.7` App/GPU FPS on RR Perf (`6.77 ms` / `1.23 ms` PT) |
| **Two-Room Sandbox (01–04)** | DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`) | `78.2–93.1` App / `85.9–104.8` GPU | `9.54–11.64 ms` / `2.03–3.88 ms` | `99.4–112.0 / 116.4–126.6` App/GPU FPS on RR Perf |
| **Intel New Sponza** *(32.4M tris + 10k candles + WBOIT, Cam 01)* | DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`) | `50.5` / `52.8` | `19.78 ms` / `18.95 ms` | **`-5.63 ms` (`+28.5%`)** vs. `v0.4.0` (`25.41 ms`); RR Quality `42.1` / `42.5 FPS` |
| **Intel New Sponza** *(32.4M tris + 10k candles + WBOIT, Cam 01)* | DLSS 4.5 RR Performance (`1720×720 → 3440×1440`) | `67.3` / `67.0` | `14.85 ms` / `14.92 ms` | **`-5.75 ms` (`+38.7%`)** vs. `v0.4.0` (`20.60 ms`); RR UltraPerf `111.3` / `115.5`; DLSS Perf + REBLUR `61.2` / `65.7`; EASU+RCAS 50% + REBLUR `65.2` / `67.8` |
| **Intel New Sponza (`1B` GI, 01/03/04)** | DLSS 4.5 RR Performance (`1720×720 → 3440×1440`) | `60.5–72.2` App / `67.7–83.4` GPU | `4.98–7.30 ms` PT | `ReSTIR DI` Cam 01: `76.9 FPS` RR Perf (`13.01 ms`), `111.6 FPS` DLSS Perf + REBLUR (`8.96 ms`) |
| **Large-World (`1.067B` tris, Plaza / Vista `80 m`)** | DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`) | `75.4` / `69.5` *(KHR `68.2` / `71.3`)* | `13.26 ms` / `14.40 ms` | Courtyard `44.0` / `43.5 FPS` (`22.72 ms`) |
| **Large-World (`1.067B` tris, Plaza / Vista `80 m`)** | DLSS 4.5 RR Performance (`1720×720 → 3440×1440`) | `85.8` / `87.9` *(KHR `88.4` / `80.8`)* | `11.65 ms` / `11.38 ms` | Courtyard `54.4` / `58.0 FPS` (`88.0` UltraPerf); DLSS Perf + REBLUR `106.7` / `96.1`; EASU+RCAS 50% + REBLUR `134.6` / `128.7`; `ReSTIR DI` Vista `131.7` / `172.6` |

Sponza CLAS LOD 0 geometry+AS VRAM drops to **`609.06 MiB`** (`withTlas`, **`-624.41 MiB`** vs. `v0.4.0` `1,233.47 MiB`) / **`667.87 MiB`** (`withScene`, **`-649.08 MiB`**), with Native `3440×1440` Sponza Auto raster at **`0.596 ms`** static / **`0.641 ms`** pan. Release verification passes **`23/23`** CTest suites, **`143/143`** engine SPIR-V + `159` NRD SPIR-V validations, **`25/25`** `VKE_LOD_STABILITY_AUDIT` pairs (`0` resets, `0` stalls, `0` NaNs), **`0.00 MiB`** 3-mode soak drift, and **`0`** engine Vulkan/SyncVal messages. See the [Phase 6.1 Task 8 Audit & Benchmarks](docs/phase-6.1/task-8.md) and [Phase 6 Unbiasedness & Verification Report](docs/6/task8-optimization-and-verification-report.md).

---

## Release Downloads (`v0.4.1`)

The latest release is [**MaksimEngine v0.4.1**](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases/tag/v0.4.1) (December 18, 2026) for 64-bit Windows 10 and 11, packaged as two self-contained portable ZIPs (file sizes and SHA-256 checksums are published on the GitHub release page):

| Archive | Included Scenes | Contents |
| :--- | :--- | :--- |
| [**MaksimEngine-v0.4.1-Portable.zip**](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases/download/v0.4.1/MaksimEngine-v0.4.1-Portable.zip) | Lighting Sandbox (two rooms), Cornell Box, Large-World (10 km) | Stripped `MaksimEngine.exe`, `engine.pak` (`143` compiled engine SPIR-V shaders, `11` GLBs, `1` KTX2), NVIDIA Streamline/DLSS/RR/Reflex DLLs, `nvidia-notices/`, and Microsoft VC++ runtimes |
| [**MaksimEngine-v0.4.1-Portable-Sponza.zip**](https://github.com/maksim-sterkis/MaksimEngine-Showcase/releases/download/v0.4.1/MaksimEngine-v0.4.1-Portable-Sponza.zip) | Everything above + MLOD v3 **Intel New Sponza (2022)** (base, Curtains, Ivy, Trees, 10k Emissive Candles, WBOIT blend assets, 2K capped textures, CC BY 4.0 credits) & embedded Sponza inside Large-World (10 km) | Everything in Portable + MLOD v3 `assets/models/sponza/` packages and CC BY 4.0 attribution |

**Quick start** — Extract the entire ZIP into a writable folder and launch **`MaksimEngine.exe`** beside `engine.pak`. Keep the DLLs, `nvidia-notices/`, and any `assets/` folder in place. Clean installs launch in **Lighting Sandbox (two rooms)** with `Direct Only (ReSTIR DI)` at `1920×1080` Native, **`Auto Cluster LOD`**, `cameraFov = 45°`, and `geometryQuality = 8` (`1.00 px`), persisted in `settings.ini`. Press **Esc** to switch scenes or open **Settings → Lighting & Upscaling**.

**Requirements:** A Vulkan 1.3 GPU with mesh shaders, acceleration structures, and ray queries (8 GB+ VRAM recommended for full Sponza / Large-World). NVIDIA GPUs with `VK_NV_cluster_acceleration_structure` automatically use the `FAST_TRACE` CLAS RT backend, while other Vulkan 1.3 GPUs use the Portable static finest-cut DAG `VK_KHR` fallback (also selectable via `VKE_DISABLE_CLAS=1`). DLAA, DLSS, Ray Reconstruction, and Reflex require a supported NVIDIA RTX GPU and current driver; non-RTX GPUs can use Native + EASU/RCAS + NRD and the live **Recommend... Settings Advisor**.

**Controls:** `WASD` + `Space`/`Left Shift` to move · Mouse wheel for speed · `P` mouse capture · `Esc` Pause/Scenes/Settings · `F2` freeze culling camera · `F3` HUD · `F4` performance · `F5` diagnostics. *(LOD mode, `1–10` Geometry Quality, culling toggles, and `7` geometry debug views live in `Settings` and `F5 → Geometry and culling`.)*

---

## Documentation

| Document | Summary |
| :--- | :--- |
| [File Architecture](docs/file.md) | Module layout across `demo/`, `src/`, `shaders/` (`143` engine + `159` NRD SPIR-V), offline tools, and `v0.4.1` verification limits |
| [Pipeline Flowchart](docs/flow.md) | Interactive Mermaid diagram of the `v0.4.1` CPU-to-GPU frame pipeline *(click **Fullscreen** on GitHub)* |
| [Phase 6.1 Photo Collection](docs/phase-6.1/6.1-images.md) | `v0.4.1` visual captures across 1.067B Large-World, Intel New Sponza (Auto Cluster LOD + CLAS + WBOIT), Two-Room Sandbox, and Cornell Box |
| [Phase 6.1 (Shipped — `v0.4.1`)](docs/phase-6.1/README.md) | GPU-driven MLOD v3 Cluster LOD DAG (`Auto Cluster LOD` default), NVIDIA CLAS + Portable KHR RT, 7-cascade temporal stability, Infinite Reverse-Z, 4-stage GPU Sponza flames, and [Task 8 stability audit & `3440×1440` benchmarks](docs/phase-6.1/task-8.md) |
| [Phase 6.1 Large-World & 224-Job Benchmarks](docs/phase-6.1/task-7-benchmarks.md) | `1.067B`-triangle Large-World + embedded Sponza scene, 50K+ scaling, and full 224-job `3440×1440` CLAS vs. KHR benchmarks |
| [ReSTIR PT Enhanced](docs/rendering/restir_pt.md) | Phase 6 unified path-tracing architecture, 64B reservoir layout, wavefront stages, and ReSTIR-PG |
| [Phase 6 Benchmarks & Verification](docs/6/task8-optimization-and-verification-report.md) | `3440×1440` benchmarks, Nsight hardware counter progression, unbiasedness, and stability audits |
| [Phase 6 Photo Collection](docs/6/6-images.md) | 95 visual captures across Sponza, Two-Room, Sandbox, Cornell Box, denoiser shootouts, and 4096-spp references |
| [Phase 6.2 Research](docs/phase-6.2/README.md) | Virtual textures, out-of-core streaming, and Intel’s trillion-triangle Jungle Ruins scene |
| [Roadmap](docs/roadmap.md) | Milestone history (Phases 0–6.1 / `v0.4.1`) and plans for Phases 6.2 and 7 |
| [Future Work](docs/planning/future-work.md) | Phase 6.2 Virtual Textures & Jungle Ruins, Phase 7 floating origin / NRC / SHaRC / refraction, and multi-GPU coverage |
| [Rendering Deep Dives](docs/rendering/dlss_integration.md) | [DLSS & Ray Reconstruction](docs/rendering/dlss_integration.md) · [NRD Denoisers](docs/rendering/nrd_integration.md) · [RR Performance](docs/rendering/rr_performance.md) · [ReSTIR DI](docs/rendering/restir_di.md) · [Temporal Foundation](docs/rendering/temporal_foundation.md) · [Hi-Z Culling](docs/rendering/hiz_repair.md) |
| [Scene & Phase 5.1 Reports](docs/5.1/5.1-images.md) | [Phase 5.1 Gallery](docs/5.1/5.1-images.md) · [Intel New Sponza](docs/5.1/new-sponza.md) · [Cornell Box](docs/5.1/cornell-box.md) · [Spatial Upscaling](docs/5.1/spatial-upscaling.md) · [Integration Validation](docs/5.1/integration-validation.md) |

---

## Credits & Dependencies

- [Vulkan](https://www.vulkan.org/) · [GLFW](https://www.glfw.org/) · [GLM](https://github.com/g-truc/glm) · [Dear ImGui](https://github.com/ocornut/imgui)
- [fastgltf](https://github.com/spnda/fastgltf) · [tinyobjloader](https://github.com/tinyobjloader/tinyobjloader) · [meshoptimizer](https://github.com/zeux/meshoptimizer) · [stb_image](https://github.com/nothings/stb)
- [NVIDIA Streamline](https://github.com/NVIDIA-RTX/Streamline) (DLAA/DLSS, DLSS 4.5 Ray Reconstruction, Reflex, PC Latency Stats)
- [NVIDIA Real-Time Denoisers (NRD)](https://github.com/NVIDIAGameWorks/RayTracingDenoiser) (`RELAX`, `REBLUR`)
- [Intel New Sponza (2022)](https://www.intel.com/content/www/us/en/developer/topic-technology/graphics-research/samples.html) (CC BY 4.0) · [Cornell Box Reference Data](https://bowers.cornell.edu/computer-graphics/data)
