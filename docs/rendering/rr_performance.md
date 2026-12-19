# Ray Reconstruction Performance & Memory Analysis (`v0.4.1`)

Measured RTX 3090 (`3440×1440`, Driver `621.47`, Vulkan `1.4.357`, SDK `1.4.350.0`, Streamline `2.14.16` / NGX `310.9.16`, Release `-O3 -DNDEBUG`, December 18, 2026) GPU timing, NVIDIA Nsight Graphics counter analysis, and VRAM footprint for **DLSS 4.5 Ray Reconstruction (`preset F`)** across ReSTIR DI, Phase 6 **Unified ReSTIR PT Enhanced**, and Phase 6.1 **Auto Cluster LOD + Dual RT (`CLAS` / Portable `VK_KHR`) + 1.067B Large-World**.

- **Related:** [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) · [Task 6 Flame & Performance Benchmarks](../phase-6.1/task-6-benchmarks.md) · [DLSS & Ray Reconstruction](dlss_integration.md)

---

## Phase 6.1 (`v0.4.1`): Auto Cluster LOD + CLAS + 1.067B Large-World (`3440×1440`)

With Phase 6.1 (`v0.4.1`) **Auto Cluster LOD** (`geometryQuality = 8` / `1.00 px`), **Dual RT** (`VK_NV_cluster_acceleration_structure` vs. Portable `VK_KHR`), adaptive compressed `20/24/28 B` GPU vertices, `AlphaMode::Blend` WBOIT, and the Task 6 **4-stage split flame pipeline** (`candle_flame_cull` + `candle_flame_classify` + dual 1D indirect `candle_flame_fg` 64t compacted + `candle_flame_composite` mirror tiles):

### Geometry + Acceleration Structure VRAM Savings (Sponza & 1.067B Large-World)

| Scene / RT Backend | Geometry + AS (`withTlas`) | Total Scene (`withScene`) | Delta vs. `v0.4.0` / Notes |
| :--- | ---: | ---: | :--- |
| **Sponza CLAS LOD 0 (`v0.4.1`)** | **`609.06 MiB`** | **`667.87 MiB`** | **`-624.41 MiB`** `withTlas` (`v0.4.0`: `1,233.47 MiB`), **`-649.08 MiB`** `withScene` (`v0.4.0`: `1,316.95 MiB`), `-210.57 MiB` adaptive vertices |
| **Sponza Portable KHR Auto (`v0.4.1`)** | `881.18 MiB` | `939.99 MiB` | Static finest-cut `VK_KHR` fallback (`0` inline builds, 100% bit-exact LOD 0 parity) |
| **1.067B Large-World (`v0.4.1`)** | — | — | `75,894` instances, `18,100` lights; total process VRAM **`3,472–4,541 MiB`** across RR / DLSS+NRD modes |

### `v0.4.1` Measured RR Throughput (`3440×1440`, Auto Cluster LOD, Dec 18, 2026)

| Scene / Workload | Mode (Scale) | CLAS GPU (ms / FPS) | Portable KHR (ms / FPS) | Delta vs. `v0.4.0` Force LOD 0 |
| :--- | :--- | ---: | ---: | :--- |
| **Sponza Cam 01** (`32.4M` tris + 10k candles + WBOIT) — `2B PT` | `RR Quality` (`67%`) | **`23.75 ms` (`42.10 FPS`)** | `23.53 ms` (`42.49 FPS`) | `-6.24 ms` (`+26.3%` vs. `29.99 ms`) |
| **Sponza Cam 01** — `2B PT` | `RR Balanced` (`58%`) | **`19.78 ms` (`50.54 FPS`)** | `18.95 ms` (`52.76 FPS`) | **`-5.63 ms` (`+28.5%` vs. `25.41 ms`)** |
| **Sponza Cam 01** — `2B PT` | `RR Performance` (`50%`) | **`14.85 ms` (`67.33 FPS`)** | `14.92 ms` (`67.01 FPS`) | **`-5.75 ms` (`+38.7%` vs. `20.60 ms`)** |
| **Sponza Cam 01** — `2B PT` | `RR Ultra Perf` (`33%`) | **`8.98 ms` (`111.30 FPS`)** | `8.66 ms` (`115.51 FPS`) | — |
| **Sponza Cam 01** — `ReSTIR DI` | `RR Performance` (`50%`) | **`13.01 ms` (`76.88 FPS`)** | `13.75 ms` (`72.75 FPS`) | — |
| **1.067B Large-World Plaza** (`75,894` inst, `18,100` lights) — `2B PT` | `RR Balanced` (`58%`) | **`13.26 ms` (`75.44 FPS`)** | `68.21 FPS` | Auto Cluster LOD + CLAS |
| **1.067B Large-World Plaza** — `2B PT` | `RR Performance` (`50%`) | **`11.65 ms` (`85.83 FPS`)** | `88.37 FPS` | Auto Cluster LOD + CLAS |
| **1.067B Large-World Plaza** — `2B PT` | `RR Ultra Perf` (`33%`) | **`7.38 ms` (`135.47 FPS`)** | — | Auto Cluster LOD + CLAS |
| **1.067B Large-World Vista** — `2B PT` | `RR Balanced` (`58%`) | **`14.40 ms` (`69.45 FPS`)** | `71.33 FPS` | Auto Cluster LOD + CLAS |
| **1.067B Large-World Vista** — `2B PT` | `RR Performance` (`50%`) | **`11.38 ms` (`87.86 FPS`)** | `80.81 FPS` | Auto Cluster LOD + CLAS |
| **1.067B Large-World Courtyard** — `2B PT` | `RR Balanced` (`58%`) | **`22.72 ms` (`44.01 FPS`)** | `43.53 FPS` | Auto Cluster LOD + CLAS |
| **1.067B Large-World Courtyard** — `2B PT` | `RR Performance` (`50%`) | **`18.38 ms` (`54.40 FPS`)** | `58.04 FPS` | Auto Cluster LOD + CLAS |

