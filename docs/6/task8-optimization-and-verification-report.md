# Phase 6 Benchmarks, Optimization & Verification Report (`v0.4.0`)

This report summarizes the optimization progression, final **`v0.4.0`** `3440×1440` benchmarks, unbiasedness and equal-GPU-cost audits, dynamic-motion quality, and temporal stability measurements for **Unified ReSTIR PT Enhanced**.

- **Hardware Baseline:** Windows 11 · **NVIDIA GeForce RTX 3090** (Ampere GA102, 24 GiB VRAM, driver `621.14`) · `3440×1440` Mailbox · Release (`-O3 -DNDEBUG`) · Force LOD 0 · Hi-Z ON · `100%` full internal path-tracing resolution (spatial upscaling **Off**).
- **Related Docs:** [ReSTIR PT Enhanced Architecture](../rendering/restir_pt.md) · [Phase 6 Photo Collection (95 Captures)](6-images.md)

---

## 1. Quality Policy & Headline Gains

- **Quality First:** All real-time measurements run strictly at **100% internal resolution** — no half-resolution GI/PT, no spatial upscaling (`Off (100%)`), and no biased radiance-cache shortcuts (NRC/SHaRC are deferred to Phase 7).
- **Bounce Presets:** Interactive path tracing defaults to **`2` bounces** (`Real-Time PT`, capturing `96.2%–96.4%` of 4-bounce energy), alongside **`1` bounce** (`Real-Time GI`, `90.6%–90.7%` energy) and **`4` bounces** (`Accuracy / Reference`).

### Pre-Optimization Baseline vs. Final `v0.4.0` (`3440×1440` Mailbox, `2B`, NO EASU)

| Scene / Mode | Pre-Optimization PT | Final `v0.4.0` PT | Final `v0.4.0` App / GPU FPS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| **Cornell Box** (`RR Balanced`) | `4.42 ms` | **`1.82 ms`** (`2.43×`) | **`90.6 / 102.9`** | `111.9 / 129.0` on `RR Perf` |
| **Sandbox 64** (`RR Balanced`) | `6.95 ms` | **`3.82 ms`** (`1.82×`) | **`76.4 / 84.0`** | `99.9 / 114.8` on `RR Perf` |
| **Two-Room 04** (`RR Balanced`) | `8.97 ms` | **`3.90 ms`** (`2.30×`) | **`74.6 / 82.7`** | `98.0 / 113.9` on `RR Perf` |
| **Sponza 01** (`RR Balanced`, 32.4M tris) | `44.17 ms` | **`11.25 ms`** (`3.93×`) | **`37.6 / 39.4`** | Includes `3.93 ms` `3440×1440` SSAA candle composite |
| **Sponza 01** (`RR Performance`) | `34.02 ms` | **`8.30 ms`** (`4.10×`) | **`45.1 / 48.6`** | **`55.4 / 60.0`** without SSAA candle composite |
| **Sponza 04** (`RR Performance`) | `28.5+ ms` | **`6.66 ms`** | **`50.8 / 53.9`** | **`67.0 / 73.9`** without SSAA candle composite |

---

## 2. Final `v0.4.0` `3440×1440` Mailbox Benchmarks (NO EASU)

### 2-Bounce Real-Time PT (Default) — `RR Balanced` (`1995×835`) & `RR Performance` (`1720×720`)

