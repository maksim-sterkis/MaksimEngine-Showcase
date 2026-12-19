# Phase 6.1 Task 8 — `VKE_LOD_STABILITY_AUDIT`, Auto Cluster LOD Default Flip & Shipping `v0.4.1` Benchmarks

**Status:** Complete & Shipped (`v0.4.1`) · **Date:** December 18, 2026 · **Hardware Baseline:** Windows 11, NVIDIA GeForce RTX 3090 (`3440×1440`, Driver `621.47`, Vulkan `1.4.357`, SDK `1.4.350.0`) + Portable Vulkan 1.3 Fallback (`VKE_DISABLE_CLAS=1`)

---

## 1. Summary of Changes

1. **Unified 5-Scene × 5-Mode Stability Audit (`VKE_LOD_STABILITY_AUDIT`):**
   - Implemented `tests/lod_stability_audit.hpp` and wired it into `demo/main.cpp`.
   - Executes a paired **180-frame** continuous zoom/orbit + moving-object trajectory (`Force LOD 0` vs. `Auto Cluster LOD`) across all **5 scenes** (`sponza`, `boulder`, `two_room`, `sandbox64`, `large_world`) and all **5 production render modes** (`rr` DLSS 4.5 Ray Reconstruction DLAA, `reblur` NRD REBLUR, `relax` NRD RELAX, `raw_pt` Raw 2-Bounce ReSTIR PT, and `di` ReSTIR DI) with aligned Halton jitter phase (`sample % 16 == 0`).
   - Enforces zero temporal/denoiser/ReSTIR-PG resets, zero lazy BLAS / `vkDeviceWaitIdle` stalls, zero NaN/Inf pixels, paired steady-state & transition PSNR, motion-compensated `p99_pop` popping parity (`<= 1.10× LOD 0`), stationary boundary boil parity (`<= LOD 0 + 0.05%`), differential `ff10x` / `ff5xPct` firefly parity, dark-blotch checks, and Two-Room closed dark-room light-leak delta (`<= 2.0%`).
2. **Root MLOD v3 Sponza Migration & Auto Cluster LOD Shipping Default:**
   - Migrated root `assets/models/sponza` from MLOD v2 to the verified 150-model MLOD v3 hierarchy (`sponza_cluster_audit`: `12,835,643` source triangles, `33,329` groups, `526,891` clusters, `0` missing of `2,799,627` shared edge references, `sphereViolations = 0`, `errorPlateaus = 0`) so launching directly from the repository root runs full MLOD v3 Cluster LOD + CLAS natively.
   - Flipped the shipping startup default from `Force LOD 0` (`0`) to **`Auto Cluster LOD` (`-1`)** in `demo/main.cpp` (`manual_lod_override = -1`) and `src/renderer/culling.hpp` (`lodOverride = -1`), and tightened `VKE_STARTUP_SMOKE` to assert `manual_lod_override == -1` on clean launch.

### 1.1 Post-Task-8 `v0.4.1` Closure Additions

- **UI/HUD Overhaul, Persisted Display Settings & Scene Menu Cleanup:**
  - Rebuilt `F3` (fixed-width columns with zero jitter), `F4` (sectioned GPU/CPU performance overlay), and `F5` (collapsible inspector panels).
  - Persisted `cameraFov` (`35–100°`, default `45°`) and `geometryQuality` (`1–10`, default `8 = 1.00 px`) in `settings.ini` `[Display]`.
  - Trimmed active hotkeys to `WASD` + `Space`/`Left Shift` + mouse wheel, `P`, `Esc`, `F2`, `F3`, `F4`, and `F5`; simplified the `Esc` scene selector to the 4 shipping scenes (`Two-Room`, `Cornell Box`, `Intel New Sponza`, `Large-World 10 km`); and mounted Two-Room ceiling area lights flush against the ceiling at `y = 3.995`.
- **General `AlphaMode::Blend` WBOIT Pass & Large-World Bulk RT Anchor Fix:**
  - Added a dedicated Weighted Blended Order-Independent Transparency (WBOIT) pass (`src/renderer/blend_pass.{hpp,cpp}`, `shaders/blend.{mesh,frag}`, `shaders/blend_composite.comp`, `2× R16G16B16A16_SFLOAT` accumulation & transmittance targets) supporting dual-path surface decals and forward GGX PBR + RT-shadowed sun translucents, composited post-reconstruction right before candle flames.
  - Routed Intel New Sponza's `4` blend-containing models cleanly through WBOIT (`3` blend-only models excluded from opaque VisBuffer raster and RT TLAS → `32,365,549` opaque/masked LOD 0 tris in Sponza and `1,066,718,219` in Large-World), and fixed Large-World bulk RT anchor tracking (`bulkAnchorCam`) so distant cluster RT stays locked cleanly under free camera travel.

