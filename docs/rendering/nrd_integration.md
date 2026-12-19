# NVIDIA Real-Time Denoisers (NRD): RELAX and REBLUR (`v0.4.1`)

MaksimEngine statically integrates **NVIDIA Real-Time Denoisers (`NRD v4.18.0`)** natively on Vulkan (no NRI, zero extra runtime DLLs) to provide analytical spatio-temporal denoising for **Native**, **EASU+RCAS**, **DLAA**, and **DLSS Super Resolution** across both ReSTIR DI and Unified ReSTIR PT Enhanced — including non-RTX GPUs via the unlocked **Live Settings Advisor** (`Native 100%` + `EASU+RCAS 85–50%` × `NRD`).

- **Related:** [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) · [Temporal Foundation](temporal_foundation.md) · [DLSS & Ray Reconstruction](dlss_integration.md)

---

## Modes & Mutual Exclusion

- **NRD RELAX (`RELAX_DIFFUSE_SPECULAR`):** Low-darkening diffuse/specular denoiser with resolution-scaled prepasses, 5-iteration à-trous filtering, and `AREA_3X3` hit-distance reconstruction on path-traced inputs.
- **NRD REBLUR (`REBLUR_DIFFUSE_SPECULAR`):** Hit-distance- and luminance-aware denoiser with restored PT diffuse/specular prepasses, `AREA_3X3` hit-distance reconstruction, `maxStabilizedFrameNum = 63`, and anti-firefly clamping.
- **Mutual Exclusion with DLSS Ray Reconstruction:** Selecting any DLSS RR mode automatically forces effective NRD to `Off` so lighting is never double-denoised. Whenever effective NRD is `Off`, all NRD I/O images and internal pools are freed completely (`0 MiB`).

---

## Native Vulkan Backend, Infinite Reverse-Z & Post-NRD Composition (`v0.4.1`)

- **Build-Time Integration (`cmake/NRD.cmake`):** Downloads and SHA-256-verifies `NVIDIA-RTX/NRD v4.18.0`, `MathLib v11`, and `ShaderMake`, compiles all **`159` NRD compute SPIR-V shaders** offline via `dxc.exe` (`NRD_NORMAL_ENCODING=2` `R10G10B10A2_UNORM`, `NRD_ROUGHNESS_ENCODING=1`), links `libNRD.a` statically, and stages the MIT notice at `nvidia-notices/nrd-license.txt`.
- **Demodulation, Infinite Reverse-Z Sky Contract & Sun-Miss Sentinels (`nrd_denoiser.cpp`, `nrd_compose.comp`):**
  - Both ReSTIR DI and ReSTIR PT (`_nrd` shader variants) split lighting into demodulated diffuse and specular radiance (`R16G16B16A16_SFLOAT`), linear `viewZ`, unjittered 2.5D motion, packed `R10G10B10A2` world normal + roughness, and physical/virtual hit distances (`sunDiffDist` for occluded sunlight, unfolded virtual specular hit distance for reflections).
  - Under **Infinite Reverse-Z** (`near = 0.01 m`), NRD keeps its sky depth strictly **above the denoising range** and decoupled from per-frame dynamic `rayTMax`, while the **5 `100.0 m` sun-miss sentinels** remain intentionally decoupled so distant scene bounds never skew diffuse shadow penumbra filtering.