| Scene / View | `RR Bal` App / GPU FPS | `RR Bal` Frame (`PT` / `RR` ms) | `RR Perf` App / GPU FPS | `RR Perf` Frame (`PT` / `RR` ms) |
| :--- | ---: | ---: | ---: | ---: |
| **Cornell Box** | **`90.6 / 102.9`** | `9.72 ms` (`1.82` / `7.51`) | **`111.9 / 129.0`** | `7.75 ms` (`1.40` / `5.79`) |
| **Sandbox 64** (64 lights) | **`76.4 / 84.0`** | `11.91 ms` (`3.82` / `7.80`) | **`99.9 / 114.8`** | `8.71 ms` (`2.92` / `5.56`) |
| **Two-Room 01** (Interior) | **`76.3 / 84.2`** | `11.88 ms` (`3.82` / `7.81`) | **`94.5 / 109.3`** | `9.15 ms` (`2.98` / `5.91`) |
| **Two-Room 02** (Overhead) | **`87.7 / 97.2`** | `10.29 ms` (`2.10` / `7.58`) | — | — |
| **Two-Room 03** (Courtyard Sun) | **`78.4 / 87.0`** | `11.49 ms` (`2.93` / `7.89`) | — | — |
| **Two-Room 04** (Doorway Sun) | **`74.6 / 82.7`** | `12.10 ms` (`3.90` / `8.05`) | **`98.0 / 113.9`** | `8.78 ms` (`2.82` / `5.59`) |
| **Sponza 01** *(+ SSAA candles)* | **`37.6 / 39.4`** | `25.41 ms` (`11.25` / `7.87`) | **`45.1 / 48.6`** | `20.60 ms` (`8.30` / `5.99`) |
| **Sponza 03** *(+ SSAA candles)* | **`39.4 / 41.4`** | `24.16 ms` (`12.24` / `7.89`) | **`48.3 / 52.0`** | `19.24 ms` (`9.26` / `6.30`) |
| **Sponza 04** *(+ SSAA candles)* | **`41.9 / 44.5`** | `22.46 ms` (`8.61` / `7.87`) | **`50.8 / 53.9`** | `18.55 ms` (`6.66` / `6.03`) |
| **Sponza 01 / 04** *(no candle comp.)* | — | — | **`55.4 / 60.0`** · **`67.0 / 73.9`** | `16.66` / `13.54 ms` (`8.63` / `6.38` PT) |

*Under DLSS 4.5 RR, bypassing temporal/spatial reservoir reuse cuts `PT` time by `~2.3–3.0 ms` on Sponza while feeding uncorrelated 32-candidate inputs. Sponza's output-resolution `4×→16×` SSAA candle flame composite (`candle_flame_composite.comp`) adds `3.93–5.02 ms` on 10,000-candle Sponza (`0.00 ms` on all non-candle scenes).*

### Intel New Sponza (`3440×1440`, `2B` & `1B`, NO EASU, with SSAA Candle Composite) — All Modes

| Mode (Render → Output) | `2B` Cam 01/03/04 App (GPU) FPS | `2B` Cam 01 `PT` / `NRD` / `Recon` ms | `1B` Cam 01/03/04 App (GPU) FPS | `1B` Cam 01 `PT` / `NRD` / `Recon` ms |
| :--- | ---: | ---: | ---: | ---: |
| **Native Raw 1-spp** (`3440×1440`) | `20.9/19.7/25.0` (`21.3/20.2/26.2`) | `39.93 / 0.00 / 0.00` | `22.1/21.5/28.0` (`23.6/22.2/29.0`) | `35.54 / 0.00 / 0.00` |
| **DLSS Q + NRD RELAX** (`2293×960`) | `31.2/31.5/35.2` (`32.7/33.1/37.3`) | `19.35 / 3.36 / 1.56` | `33.3/33.8/38.8` (`35.4/35.5/41.1`) | `16.81 / 3.13 / 1.60` |
| **DLSS Q + NRD REBLUR** (`2293×960`) | `31.5/32.1/36.7` (`33.3/33.4/38.6`) | `19.47 / 2.84 / 1.56` | `33.2/34.0/39.7` (`35.7/35.7/41.9`) | `16.87 / 2.77 / 1.57` |
| **DLSS 4.5 RR Quality** (`2293×960`) | `31.9/32.7/35.4` (`33.3/34.2/37.2`) | `14.49 / 0.00 / 9.20` | `33.2/35.0/37.8` (`35.0/36.5/40.0`) | `12.38 / 0.00 / 9.53` |
| **DLSS 4.5 RR Balanced** (`1995×835`) | **`37.6/39.4/41.9`** (`39.4/41.4/44.5`) | `11.25 / 0.00 / 7.87` | **`40.0/42.4/45.1`** (`42.3/45.0/48.0`) | `9.26 / 0.00 / 7.95` |
| **DLSS 4.5 RR Performance** (`1720×720`) | **`45.1/48.3/50.8`** (`48.6/52.0/53.9`) | `8.30 / 0.00 / 5.99` | **`48.5/51.0/52.1`** (`52.1/54.8/55.8`) | `6.41 / 0.00 / 6.24` |