---

## 2. `VKE_LOD_STABILITY_AUDIT` Results (All 25/25 Pairs Passed)

Every pair completed **180 frames × 2 passes** (`Force LOD 0` vs. `Auto Cluster LOD`) with **`0` temporal/denoiser/PG resets**, **`0` lazy BLAS stalls** (all MLOD v3 scenes), **`0` `vkDeviceWaitIdle` stalls**, and **`0` NaN/Inf pixels**.

| Scene | Mode | Steady PSNR (dB) | Max Dip (dB) | `p99_pop` (Auto / Ref) | Boil % (Auto / Ref) | `ff5x %` (Auto / Ref) | Dark Blotch % | Dark-Room Delta % |
| :--- | :--- | ---: | ---: | :---: | :---: | :---: | ---: | ---: |
| **Boulder** | `rr` | `55.48` | `0.196` | `0.055 / 0.055` | `0.006 / 0.005` | `0.000 / 0.000` | `0.027%` | — |
| **Boulder** | `reblur` / `relax` / `raw_pt` / `di` | `99.00` | `0.000` | `0.247 / 0.247` | `0.000 / 0.000` | `0.000 / 0.000` | `0.095%` | — |
| **Two-Room** | `rr` | `44.07` | `0.472` | `0.749 / 0.749` | `0.007 / 0.007` | `0.000 / 0.000` | `0.021%` | `0.480%` |
| **Two-Room** | `reblur` | `46.02` | `0.214` | `0.758 / 0.758` | `0.000 / 0.000` | `0.000 / 0.000` | `0.002%` | `0.116%` |
| **Two-Room** | `relax` | `45.99` | `0.211` | `0.758 / 0.758` | `0.000 / 0.000` | `0.000 / 0.000` | `0.004%` | `0.036%` |
| **Two-Room** | `raw_pt` | `32.63` | `0.117` | `0.759 / 0.759` | `0.160 / 0.165` | `0.000 / 0.000` | `0.284%` | `0.011%` |
| **Two-Room** | `di` | `34.87` | `0.072` | `0.759 / 0.759` | `0.099 / 0.096` | `0.000 / 0.000` | `0.148%` | `0.166%` |
| **Sandbox64** | `rr` | `54.75` | `0.000` | `0.091 / 0.090` | `0.002 / 0.002` | `0.000 / 0.000` | `0.000%` | — |
| **Sandbox64** | `reblur` | `37.00` | `0.319` | `0.977 / 0.977` | `0.000 / 0.000` | `0.000 / 0.000` | `0.000%` | — |
| **Sandbox64** | `relax` | `40.66` | `0.420` | `0.977 / 0.977` | `0.000 / 0.000` | `0.000 / 0.000` | `0.000%` | — |
| **Sandbox64** | `raw_pt` | `20.43` | `0.181` | `0.977 / 0.977` | `1.041 / 1.018` | `0.002 / 0.003` | `0.330%` | — |
| **Sandbox64** | `di` | `21.37` | `0.147` | `0.988 / 0.988` | `1.261 / 1.291` | `0.000 / 0.000` | `2.013%` | — |
| **Sponza** *(10k candles, 10 DAG levels `0x3ff`)* | `rr` | `35.66` *(self-ref `36.55`)* | `2.610` | `0.563 / 0.563` | `0.026 / 0.036` | `0.037 / 0.036` | `0.151%` *(self-ref `0.536%`)* | — |
| **Sponza** | `reblur` | `28.14` *(self-ref `29.87`)* | `0.626` | `0.679 / 0.678` | `0.002 / 0.002` | `0.035 / 0.034` | `5.824%` *(self-ref `5.792%`)* | — |
| **Sponza** | `relax` | `27.11` | `0.138` | `0.663 / 0.666` | `0.011 / 0.009` | `0.033 / 0.033` | `4.264%` | — |
| **Sponza** | `raw_pt` | `21.69` | `0.380` | `0.793 / 0.793` | `8.885 / 8.857` | `0.225 / 0.228` | `35.940%` | — |
| **Sponza** | `di` | `21.07` | `0.016` | `0.782 / 0.783` | `4.977 / 4.983` | `0.139 / 0.147` | `42.153%` | — |
| **Large-World** *(1.067B tris, 8 DAG levels `0xff`)* | `rr` | `42.32` | `0.254` | `0.294 / 0.291` | `0.020 / 0.019` | `0.015 / 0.015` | `0.050%` | — |
| **Large-World** | `reblur` | `34.14` | `0.189` | `0.393 / 0.394` | `0.000 / 0.000` | `0.015 / 0.014` | `1.421%` | — |
| **Large-World** | `relax` | `33.54` | `0.737` | `0.375 / 0.382` | `0.008 / 0.005` | `0.015 / 0.016` | `1.654%` | — |
| **Large-World** | `raw_pt` | `29.46` | `0.598` | `0.498 / 0.497` | `1.433 / 1.439` | `0.048 / 0.049` | `13.987%` | — |
| **Large-World** | `di` | `28.64` | `0.176` | `0.579 / 0.579` | `0.828 / 0.825` | `0.036 / 0.038` | `23.342%` | — |

