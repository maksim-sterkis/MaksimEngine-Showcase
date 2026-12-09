# Ray Reconstruction Performance & Memory Analysis

Measured RTX 3090 (`3440×1440`, driver `621.14`, Streamline `2.14.16` / NGX `310.9.16`, Release `-O3 -DNDEBUG`) GPU timing, NVIDIA Nsight Graphics counter analysis, and VRAM footprint for **DLSS 4.5 Ray Reconstruction (`preset F`)** across ReSTIR DI and Phase 6 **Unified ReSTIR PT Enhanced**.

---

## Native vs. Upscaled RR Cost & Nsight Analysis (`3440×1440`)

Measured on `Sandbox64Interior` (ReSTIR DI, 600-frame Release medians) comparing native-resolution RR DLAA against Model K DLAA and upscaled RR modes:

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
- **Architectural takeaway:** Because native `3440×1440` RR inference is bounded by tensor throughput on GA102 (`preset D/E/F` all measure `18.4–19.9 ms`), **upscaled RR modes (`Quality` / `Balanced` / `Performance`)** are the practical real-time targets, while **NVIDIA NRD (`RELAX` / `REBLUR`)** covers Native, DLAA, and DLSS Super Resolution.

---

## Memory Footprint (`3440×1440`, `VK_EXT_memory_budget`)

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

## Phase 6: Unified ReSTIR PT Enhanced RR Performance (`v0.4.0`, `3440×1440` Mailbox, NO EASU)

With **100% full-resolution Wavefront Unified ReSTIR PT Enhanced** (`v0.4.0`, Force LOD 0, spatial upscaling off) and the uncorrelated 32-candidate RR input path (bypassing PT temporal/spatial reservoir reuse passes):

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

Bypassing PT temporal/spatial reuse under RR saves `~2.3–3.0 ms` on Sponza and pushes all non-candle scenes to **`82.7–102.9 GPU FPS`** (`RR Balanced`) and **`109.3–129.0 GPU FPS`** (`RR Performance`). Fixed NGX `dlssRrMs` (`~6.0–7.9 ms`) and Sponza's `3440×1440` adaptive `4×→16×` SSAA candle composite (`3.93–5.02 ms`, `0.00 ms` on non-candle scenes) form the remaining frame budget. A 3-cycle multi-scene/mode soak verified **`0.00 MiB` VRAM drift**. See [Phase 6 Benchmarks & Verification](../6/task8-optimization-and-verification-report.md).