*(Additional `2B` benchmarks on lighter scenes: Cornell Native Raw `99.9 / 113.3` App/GPU FPS, Two-Room 04 Native Raw `56.5 / 59.9`, Two-Room 04 DLSS Q + RELAX `73.6 / 80.9`, Two-Room 04 DLSS Q + REBLUR `70.0 / 81.8`, Two-Room 04 RR Quality `59.6 / 65.8`.)*

---

## 3. Wavefront Optimization & Nsight Graphics Hardware Progression

Captured with **NVIDIA Nsight Graphics GPU Trace** on **Intel New Sponza 01** (`1995×835 → 3440×1440`, `2B`, `RR Balanced`, 32.4M tris + 10k candles; Nsight runs at locked profiling clocks while live boost clocks run ~10% faster):

| Optimization Stage | Key Changes | Nsight Frame | Nsight PT | DLSS RR | RT Core % | CS Occ % | L2 Hit % | DRAM % | FE WFI % |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Initial Monolithic PT** | Monolithic `pt_initial` (`-O0`), 10k separate candle TLAS instances, 256t spatial barriers | `56.73 ms` | `45.55 ms` | `6.66 ms` | `12.6%` | `19.2%` | `79.1%` | `24.9%` | `67.1%` |
| **Compiler & Ray Cuts** | `glslc -O`, terminal bounce CH cut (`-33%` CH rays), fast/slow `k=1,2` vs `k>=3` split | `48.97 ms` | `38.38 ms` | `6.91 ms` | `9.1%` | `21.7%` | `79.1%` | `24.8%` | `60.9%` |
| **Wavefront + BVH** | 7-stage wavefront (`WF 1..7`), 4 m cell+octant B2 radix sort, clustered candle proxy BLASes, `hitT` foliage LOD | `27.22 ms` | `16.99 ms` | `6.40 ms` | `16.2%` | `26.1%` | `75.5%` | `34.2%` | `4.2%` |
| **Register & Memory Diet** | `vec4` vertex loads, zero-TXQ material lookup, 32B `PtFastLightAlias`, 0-ULP FP32 split temporal, `W2O=0` Bit-21 identity TLAS, 96-VGPR Spatial Fast (`Occ 34% → 58%`), fused `16×16` Final Shade + Dup + PG, zero-WFI timestamp aliasing (`37 → 0` WFIs), pre-ImGui Hi-Z | `25.13 ms` *(live `22.87 ms`)* | `14.10 ms` *(live `14.28 ms`)* | `6.60 ms` *(live `6.89 ms`)* | `16.3%` | `28.4%` | `71.8%` | `36.2%` | `6.6%` |

- **Subsequent Visual & Stability Hardening (`v0.4.0`):** Switched DLSS 4.5 RR to uncorrelated 1-spp + 32 DI RIS candidates (cutting Sponza `PT` further from `14.28 → 11.25 ms` on RR Balanced and `10.61 → 8.30 ms` on RR Performance), added toroidal `16×16` STBN QMC + ReSTIR-PG multi-LOD fallback (eliminating shadow-edge crawl and RR wiggle), restored NRD ReBLUR PT prepass + `AREA_3X3` hit-distance reconstruction, and added adaptive `4×→16×` SSAA primary + mirror-reflected candle flame compositing (`candle_flame_composite.comp`) across all 30 Sponza windows.
- **GA102 Silicon Budget:** At `1995×835` Sponza 01 (`2B`), fixed NVIDIA NGX `dlssRrMs` (`~7.87 ms`), Sponza's `3440×1440` SSAA candle composite (`~3.93 ms`), and non-PT geometry/Hi-Z (`~1.7 ms`) leave `11.25 ms` for full-resolution unbiased ray traversal and shading across 32.4M triangles and 10,000 candles. Pushing `RR Balanced` further on GA102 requires multi-bounce radiance caching (NRC/SHaRC), planned for Phase 7.