> **Stochastic baseline note on 10,000-candle Sponza:** Because ReSTIR PT seeds its PRNG from the monotonic `temporal.history.submitted` counter and `ReSTIR-PG` uses lock-free atomic splatting, an `LOD 0 vs. LOD 0` self-reference baseline on 10,000-candle Sponza measured `36.55 dB` (`0.536%` blotch) under RR and `29.87 dB` (`5.792%` blotch) under REBLUR. Auto Cluster LOD matched or beat the LOD 0 self-reference on popping, boundary boil (`0.026%` vs `0.036%`), `ff5x`, and RR dark-blotch (`0.151%` vs `0.536%`) across 10 active DAG levels.

---

## 3. Final Shipping `3440×1440` RTX 3090 Benchmarks (Release `v0.4.1`, Post-WBOIT, Root MLOD v3, Auto Cluster LOD Default)

Full 224-job Release sweep (`112` NVIDIA CLAS + `112` Portable KHR) measured at `3440×1440` borderless presentation (December 18, 2026). See [task-7-benchmarks.md](task-7-benchmarks.md) for all 224 rows.

### A. Intel New Sponza (`32.4M` Opaque+Masked Tris + WBOIT + 10k Candles, Preset 01) — Auto Cluster LOD vs. Force LOD 0 (`3440×1440`, NVIDIA CLAS)

| Render Mode | Auto Cluster LOD (ms / FPS) | Force LOD 0 (ms / FPS) | Geo Raster (Auto vs. LOD 0) | Auto Gain vs. LOD 0 | Auto Gain vs. `v0.4.0` Baseline |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **2B PT · RR Quality (67%)** | `23.75 ms` (**`42.10 FPS`**) | `23.72 ms` (`42.15 FPS`) | `0.47` vs `0.88 ms` | `~parity` (`-0.41 ms` geo) | — |
| **2B PT · RR Balanced (58%)** | `19.78 ms` (**`50.54 FPS`**) | `20.62 ms` (`48.49 FPS`) | `0.42` vs `0.84 ms` | **`-0.84 ms` (`+2.05 FPS`)** | **`-5.63 ms` (`+28.4%`)** vs `25.41 ms` |
| **2B PT · RR Performance (50%)** | `14.85 ms` (**`67.33 FPS`**) | `15.13 ms` (`66.10 FPS`) | `0.38` vs `0.80 ms` | **`-0.28 ms` (`+1.23 FPS`)** | **`-5.75 ms` (`+38.7%`)** vs `20.60 ms` |
| **2B PT · RR UltraPerf (33%)** | `8.98 ms` (**`111.30 FPS`**) | `9.56 ms` (`104.55 FPS`) | `0.33` vs `0.76 ms` | **`-0.58 ms` (`+6.75 FPS`)** | — |
| **2B PT · DLSS Perf + REBLUR** | `16.35 ms` (**`61.17 FPS`**) | `15.95 ms` (`62.69 FPS`) | `0.38` vs `0.79 ms` | `+0.40 ms` (`-0.41 ms` geo) | — |
| **2B PT · EASU+RCAS 67% + REBLUR** | `22.95 ms` (**`43.57 FPS`**) | `24.16 ms` (`41.40 FPS`) | `0.44` vs `0.82 ms` | **`-1.21 ms` (`+2.17 FPS`)** | — |
| **ReSTIR DI · RR Performance (50%)** | `13.01 ms` (**`76.88 FPS`**) | — | `0.38 ms` | — | — |
| **ReSTIR DI · DLSS Perf + REBLUR** | `8.96 ms` (**`111.55 FPS`**) | — | `0.38 ms` | — | — |