- **Flame-Pass & Raster Takeaway (`v0.4.1`):** Replacing the single-pass output-resolution candle composite (`3.93–5.02 ms` in `v0.4.0`) with the Task 6 **4-stage split flame pipeline** (`candle_flame_cull` + `candle_flame_classify` + dual 1D indirect `candle_flame_fg` 64t compacted + `candle_flame_composite` mirror tiles) reduced Sponza's output-resolution candle pass to **`0.63–1.01 ms`** (saving **`2.08–3.57 ms`**), while native `3440×1440` Sponza Auto raster dropped to **`0.596 ms` static / `0.641 ms` pan**. Fixed NGX `dlssRrMs` (`~6.0–7.9 ms`) and primary/secondary path tracing dominate the remaining frame budget. See [Task 6 Flame & Performance Benchmarks](../phase-6.1/task-6-benchmarks.md) and [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md).

---

## Native vs. Upscaled RR Cost & Nsight Analysis (`3440×1440`, Historical Baseline)

Measured on `Sandbox64Interior` (ReSTIR DI, driver `621.14`, 600-frame Release medians) comparing native-resolution RR DLAA against Model K DLAA and upscaled RR modes:

| Mode | Input Res | Reconstruction (ms) | Lighting (ms) | Total GPU (ms) |
| :--- | ---: | ---: | ---: | ---: |
| **RR DLAA (`preset F`)** | `3440×1440` | `18.49` | `4.91` | `24.08` |
| **Ordinary DLAA (`preset K`)** | `3440×1440` | `1.42` | `2.88` | `4.83` |
| **RR Quality (`preset F`)** | `2293×960` | `8.63` | `2.23` | `11.49` |
| **RR Balanced (`preset F`)** | `1995×835` | `7.51` | `1.87` | `9.87` |
| **RR Performance (`preset F`)** | `1720×720` | `6.00` | `1.46` | `7.95` |
| **RR Ultra Performance (`preset F`)** | `1147×480` | `3.35` | `0.60` | `4.37` |

### Nsight Graphics Hardware Findings (`RR DLAA` at `3440×1440`)
- Each frame runs a single `nv.ngx.dlssd.Evaluate` marker (`~18.1 ms` median, 50 CUDA kernels, `99.91%` active kernel time, `~0.002 ms` engine wrapper overhead).
- Scoped GA102 counters confirm a compute-bound tensor-core inference workload rather than memory bandwidth saturation: **Tensor Pipe Active `65.4%`** (`64%–86%` on the four largest kernels), **VRAM Throughput `19.6%`**, **L2 Sector Hit Rate `89.8%`**, **Active Threads/Warp `31.77 / 32`**, and `0 MiB` demoted VRAM.
- **Architectural takeaway:** Because native `3440×1440` RR inference is bounded by tensor throughput on GA102 (`preset D/E/F` all measure `18.4–19.9 ms`), **upscaled RR modes (`Quality` / `Balanced` / `Performance`)** are the practical real-time targets, while **NVIDIA NRD (`RELAX` / `REBLUR`)** covers Native, EASU+RCAS, DLAA, and DLSS Super Resolution.

---

## Memory Footprint (`3440×1440`, `VK_EXT_memory_budget`, DI Baseline)

Fresh-process VRAM measurements on `Sandbox64Interior` (ReSTIR DI baseline):

| Mode | Input Res | Process VRAM (MiB) | Temporal Targets (MiB) | RR Guides (MiB) | ReSTIR Buffers (MiB) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Native** | `3440×1440` | `2,002.1` | `614.8` | `0.0` | `907.2` |
| **DLAA (`preset K`)** | `3440×1440` | `2,330.6` | `614.8` | `0.0` | `907.2` |
| **DLSS Quality (`preset K`)** | `2293×960` | `1,449.3` | `318.5` | `0.0` | `403.2` |
| **RR DLAA (`preset F`)** | `3440×1440` | `3,626.6` | `897.0` | `282.2` | `907.2` |
| **RR Quality (`preset F`)** | `2293×960` | `2,210.3` | `444.1` | `125.6` | `403.2` |
| **RR Balanced (`preset F`)** | `1995×835` | `1,946.3` | `357.3` | `95.7` | `305.1` |
| **RR Performance (`preset F`)** | `1720×720` | `1,724.1` | `284.9` | `70.6` | `226.9` |
| **RR Ultra Performance (`preset F`)** | `1147×480` | `1,404.5` | `171.6` | `31.5` | `100.9` |