---

## 4. Unbiasedness & Equal-GPU-Cost Verification

### Unbiasedness (`320×180`, 256 Frames vs. 4096-spp MC-PT, `PG = 1`, `0` NaN)

| Scene | `1B` Rel Error (Avg PSNR) | `2B` Rel Error (Avg PSNR) | `4B` Rel Error (Avg PSNR) |
| :--- | ---: | ---: | ---: |
| **Cornell Box** | `0.109%` (`81.27 dB`) | `0.108%` (`79.31 dB`) | `0.134%` (`77.58 dB`) |
| **Sandbox 64** | `0.059%` (`73.14 dB`) | `0.079%` (`72.79 dB`) | `0.044%` (`70.18 dB`) |
| **Two-Room 04** | `0.055%` (`72.84 dB`) | `0.055%` (`69.91 dB`) | `0.070%` (`69.34 dB`) |

On 10k-candle Sponza 04 (`2B`), bounce-1/2 indirect roughness regularization (`>= 0.35`) and suffix luminance clamping (`maxLum = 20.0`) reduce raw `initial_only` `1sppMse` by **`5.74×`** (`1.7959 → 0.3131`, raising `avgPsnr` from `44.06 → 47.63 dB`), trading a `-3.81%` clamp on ultra-close `0.76 cm` candle-wax spikes (unclamped measurements match the 2048-spp MC reference within `0.009%`).

### Equal-GPU-Cost Comparison (`640×360`, `2B`, `PG = 1` vs. 4096-spp MC-PT)

| Scene (`2B`) | Matched MC-PT `spp` | ReSTIR PT `1-spp` PSNR | Equal-Cost MC-PT PSNR | PSNR Gain | MSE Reduction |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Cornell Box** | `7 spp` | **`33.52 dB`** | `22.88 dB` | **`+10.65 dB`** | **`11.60×` lower** |
| **Sandbox 64** | `5 spp` | **`31.57 dB`** | `11.03 dB` | **`+20.54 dB`** | **`113.28×` lower** |
| **Two-Room 04** | `4 spp` | **`31.87 dB`** | `23.99 dB` | **`+7.88 dB`** | **`6.14×` lower** |

---

## 5. Dynamic Motion, Denoised Quality & `3440×1440` Stability

### Dynamic Motion & Disocclusion (`Sandbox 64`, `960×540`, `2B`, `PG = 1`)

Evaluated across simultaneous camera strafe + yaw pan, a moving cube, 24 moving ceiling lights, and a sudden large disocclusion step against exact per-frame 1024-spp MC-PT references:

| Mode | Whole-Frame PSNR | Disocclusion PSNR | Sudden Disocc PSNR | Fireflies (`ff%`) | History Resets |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Raw 1-spp** | `20.62 dB` | — | — | `0.002%` | `0` |
| **DLSS 4.5 RR DLAA** | **`32.02 dB`** | **`29.62 dB`** | **`30.67 dB`** | **`0.000%`** | `0` |
| **DLSS 4.5 RR Quality** | **`31.71 dB`** | — | — | **`0.000%`** | `0` |
| **DLSS 4.5 RR Balanced** | **`31.90 dB`** | **`28.15 dB`** | — | **`0.000%`** | `0` |
| **DLSS 4.5 RR Performance** | **`31.63 dB`** | **`29.01 dB`** | — | **`0.000%`** | `0` |
| **NRD RELAX** | **`29.26 dB`** | **`30.51 dB`** | **`31.62 dB`** | **`0.000%`** | `0` |
| **NRD REBLUR** | **`29.43 dB`** | **`29.39 dB`** | **`31.09 dB`** | **`0.000%`** | `0` |