### B. 1.067-Billion-Triangle Large-World (`75,894` Instances, `18,100` Lights, Auto Cluster LOD, `3440×1440`)

| Scene Preset | Mode | NVIDIA CLAS (ms / FPS) | Portable KHR (ms / FPS) | CLAS Geo + Cull | CLAS VRAM |
| :--- | :--- | ---: | ---: | ---: | ---: |
| **LW Plaza (2B PT)** | RR Quality (67%) | `16.74 ms` (**`59.74 FPS`**) | `16.44 ms` (`60.82 FPS`) | `0.31 + 2.61 ms` | `4,541.1 MiB` |
| **LW Plaza (2B PT)** | RR Balanced (58%) | `13.26 ms` (**`75.44 FPS`**) | `14.66 ms` (`68.21 FPS`) | `0.34 + 2.61 ms` | `4,191.2 MiB` |
| **LW Plaza (2B PT)** | RR Performance (50%) | `11.65 ms` (**`85.83 FPS`**) | `11.32 ms` (`88.37 FPS`) | `0.31 + 2.55 ms` | `3,901.5 MiB` |
| **LW Plaza (2B PT)** | DLSS Perf + REBLUR | `9.37 ms` (**`106.71 FPS`**) | `10.35 ms` (`96.57 FPS`) | `0.31 + 2.52 ms` | `3,905.4 MiB` |
| **LW Vista (2B PT)** | RR Balanced (58%) | `14.40 ms` (**`69.45 FPS`**) | `14.02 ms` (`71.33 FPS`) | `1.20 + 2.46 ms` | `4,191.2 MiB` |
| **LW Vista (2B PT)** | RR Performance (50%) | `11.38 ms` (**`87.86 FPS`**) | `12.37 ms` (`80.81 FPS`) | `1.13 + 2.43 ms` | `3,901.5 MiB` |
| **LW Vista (2B PT)** | DLSS Perf + REBLUR | `10.41 ms` (**`96.05 FPS`**) | `9.85 ms` (`101.52 FPS`) | `1.10 + 2.37 ms` | `3,905.4 MiB` |
| **LW Courtyard (2B PT)** | RR Balanced (58%) | `22.72 ms` (**`44.01 FPS`**) | `22.98 ms` (`43.53 FPS`) | `0.39 + 2.43 ms` | `4,188.6 MiB` |
| **LW Courtyard (2B PT)** | RR Performance (50%) | `18.38 ms` (**`54.40 FPS`**) | `17.23 ms` (`58.04 FPS`) | `0.34 + 2.40 ms` | `3,899.0 MiB` |
| **LW Courtyard (2B PT)** | RR UltraPerf (33%) | `11.37 ms` (**`87.98 FPS`**) | `11.39 ms` (`87.76 FPS`) | `0.28 + 2.32 ms` | `3,469.5 MiB` |
| **LW Vista (ReSTIR DI)** | DLSS Perf + REBLUR | `7.60 ms` (**`131.65 FPS`**) | `7.85 ms` (`127.44 FPS`) | `1.08 + 2.35 ms` | `3,626.5 MiB` |
| **LW Vista (ReSTIR DI)** | EASU+RCAS 67% + REBLUR | `7.29 ms` (**`137.13 FPS`**) | `7.74 ms` (`129.28 FPS`) | `0.97 + 2.13 ms` | `3,820.8 MiB` |

### C. Mailbox `VKE_RESTIR_PT_BENCH` (`3440×1440`, 120 Measured Frames, CLAS) & Sponza VRAM Audit (`VKE_SPONZA_BENCH=15`)

| Scene / Configuration | Mode | App / GPU FPS | Frame Time | Notes |
| :--- | :--- | ---: | ---: | :--- |
| **Cornell Box** (`2B` PT) | RR Balanced (58%) | **`97.6 / 115.0`** | `8.70 ms` | `1.61 ms` PT |
| **Cornell Box** (`2B` PT) | RR Performance (50%) | **`123.6 / 147.7`** | `6.77 ms` | `1.23 ms` PT |
| **Two-Room 01–04** (`2B` PT, ceiling-mounted lights) | RR Balanced (58%) | **`78.2–93.1 / 85.9–104.8`** | `9.54–11.64 ms` | `2.03–3.88 ms` PT |
| **Two-Room 01–04** (`2B` PT, ceiling-mounted lights) | RR Performance (50%) | **`99.4–112.0 / 116.4–126.6`** | `7.90–8.59 ms` | `1.54–2.92 ms` PT |
| **Sponza 01/03/04** (`2B` PT, Force LOD 0 CLAS + Flame + WBOIT) | RR Balanced (58%) | **`45.1–52.4 / 48.3–56.2`** | `17.78–20.69 ms` | Flame `0.63–1.01 ms` |
| **Sponza 01/03/04** (`2B` PT, Force LOD 0 CLAS + Flame + WBOIT) | RR Performance (50%) | **`55.8–65.7 / 61.5–73.4`** | `13.62–16.27 ms` | Full 10k candles + WBOIT |
| **Sponza 01/03/04** (`1B` GI, Force LOD 0 CLAS + Flame + WBOIT) | RR Performance (50%) | **`60.5–72.2 / 67.7–83.4`** | `11.99–14.78 ms` | Single-bounce real-time GI |