Switching from `RR DLAA` back to `Native` immediately frees all `282.2 MiB` of engine RR guide images and reclaims `1,076.6 MiB` total via `slFreeResources` (leaving `547.8 MiB` of persistent Streamline runtime allocations until exit).

---

## Historical Baseline (`v0.4.0`, Force LOD 0): Phase 6 Unified ReSTIR PT Enhanced RR Performance (`3440×1440` Mailbox, NO EASU)

Retained for progression comparison against `v0.4.1` above: **100% full-resolution Wavefront Unified ReSTIR PT Enhanced** (`v0.4.0`, driver `621.14`, Force LOD 0, legacy single-pass candle composite, spatial upscaling off) with the uncorrelated 32-candidate RR input path (bypassing PT temporal/spatial reservoir reuse passes):

| Scene / Mode | Internal Res | Bounces | App / GPU FPS | GPU Frame (ms) | `PT` (ms) | `RR SDK` (ms) | `PT Pool` VRAM |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Cornell Box** — `RR Balanced` | `1995×835` | `2B` | **`90.6 / 102.9`** | `9.72` | `1.82` | `7.51` | `672.0 MiB` |
| **Cornell Box** — `RR Performance` | `1720×720` | `2B` | **`111.9 / 129.0`** | `7.75` | `1.40` | `5.79` | `507.3 MiB` |
| **Sandbox 64** — `RR Balanced` | `1995×835` | `2B` | **`76.4 / 84.0`** | `11.91` | `3.82` | `7.80` | `672.3 MiB` |
| **Two-Room 04** — `RR Balanced` | `1995×835` | `2B` | **`74.6 / 82.7`** | `12.10` | `3.90` | `8.05` | `672.3 MiB` |
| **Two-Room 04** — `RR Performance` | `1720×720` | `2B` | **`98.0 / 113.9`** | `8.78` | `2.82` | `5.59` | `507.7 MiB` |
| **Sponza 01** *(+ SSAA candles)* — `RR Quality` | `2293×960` | `2B` | `31.9 / 33.3` | `29.99` | `14.49` | `9.20` | `903.2 MiB` |
| **Sponza 01** *(+ SSAA candles)* — `RR Balanced` | `1995×835` | `2B` | **`37.6 / 39.4`** | `25.41` | `11.25` | `7.87` | `696.9 MiB` |
| **Sponza 04** *(+ SSAA candles)* — `RR Balanced` | `1995×835` | `2B` | **`41.9 / 44.5`** | `22.46` | `8.61` | `7.87` | `696.9 MiB` |
| **Sponza 01** *(+ SSAA candles)* — `RR Performance` | `1720×720` | `2B` | **`45.1 / 48.6`** | `20.60` | `8.30` | `5.99` | `532.2 MiB` |
| **Sponza 03** *(+ SSAA candles)* — `RR Performance` | `1720×720` | `2B` | **`48.3 / 52.0`** | `19.24` | `9.26` | `6.30` | `532.2 MiB` |
| **Sponza 04** *(+ SSAA candles)* — `RR Performance` | `1720×720` | `2B` | **`50.8 / 53.9`** | `18.55` | `6.66` | `6.03` | `532.2 MiB` |
| **Sponza 01 / 04** *(no candle comp.)* — `RR Perf` | `1720×720` | `2B` | **`55.4 / 60.0`** · **`67.0 / 73.9`** | `16.66` / `13.54` | `8.63` / `6.38` | `6.30` / `6.46` | `532.2 MiB` |
| **Sponza 01 / 04** *(+ SSAA candles)* — `RR Perf` | `1720×720` | `1B` | **`48.5 / 52.1`** · **`52.1 / 55.8`** | `19.19` / `17.92` | `6.41` / `5.40` | `6.24` / `6.32` | `532.2 MiB` |

Bypassing PT temporal/spatial reuse under RR saved `~2.3–3.0 ms` on Sponza and pushed all non-candle scenes to **`82.7–102.9 GPU FPS`** (`RR Balanced`) and **`109.3–129.0 GPU FPS`** (`RR Performance`). In `v0.4.0`, Sponza's legacy single-pass `3440×1440` SSAA candle composite accounted for `3.93–5.02 ms`; in `v0.4.1`, the Task 6 4-stage split flame pipeline reduces that to **`0.63–1.01 ms`** (`0.00 ms` on non-candle scenes), combining with Auto Cluster LOD and CLAS to deliver **`50.54 FPS` (`RR Balanced`)** and **`67.33 FPS` (`RR Performance`)** on Sponza Cam 01. A 3-cycle multi-scene/mode soak verified **`0.00 MiB` VRAM drift**. See [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) and the historical [Phase 6 Report](../6/task8-optimization-and-verification-report.md).