### Static Denoised Quality (`1280×720`, `2B` vs. 2048-spp MC-PT)

- **Cornell Box:** Raw `35.51 dB` · Native RELAX **`41.48 dB`** · Native REBLUR `38.41 dB` · DLSS Q + RELAX **`38.55 dB`** · DLSS Q + REBLUR `36.23 dB` · RR DLAA/Quality/Balanced/Perf **`39.93 / 40.12 / 39.99 / 39.90 dB`**.
- **Two-Room 04:** Raw `32.55 dB` · Native RELAX `39.43 dB` · Native REBLUR **`40.35 dB`** · DLSS Q + RELAX `37.36 dB` · DLSS Q + REBLUR **`38.21 dB`** · RR DLAA/Quality/Balanced/Perf **`44.59 / 43.82 / 43.86 / 43.21 dB`**.

### `3440×1440` Temporal Boiling & Firefly Stability (32 Frames, `2B`)

| Scene | Mode | `boilAll` | `boilNear` / `boilFar` | `ff5x` (`%`) | `ff10x` | `NaN` |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| **Sponza 01** (10k candles) | `PT` + `RR Performance` | **`0.04%`** | `0.04%` / `0.03%` | `2` (`0.000%`) | **`0`** | `0` |
| **Sponza 01** (10k candles) | `PT` + `DLSS Q + NRD REBLUR` | **`0.04%`** | `0.05%` / `0.04%` | **`0`** (`0.000%`) | **`0`** | `0` |
| **Sponza 01** (Sun-only edge) | `PT` + `RR Performance` | **`0.04%`** | `0.04%` / `0.03%` | `2` (`0.000%`) | **`0`** | `0` |
| **Sponza 01** (Sun-only edge) | `DI` + `DLSS Q + NRD REBLUR` | **`0.01%`** | `0.01%` / `0.01%` | **`0`** (`0.000%`) | **`0`** | `0` |
| **Sponza 04** (Colonnade + glass) | `PT` + `RR Performance` | **`0.01%`** | `0.00%` / `0.04%` | **`0`** (`0.000%`) | **`0`** | `0` |
| **Sponza 04** (Colonnade + glass) | `PT` + `DLSS Q + NRD REBLUR` | **`0.02%`** | `0.01%` / `0.07%` | **`0`** (`0.000%`) | **`0`** | `0` |

---

## 6. Verification Summary (`v0.4.0`)

| Check | Result |
| :--- | :--- |
| **CPU Unit Tests (`ctest`)** | **15/15 PASS** (temporal math, Hi-Z, reconstruction/Advisor, denoiser, meshlets, scene lighting, ReSTIR DI, BSDF/RT, MC-PT, ReSTIR PT, assets) |
| **SPIR-V Validation (`spirv-val --target-env vulkan1.3`)** | **81/81** Release engine shaders + **159** embedded NRD shaders PASS (`0` failures) |
| **Vulkan + Sync Validation (Debug & Release)** | **0 engine errors/hazards** across ReSTIR PT (all 11 debug views + `0.0 MiB` DI↔PT overlap), RR, NRD, Sponza reflected flames, and Hi-Z (`144/144` exact depth+HDR parity) |
| **3-Cycle VRAM/RAM Soak** | **`0.00 MiB` VRAM drift** (`3,102.09 → 3,102.09 MiB`) across Boulder ↔ Sandbox64 ↔ Sponza DI/PT + RR/RELAX/REBLUR + resize |
| **Portable Release Packaging (`v0.4.0`)** | Stripped `17.92 MiB` binary (`0` external MinGW DLLs), `40.24 MiB` `engine.pak` (`92` files), `79.49 MiB` Portable & `835.04 MiB` Portable-Sponza ZIPs verified |