**Sponza VRAM & Native Raster Audit (`VKE_SPONZA_BENCH=15`):**
- **Adaptive Vertex Compression (`20 B CompactVertex` / `24 B PackedVertex` / `28 B WideVertex`):** `150` models, `8,132,534` source vertices → `169,581,312 B` (`161.73 MiB`, **`210.57 MiB` saved** vs. `48 B` vertices).
- **NVIDIA CLAS (LOD 0):** `core = 607.87 MiB` (`637,401,728 B`), `withTlas = 609.06 MiB` (`638,641,024 B`, **`-624.41 MiB`** vs. `v0.4.0`'s `1,233.47 MiB`), `withScene = 667.87 MiB` (`700,312,304 B`, **`-649.08 MiB`** vs. `v0.4.0`'s `1,316.95 MiB`).
- **Portable KHR (`Auto`, `VKE_DISABLE_CLAS=1`):** `core = 880.00 MiB` (`922,741,472 B`), `withTlas = 881.18 MiB` (`923,980,768 B`), `withScene = 939.99 MiB` (`985,652,048 B`), **`0` inline builds**.
- **Native `3440×1440` Sponza Auto Raster:** **`0.596 ms`** static (`cull 0.164 ms`, `hiz 0.101 ms`) / **`0.641 ms`** pan (`cull 0.199 ms`, `hiz 0.206 ms`) — cleanly under the `< 0.7 ms` Phase 6.1 target.

---

## 4. Final Verification Matrix (`v0.4.1`, All Passed, `0` Engine Vulkan/SyncVal Messages)

- **Builds:** Debug, Release-bench, and Release-notests builds all compile cleanly with zero warnings/errors.
- **CPU Tests (`ctest`):** **`23/23`** Release CTests passed (`12.33 s`).
- **SPIR-V Validation:** **`143/143`** CMake-compiled engine SPIR-V shaders (`93` base/KHR + `50` `.clas.spv` variants: `47` ray-query + `3` split-shade; including `blend.mesh`, `blend.frag`, `blend.frag.clas`, and `blend_composite.comp`) passed `spirv-val --target-env vulkan1.3`, alongside **`159`** embedded DXC NRD SPIR-V shaders.
- **Root Asset Audit:** `sponza_cluster_audit assets/models/sponza` passed (`150` models, `526,891` clusters, `0` missing shared edges, `0` sphere violations, `0` error plateaus).
- **Debug Vulkan Validation + SyncVal GPU Suite (run from root workspace):**
  - `VKE_STARTUP_SMOKE=1`: **PASSED** (`Two-Room, 1920x1080 Native, ReSTIR DI, Auto Cluster LOD`, `0` Validation/SyncVal errors).
  - `VKE_LOD_TEMPORAL_SMOKE=1` (NVIDIA CLAS & Portable KHR `VKE_DISABLE_CLAS=1`): **PASSED** (`0` engine Validation/SyncVal errors).
  - `VKE_LOD_STABILITY_AUDIT=1`: **`25/25`** pairs passed (`0` resets, `0` lazy/WFI stalls, `0` NaNs, `0` engine Validation/SyncVal errors).
  - `VKE_LARGE_WORLD_AUDIT=1` (1.067B CLAS & KHR): **PASSED** (`0` Validation/SyncVal errors).
  - `VKE_MEMORY_SOAK=1` (3-cycle steady-state drift):
    - Fixed CLAS: `2,260.27 MiB`, `steady(c3-c2) = 0.00 MiB`, `0` engine Validation/SyncVal errors.
    - Auto CLAS: `2,262.39 MiB`, `steady(c3-c2) = 0.00 MiB`, `0` engine Validation/SyncVal errors.
    - Portable KHR: `2,234.08 MiB`, `steady(c3-c2) = 0.00 MiB`, `0` engine Validation/SyncVal errors.