- **WBOIT & 4-Stage Flame Composite Order:** Lighting/RT → **`blend::record_draw`** (`AlphaMode::Blend` mesh-shader McGuire–Bavoil WBOIT into `2× R16G16B16A16_SFLOAT` accum/trans) → **NRD + `nrd_compose.comp`** (remodulating denoised diffuse/specular by albedo + emission into `temporal.color`) → optional DLAA/DLSS SR → **`blend::record_composite`** (`blend_composite.comp`) → **Task 6 4-stage flame pipeline** (`candle_flame_cull` + `candle_flame_classify` + dual 1D indirect `candle_flame_fg` 64t compacted + `candle_flame_composite` mirror tiles, `0.63–1.01 ms`) → optional EASU+RCAS → ACES tone mapping.
- **0-Reset Auto Cluster LOD Continuity & Diagnostics:** Auto Cluster LOD transitions preserve NRD history with **`0` resets** across all **`25/25`** `VKE_LOD_STABILITY_AUDIT` pairs (`0.002%` REBLUR / `0.011%` RELAX boiling across 10 DAG levels on Sponza). `F5` exposes NRD controls, VRAM/timing telemetry (`denoiserMs`), debug views `10..15` (demodulated diffuse/specular, normals/roughness, `viewZ`/hit distance, and NRD's `OUT_VALIDATION` overlay), and live **`NRD resets`** (alongside `RR resets`) in `F5 → Geometry and culling → Temporal history`.

---

## Verified Quality, Timing & VRAM (RTX 3090)

### Phase 6.1 (`v0.4.1`, Dec 18, 2026) — Auto Cluster LOD (`3440×1440`, Driver `621.47`, Release)

| Scene / Workload | Reconstruction + Denoiser | CLAS GPU (ms / FPS) | Portable KHR (ms / FPS) |
| :--- | :--- | ---: | ---: |
| **Sponza Cam 01** (`32.4M` tris + 10k candles + WBOIT) — `2B PT` | `DLSS Perf (50%) + REBLUR` | **`16.35 ms` (`61.17 FPS`)** | `15.22 ms` (`65.68 FPS`) |
| **Sponza Cam 01** — `2B PT` | `DLSS Perf (50%) + RELAX` | **`15.51 ms` (`64.48 FPS`)** | `14.97 ms` (`66.79 FPS`) |
| **Sponza Cam 01** — `2B PT` | `EASU+RCAS 67% + REBLUR` | **`22.95 ms` (`43.57 FPS`)** | `22.33 ms` (`44.78 FPS`) |
| **Sponza Cam 01** — `2B PT` | `EASU+RCAS 50% + REBLUR` | **`15.35 ms` (`65.15 FPS`)** | `14.75 ms` (`67.80 FPS`) |
| **Sponza Cam 01** — `ReSTIR DI` | `DLSS Perf (50%) + REBLUR` | **`8.96 ms` (`111.55 FPS`)** | `8.85 ms` (`113.05 FPS`) |
| **Sponza Cam 01** — `ReSTIR DI` | `EASU+RCAS 50% + REBLUR` | **`8.18 ms` (`122.26 FPS`)** | `7.78 ms` (`128.45 FPS`) |
| **1.067B Large-World Plaza** (`75,894` inst, `18,100` lights) — `2B PT` | `DLSS Perf (50%) + REBLUR` | **`9.37 ms` (`106.71 FPS`)** | `96.57 FPS` |
| **1.067B Large-World Vista** — `2B PT` | `DLSS Perf (50%) + REBLUR` | **`10.41 ms` (`96.05 FPS`)** | `101.52 FPS` |
| **1.067B Large-World Vista** — `2B PT` | `DLSS Perf (50%) + RELAX` | **`9.94 ms` (`100.65 FPS`)** | — |
| **1.067B Large-World Vista** — `ReSTIR DI` | `DLSS Perf (50%) + REBLUR` | **`7.60 ms` (`131.65 FPS`)** | — |
| **1.067B Large-World Vista** — `ReSTIR DI` | `EASU+RCAS 67% + REBLUR` | **`7.29 ms` (`137.13 FPS`)** | — |
| **1.067B Large-World Vista** — `ReSTIR DI` | `EASU+RCAS 50% + REBLUR` | **`5.80 ms` (`172.55 FPS`)** | — |

### Historical Baseline: Phase 6 — Unified ReSTIR PT Enhanced (`2B`, `v0.4.0`, Force LOD 0, NO EASU)

- **Static Quality (`1280×720` vs. 2048-spp MC-PT):**
  - **Two-Room 04:** Native REBLUR **`40.35 dB`**, Native RELAX **`39.43 dB`**, DLSS Q + REBLUR **`38.21 dB`**, DLSS Q + RELAX **`37.36 dB`** (vs. raw 1-spp `32.55 dB`).
  - **Cornell Box:** Native RELAX **`41.48 dB`**, Native REBLUR **`38.41 dB`**, DLSS Q + RELAX **`38.55 dB`**, DLSS Q + REBLUR **`36.23 dB`** (vs. raw 1-spp `35.51 dB`).
- **Dynamic Motion & Disocclusion (`Sandbox 64`, `960×540`):**
  - **NRD RELAX:** `29.26 dB` whole-frame, `30.51 dB` disoccluded, `31.62 dB` sudden disocclusion, **`0.000%` fireflies**, `0` resets.
  - **NRD REBLUR:** `29.43 dB` whole-frame, `29.39 dB` disoccluded, `31.09 dB` sudden disocclusion, `edgeRatio = 1.022`, **`0.000%` fireflies**, `0` resets.
- **`3440×1440` Sponza Temporal Stability & Performance (`v0.4.0`):** `DLSS Quality + NRD REBLUR` measured **`0.02%–0.04%`** frame-to-frame boiling (`0` `ff5x`/`ff10x` fireflies, `0` NaN), running **`31.5 / 33.3`** App/GPU FPS on `2B` Sponza 01 (`NRD 2.84 ms`, with `3440×1440` SSAA candles) and **`70.0 / 81.8`** on `2B` Two-Room 04 (`NRD 2.59 ms`).

### Historical Baseline: Phase 5.1 — Direct Lighting (`Sandbox 64`, `3440×1440`)

| Configuration | Internal Res | Static PSNR | GPU Frame (ms) | NRD Pass (ms) | NRD Pool VRAM |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Raw ReSTIR DI (`Off` + `Native`) | `3440×1440` | `21.66 dB` | `3.34 ms` | `0.00 ms` | `0.0 MiB` |
| **NRD RELAX** + `Native` | `3440×1440` | **`34.34 dB`** | `9.97 ms` | `5.19 ms` | `746.0 MiB` |
| **NRD RELAX** + `DLSS Quality` | `2293×960` | **`34.22 dB`** | **`6.10 ms`** | **`2.44 ms`** | `332.1 MiB` |
| **NRD REBLUR** + `Native` | `3440×1440` | `33.72 dB` | `8.56 ms` | `4.23 ms` | `696.0 MiB` |

All NRD paths pass **`143/143`** `spirv-val` checks, **`23/23`** `ctest` unit suites, **`25/25`** `VKE_LOD_STABILITY_AUDIT` pairs (`0` NRD resets), forced Vulkan Synchronization Validation (`0` engine/NRD hazards), and 3-cycle VRAM soak testing (`0.00 MiB` drift, `0 MiB` NRD memory when inactive or when DLSS RR is enabled). See [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) and the historical [Phase 6 Report](../6/task8-optimization-and-verification-report.md).
