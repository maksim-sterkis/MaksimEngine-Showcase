# NVIDIA Real-Time Denoisers (NRD): RELAX and REBLUR

MaksimEngine statically integrates **NVIDIA Real-Time Denoisers (`NRD v4.18.0`)** natively on Vulkan (no NRI, zero extra runtime DLLs) to provide analytical spatio-temporal denoising for **Native**, **DLAA**, and **DLSS Super Resolution** across both ReSTIR DI and Unified ReSTIR PT Enhanced.

---

## Modes & Mutual Exclusion

- **NRD RELAX (`RELAX_DIFFUSE_SPECULAR`):** Low-darkening diffuse/specular denoiser with resolution-scaled prepasses, 5-iteration à-trous filtering, and `AREA_3X3` hit-distance reconstruction on path-traced inputs.
- **NRD REBLUR (`REBLUR_DIFFUSE_SPECULAR`):** Hit-distance- and luminance-aware denoiser with restored PT diffuse/specular prepasses, `AREA_3X3` hit-distance reconstruction, `maxStabilizedFrameNum = 63`, and anti-firefly clamping.
- **Mutual Exclusion with DLSS Ray Reconstruction:** Selecting any DLSS RR mode automatically forces effective NRD to `Off` so lighting is never double-denoised. Whenever effective NRD is `Off`, all NRD I/O images and internal pools are freed completely (`0 MiB`).

---

## Native Vulkan Backend

- **Build-Time Integration (`cmake/NRD.cmake`):** Downloads and SHA-256-verifies `NVIDIA-RTX/NRD v4.18.0`, `MathLib v11`, and `ShaderMake`, compiles all **`159` NRD compute SPIR-V shaders** offline via `dxc.exe` (`NRD_NORMAL_ENCODING=2` `R10G10B10A2_UNORM`, `NRD_ROUGHNESS_ENCODING=1`), links `libNRD.a` statically, and stages the MIT notice at `nvidia-notices/nrd-license.txt`.
- **Demodulation & Composition (`nrd_denoiser.cpp`, `nrd_compose.comp`):**
  - Both ReSTIR DI and ReSTIR PT (`_nrd` shader variants) split lighting into demodulated diffuse and specular radiance (`R16G16B16A16_SFLOAT`), linear `viewZ`, unjittered 2.5D motion, packed `R10G10B10A2` world normal + roughness, and physical/virtual hit distances (`sunDiffDist` for occluded sunlight, unfolded virtual specular hit distance for reflections).
  - `nrd_compose.comp` remodulates denoised diffuse and specular irradiance by surface albedo plus emission into `temporal.color` prior to DLAA/DLSS SR or tone mapping.
- **Diagnostics:** `F5` exposes NRD controls, VRAM/timing telemetry (`denoiserMs`), and debug views `10..15` (demodulated diffuse/specular, normals/roughness, `viewZ`/hit distance, and NRD's `OUT_VALIDATION` overlay).

---

## Verified Quality, Timing & VRAM (RTX 3090)

### Phase 6 — Unified ReSTIR PT Enhanced (`2B`, `v0.4.0`, NO EASU)

- **Static Quality (`1280×720` vs. 2048-spp MC-PT):**
  - **Two-Room 04:** Native REBLUR **`40.35 dB`**, Native RELAX **`39.43 dB`**, DLSS Q + REBLUR **`38.21 dB`**, DLSS Q + RELAX **`37.36 dB`** (vs. raw 1-spp `32.55 dB`).
  - **Cornell Box:** Native RELAX **`41.48 dB`**, Native REBLUR **`38.41 dB`**, DLSS Q + RELAX **`38.55 dB`**, DLSS Q + REBLUR **`36.23 dB`** (vs. raw 1-spp `35.51 dB`).
- **Dynamic Motion & Disocclusion (`Sandbox 64`, `960×540`):**
  - **NRD RELAX:** `29.26 dB` whole-frame, `30.51 dB` disoccluded, `31.62 dB` sudden disocclusion, **`0.000%` fireflies**, `0` resets.
  - **NRD REBLUR:** `29.43 dB` whole-frame, `29.39 dB` disoccluded, `31.09 dB` sudden disocclusion, `edgeRatio = 1.022`, **`0.000%` fireflies**, `0` resets.
- **`3440×1440` Sponza Temporal Stability & Performance:** `DLSS Quality + NRD REBLUR` measures **`0.02%–0.04%`** frame-to-frame boiling (`0` `ff5x`/`ff10x` fireflies, `0` NaN), running **`31.5 / 33.3`** App/GPU FPS on `2B` Sponza 01 (`NRD 2.84 ms`, with `3440×1440` SSAA candles) and **`70.0 / 81.8`** on `2B` Two-Room 04 (`NRD 2.59 ms`).

### Phase 5.1 — Direct Lighting (`Sandbox 64`, `3440×1440`)

| Configuration | Internal Res | Static PSNR | GPU Frame (ms) | NRD Pass (ms) | NRD Pool VRAM |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Raw ReSTIR DI (`Off` + `Native`) | `3440×1440` | `21.66 dB` | `3.34 ms` | `0.00 ms` | `0.0 MiB` |
| **NRD RELAX** + `Native` | `3440×1440` | **`34.34 dB`** | `9.97 ms` | `5.19 ms` | `746.0 MiB` |
| **NRD RELAX** + `DLSS Quality` | `2293×960` | **`34.22 dB`** | **`6.10 ms`** | **`2.44 ms`** | `332.1 MiB` |
| **NRD REBLUR** + `Native` | `3440×1440` | `33.72 dB` | `8.56 ms` | `4.23 ms` | `696.0 MiB` |

All NRD paths pass `spirv-val --target-env vulkan1.3`, forced Vulkan Synchronization Validation (`0` engine/NRD hazards), and 3-cycle VRAM soak testing (`0.00 MiB` drift, `0 MiB` NRD memory when inactive or when DLSS RR is enabled). See [Phase 6 Benchmarks & Verification](../6/task8-optimization-and-verification-report.md).
