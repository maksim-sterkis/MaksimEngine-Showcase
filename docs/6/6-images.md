# Phase 6 Photo Collection — Unified ReSTIR PT Enhanced, Denoisers & Ground-Truth References

Visual gallery for **`v0.4.0` (Phase 6)** featuring **95 captures** across **Intel New Sponza (2022)**, **Two-Room Lighting Sandbox**, **Lighting Sandbox (3 & 64 emitters)**, **Cornell Box**, **ReSTIR-PG / NRD / RR diagnostic breakdowns**, and **4096-spp offline references**. *Inline previews use full-resolution compressed JPEGs (`q = 88`) for fast loading; click **Uncompressed PNG** beneath any image for the lossless capture.*

- **Capture Setup (Sections 1–5):** `3440×1440` on **NVIDIA GeForce RTX 3090** (Cornell Box & Two-Room 02 center-cropped `1440×1440`), Release (`-O3 -DNDEBUG`), Force LOD 0, Hi-Z ON, 100% full internal path-tracing resolution (spatial upscaling **Off**), **2-Bounce Unified ReSTIR PT Enhanced + ReSTIR-PG**, uncorrelated 32-candidate **DLSS 4.5 RR (`preset F`)**, **NVIDIA NRD (`REBLUR` / `RELAX`)**, and output-resolution adaptive `4×→16×` SSAA candle flame compositing.
- **Section 6** preserves the historical Phase 6 development progression from offline 4096-spp references through each incremental ReSTIR PT milestone. See [ReSTIR PT Enhanced](../rendering/restir_pt.md) and the [Phase 6 Benchmarks & Verification Report](task8-optimization-and-verification-report.md).

## Contents

1. [Intel New Sponza (2022) — Full Path-Traced Tour (`3440×1440`)](#1-intel-new-sponza-2022--full-path-traced-tour-34401440)
2. [Direct Illumination vs. Multi-Bounce Path Tracing (`DI` → `1B` → `2B` → `4B`)](#2-direct-illumination-vs-multi-bounce-path-tracing-di--1b--2b--4b)
3. [Denoiser & Reconstruction Shootout (`2B` ReSTIR PT Enhanced)](#3-denoiser--reconstruction-shootout-2b-restir-pt-enhanced)
4. [Controlled Test Scenes (`2B` ReSTIR PT Enhanced)](#4-controlled-test-scenes-2b-restir-pt-enhanced)
5. [Pipeline Internals, ReSTIR-PG vMF Guiding & NRD/RR Signal Visualizations](#5-pipeline-internals-restir-pg-vmf-guiding--nrdrr-signal-visualizations)
6. [Historical Phase 6 Development Progression (Tasks 2–8)](#6-historical-phase-6-development-progression-tasks-28)

---

## 1. Intel New Sponza (2022) — Full Path-Traced Tour (`3440×1440`)

**Capture settings:** RTX 3090 · **`2-Bounce` Unified ReSTIR PT Enhanced** + **ReSTIR-PG** (`131,072`-cell 4-lobe vMF) + **DLSS 4.5 Ray Reconstruction Quality** (`2293×960 → 3440×1440`, `preset F`, NO EASU) · **Force LOD 0** · `32,373,689` triangles across `10,149` instances (**Colorful Curtains**, **Ivy**, **Trees**, **Emissive Candles**) + `8,098` emissive area triangles + `10,000` candle point lights (`32×12×16` distance-aware spatial alias grid) + adaptive `4×→16×` SSAA output-resolution candle flame composite (`candle_flame_composite.comp`) + `0.53°` directional sun (2D PCG solar-cone sampling, azimuth `45°`, elevation `70°`, intensity `4.0`).

### 01 · Main Atrium (`PhysCamera001`)
![Intel New Sponza Main Atrium — 2B ReSTIR PT + DLSS 4.5 RR Quality 3440x1440](images/gallery/sponza-01-main-atrium-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-main-atrium-pt-rrq.png)</sub>

### 02 · Upper Gallery (`PhysCamera002`)
![Intel New Sponza Upper Gallery — 2B ReSTIR PT + DLSS 4.5 RR Quality 3440x1440](images/gallery/sponza-02-upper-gallery-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-02-upper-gallery-pt-rrq.png)</sub>

### 03 · Lion Relief Archway (`PhysCamera003`)
![Intel New Sponza Lion Relief Archway — 2B ReSTIR PT + DLSS 4.5 RR Quality 3440x1440](images/gallery/sponza-03-lion-archway-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-03-lion-archway-pt-rrq.png)</sub>

### 04 · Upper Colonnade / Vaulted Aisle (`PhysCamera004`)
![Intel New Sponza Upper Colonnade — 2B ReSTIR PT + DLSS 4.5 RR Quality 3440x1440](images/gallery/sponza-04-upper-colonnade-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-04-upper-colonnade-pt-rrq.png)</sub>

### 05 · Courtyard Drapes (`PhysCamera005`)
![Intel New Sponza Courtyard Drapes — 2B ReSTIR PT + DLSS 4.5 RR Quality 3440x1440](images/gallery/sponza-05-courtyard-drapes-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-05-courtyard-drapes-pt-rrq.png)</sub>

### 06 · Atrium Overview (`PhysCamera006`)
![Intel New Sponza Atrium Overview — 2B ReSTIR PT + DLSS 4.5 RR Quality 3440x1440](images/gallery/sponza-06-atrium-overview-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-06-atrium-overview-pt-rrq.png)</sub>

### 07 · Eastern Curtain Vista (Custom Viewpoint)
![Intel New Sponza Eastern Curtain Vista — 2B ReSTIR PT + DLSS 4.5 RR Quality 3440x1440](images/gallery/sponza-07-curtain-vista-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-07-curtain-vista-pt-rrq.png)</sub>

### 08 · Ground-Floor Vaulted Aisle (Custom Viewpoint)
![Intel New Sponza Ground-Floor Vaulted Aisle — 2B ReSTIR PT + DLSS 4.5 RR Quality 3440x1440](images/gallery/sponza-08-vaulted-aisle-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-08-vaulted-aisle-pt-rrq.png)</sub>

### Sponza Lighting Scenarios (`PhysCamera001`)

Isolating **pure sunlit multi-bounce GI** (Candles OFF, only the `0.53°` directional sun illuminating the floor and upper edges) vs. **nocturnal 10,000-candle GI** (Sun OFF, all 10,000 candle point lights & flame proxies ON).

#### Pure Daylight Multi-Bounce GI (Candles OFF · Sun ON · `2B` ReSTIR PT)
![Intel New Sponza Daylight Only — 2B ReSTIR PT + DLSS 4.5 RR Quality](images/gallery/sponza-01-daylight-only-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-daylight-only-pt-rrq.png)</sub>

#### Pure Nocturnal Candlelight GI (Sun OFF · 10,000 Candles ON · `2B` ReSTIR PT)
![Intel New Sponza Candlelight Only — 2B ReSTIR PT + DLSS 4.5 RR Quality](images/gallery/sponza-01-candlelight-only-pt-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-candlelight-only-pt-rrq.png)</sub>

---

## 2. Direct Illumination vs. Multi-Bounce Path Tracing (`DI` → `1B` → `2B` → `4B`)

All comparisons below use **DLSS 4.5 Ray Reconstruction Quality** (`2293×960 → 3440×1440`, `preset F`, Force LOD 0) in the same engine build, comparing **Direct Only (`ReSTIR DI`)** against **Unified ReSTIR PT Enhanced** at **`1` bounce (`Real-Time GI`)**, **`2` bounces (`Real-Time PT`, default)**, and **`4` bounces (`Accuracy`)**.

### Quick Side-by-Side GI Highlights (`Direct Only` vs. `2-Bounce ReSTIR PT`)

| Direct Only (`ReSTIR DI` — 0 Indirect Bounces) | 2-Bounce Real-Time Path Tracing (`ReSTIR PT Enhanced`) |
| :---: | :---: |
| ![Sponza Daylight Direct Only](images/gallery/sponza-01-daylight-only-di-rrq.jpg)<br><sub>**Intel New Sponza (Daylight, Candles OFF) — Direct Only:** Shaded drapes, columns, and tree collapse to pitch black outside the direct sun shaft. · [Uncompressed PNG](images/gallery/sponza-01-daylight-only-di-rrq.png)</sub> | ![Sponza Daylight 2B PT](images/gallery/sponza-01-daylight-only-pt-rrq.jpg)<br><sub>**Intel New Sponza (Daylight, Candles OFF) — 2B PT:** Indirect bounce off the sunlit stone floor illuminates the curtains, columns, and foliage. · [Uncompressed PNG](images/gallery/sponza-01-daylight-only-pt-rrq.png)</sub> |
| ![Two-Room 04 Direct Only](images/gallery/two-room-04-di-rrq.jpg)<br><sub>**Two-Room 04 — Direct Only:** Pitch-black ceiling, dark metal cube front face, and unlit courtyard doorway. · [Uncompressed PNG](images/gallery/two-room-04-di-rrq.png)</sub> | ![Two-Room 04 2B PT](images/gallery/two-room-04-pt-2b-rrq.jpg)<br><sub>**Two-Room 04 — 2B PT:** Luminous ceiling fill, soft colored indirect reflections on the metal block, and sunlit bounce through the doorway. · [Uncompressed PNG](images/gallery/two-room-04-pt-2b-rrq.png)</sub> |
| ![Cornell Box Direct Only](images/gallery/cornell-box-di-rrq.jpg)<br><sub>**Cornell Box — Direct Only:** Black ceiling and harsh unlit block shadows with zero wall color bleeding. · [Uncompressed PNG](images/gallery/cornell-box-di-rrq.png)</sub> | ![Cornell Box 2B PT](images/gallery/cornell-box-pt-2b-rrq.jpg)<br><sub>**Cornell Box — 2B PT:** Full ceiling indirect bounce, shadowed block fill, and rich red/green wall color bleeding. · [Uncompressed PNG](images/gallery/cornell-box-pt-2b-rrq.png)</sub> |

### Intel New Sponza · Daylight Atrium (Candles OFF) — Direct Only vs. 2-Bounce PT

#### Direct Only (`ReSTIR DI`, Candles OFF)
![Intel New Sponza Daylight Only Direct Only](images/gallery/sponza-01-daylight-only-di-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-daylight-only-di-rrq.png)</sub>

*(Compare with [Pure Daylight Multi-Bounce GI (`2B` PT)](#pure-daylight-multi-bounce-gi-candles-off--sun-on--2b-restir-pt) above.)*

### Intel New Sponza · Main Atrium (Full) — `DI` → `1B` → `2B` → `4B`

#### Direct Only (`ReSTIR DI`, 0 Indirect Bounces)
![Sponza 01 Direct Only RR Quality](images/gallery/sponza-01-di-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-di-rrq.png)</sub>

#### 1-Bounce Real-Time GI (`maxBounces = 1`)
![Sponza 01 1B GI RR Quality](images/gallery/sponza-01-pt-1b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-pt-1b-rrq.png)</sub>

#### 4-Bounce Accuracy (`maxBounces = 4`)
![Sponza 01 4B PT RR Quality](images/gallery/sponza-01-pt-4b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-pt-4b-rrq.png)</sub>

*(Compare with [01 · Main Atrium (`2B` Default)](#01--main-atrium-physcamera001) in Section 1.)*

### Two-Room 04 · Sun Through the Doorway — `DI` → `1B` → `2B` → `4B`

#### Direct Only (`ReSTIR DI`, 0 Indirect Bounces)
![Two-Room 04 Direct Only RR Quality](images/gallery/two-room-04-di-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-di-rrq.png)</sub>

#### 1-Bounce Real-Time GI (`maxBounces = 1`)
![Two-Room 04 1B GI RR Quality](images/gallery/two-room-04-pt-1b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-pt-1b-rrq.png)</sub>

#### 2-Bounce Real-Time PT (`maxBounces = 2`, Default)
![Two-Room 04 2B PT RR Quality](images/gallery/two-room-04-pt-2b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-pt-2b-rrq.png)</sub>

#### 4-Bounce Accuracy (`maxBounces = 4`)
![Two-Room 04 4B PT RR Quality](images/gallery/two-room-04-pt-4b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-pt-4b-rrq.png)</sub>

### Cornell Box (`1440×1440` Center Crop) — `DI` → `1B` → `2B` → `4B`

| Direct Only (`ReSTIR DI`) | 1-Bounce GI (`maxBounces = 1`) |
| :---: | :---: |
| ![Cornell Box Direct Only](images/gallery/cornell-box-di-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/cornell-box-di-rrq.png)</sub> | ![Cornell Box 1B GI](images/gallery/cornell-box-pt-1b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/cornell-box-pt-1b-rrq.png)</sub> |
| **2-Bounce Real-Time PT (`maxBounces = 2`)** | **4-Bounce Accuracy (`maxBounces = 4`)** |
| ![Cornell Box 2B PT](images/gallery/cornell-box-pt-2b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/cornell-box-pt-2b-rrq.png)</sub> | ![Cornell Box 4B PT](images/gallery/cornell-box-pt-4b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/cornell-box-pt-4b-rrq.png)</sub> |

---

## 3. Denoiser & Reconstruction Shootout (`2B` ReSTIR PT Enhanced)

Comparing **DLSS 4.5 Ray Reconstruction** (`DLAA`, `Quality`, `Balanced`, `Performance` — `preset F`, spatial upscaling off), **DLSS Quality + NVIDIA NRD (`REBLUR` / `RELAX`)**, and **Native Raw 1-spp** (denoiser Off) on `2B` Unified ReSTIR PT Enhanced.

### Intel New Sponza · Main Atrium (`PhysCamera001`)

#### DLSS 4.5 RR DLAA (`3440×1440 → 3440×1440`, Native Resolution)
![Sponza 01 2B PT DLSS 4.5 RR DLAA](images/gallery/sponza-01-pt-rr-dlaa.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-pt-rr-dlaa.png)</sub>

#### DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`)
![Sponza 01 2B PT DLSS 4.5 RR Balanced](images/gallery/sponza-01-pt-rr-bal.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-pt-rr-bal.png)</sub>

#### DLSS 4.5 RR Performance (`1720×720 → 3440×1440`)
![Sponza 01 2B PT DLSS 4.5 RR Performance](images/gallery/sponza-01-pt-rr-perf.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-pt-rr-perf.png)</sub>

#### DLSS Quality + NVIDIA NRD REBLUR (`2293×960 → 3440×1440`)
![Sponza 01 2B PT DLSS Quality + NRD REBLUR](images/gallery/sponza-01-pt-dlssq-reblur.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-pt-dlssq-reblur.png)</sub>

#### DLSS Quality + NVIDIA NRD RELAX (`2293×960 → 3440×1440`)
![Sponza 01 2B PT DLSS Quality + NRD RELAX](images/gallery/sponza-01-pt-dlssq-relax.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-pt-dlssq-relax.png)</sub>

#### Native Raw 1-spp (`3440×1440`, Denoiser Off — Pure Unified ReSTIR PT Enhanced + ReSTIR-PG)
![Sponza 01 2B PT Native Raw 1-spp](images/gallery/sponza-01-pt-raw-1spp.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-pt-raw-1spp.png)</sub>

*(Compare with [DLSS 4.5 RR Quality (`2293×960 → 3440×1440`)](#01--main-atrium-physcamera001) in Section 1.)*

### Intel New Sponza · Upper Colonnade (`PhysCamera004`)

#### DLSS Quality + NVIDIA NRD REBLUR (`2293×960 → 3440×1440`)
![Sponza 04 2B PT DLSS Quality + NRD REBLUR](images/gallery/sponza-04-pt-dlssq-reblur.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-04-pt-dlssq-reblur.png)</sub>

#### DLSS Quality + NVIDIA NRD RELAX (`2293×960 → 3440×1440`)
![Sponza 04 2B PT DLSS Quality + NRD RELAX](images/gallery/sponza-04-pt-dlssq-relax.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-04-pt-dlssq-relax.png)</sub>

*(Compare with [DLSS 4.5 RR Quality](#04--upper-colonnade--vaulted-aisle-physcamera004) in Section 1.)*

### Two-Room 04 · Sun Through the Doorway

#### DLSS 4.5 RR DLAA (`3440×1440 → 3440×1440`)
![Two-Room 04 2B PT DLSS 4.5 RR DLAA](images/gallery/two-room-04-pt-rr-dlaa.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-pt-rr-dlaa.png)</sub>

#### DLSS 4.5 RR Balanced (`1995×835 → 3440×1440`)
![Two-Room 04 2B PT DLSS 4.5 RR Balanced](images/gallery/two-room-04-pt-rr-bal.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-pt-rr-bal.png)</sub>

#### DLSS Quality + NVIDIA NRD REBLUR (`2293×960 → 3440×1440`)
![Two-Room 04 2B PT DLSS Quality + NRD REBLUR](images/gallery/two-room-04-pt-dlssq-reblur.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-pt-dlssq-reblur.png)</sub>

#### DLSS Quality + NVIDIA NRD RELAX (`2293×960 → 3440×1440`)
![Two-Room 04 2B PT DLSS Quality + NRD RELAX](images/gallery/two-room-04-pt-dlssq-relax.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-pt-dlssq-relax.png)</sub>

#### Native Raw 1-spp (`3440×1440`, Denoiser Off)
![Two-Room 04 2B PT Native Raw 1-spp](images/gallery/two-room-04-pt-raw-1spp.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-pt-raw-1spp.png)</sub>

---

## 4. Controlled Test Scenes (`2B` ReSTIR PT Enhanced)

Refreshed post-overhaul captures across all remaining controlled scenes (**Two-Room Sandbox** views 01–03, **Lighting Sandbox 64 & 3**, and **Cornell Box** NRD REBLUR & Raw 1-spp).

### Two-Room 01 · Interior Area Lights — DLSS 4.5 RR Quality (`3440×1440`, Sun Off)
![Two-Room 01 2B PT DLSS 4.5 RR Quality](images/gallery/two-room-01-pt-2b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-01-pt-2b-rrq.png)</sub>

### Two-Room 02 · Overhead Courtyard — DLSS 4.5 RR Quality (`1440×1440` Crop, Sun Off)
![Two-Room 02 2B PT DLSS 4.5 RR Quality](images/gallery/two-room-02-pt-2b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-02-pt-2b-rrq.png)</sub>

### Two-Room 03 · Sunlit Courtyard — DLSS 4.5 RR Quality (`3440×1440`, Sun On: Azimuth 75°, Elevation 23°)
![Two-Room 03 2B PT DLSS 4.5 RR Quality](images/gallery/two-room-03-pt-2b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-03-pt-2b-rrq.png)</sub>

### Lighting Sandbox (64 Emissive Lights + Rough Metal) — DLSS 4.5 RR Quality (`3440×1440`)
![Sandbox 64 2B PT DLSS 4.5 RR Quality](images/gallery/sandbox64-pt-2b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sandbox64-pt-2b-rrq.png)</sub>

### Lighting Sandbox (64 Emissive Lights + Rough Metal) — DLSS Quality + NRD REBLUR (`3440×1440`)
![Sandbox 64 2B PT DLSS Quality + NRD REBLUR](images/gallery/sandbox64-pt-2b-dlssq-reblur.jpg)<br><sub>[Uncompressed PNG](images/gallery/sandbox64-pt-2b-dlssq-reblur.png)</sub>

### Lighting Sandbox (3 Colored Emitters + Rough Metal) — DLSS 4.5 RR Quality (`3440×1440`)
![Sandbox 3 2B PT DLSS 4.5 RR Quality](images/gallery/sandbox3-pt-2b-rrq.jpg)<br><sub>[Uncompressed PNG](images/gallery/sandbox3-pt-2b-rrq.png)</sub>

### Cornell Box — DLSS Quality + NRD REBLUR vs. Native Raw 1-spp (`1440×1440` Crop)

| DLSS Quality + NVIDIA NRD REBLUR (`2293×960 → 3440×1440`) | Native Raw 1-spp (`3440×1440`, Denoiser Off) |
| :---: | :---: |
| ![Cornell Box 2B PT NRD REBLUR](images/gallery/cornell-box-pt-2b-dlssq-reblur.jpg)<br><sub>[Uncompressed PNG](images/gallery/cornell-box-pt-2b-dlssq-reblur.png)</sub> | ![Cornell Box 2B PT Raw 1-spp](images/gallery/cornell-box-pt-2b-raw-1spp.jpg)<br><sub>[Uncompressed PNG](images/gallery/cornell-box-pt-2b-raw-1spp.png)</sub> |

---

## 5. Pipeline Internals, ReSTIR-PG vMF Guiding & NRD/RR Signal Visualizations

Full-resolution (`3440×1440`) diagnostic views captured directly from the engine's F5 inspector (`temporal.debugView` and `restirPt.debugView`) showing the underlying visibility-buffer G-buffer guides, demodulated NRD REBLUR diffuse/specular channels, non-neural 4-lobe vMF **ReSTIR-PG** hash grid, and hybrid reconnection bounce classification.

### Intel New Sponza · RR Diffuse Albedo Guide (`temporal.debugView = 5`)
![Sponza 01 RR Diffuse Albedo Guide](images/gallery/sponza-01-diag-albedo.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-diag-albedo.png)</sub>

### Intel New Sponza · World Shading Normals Guide (`temporal.debugView = 7`)
![Sponza 01 World Shading Normals Guide](images/gallery/sponza-01-diag-normals.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-diag-normals.png)</sub>

### Intel New Sponza · NRD REBLUR Demodulated Denoised Diffuse (`temporal.debugView = 12`)
![Sponza 01 NRD REBLUR Denoised Diffuse](images/gallery/sponza-01-diag-nrd-denoised-diff.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-diag-nrd-denoised-diff.png)</sub>

### Intel New Sponza · NRD REBLUR Demodulated Denoised Specular (`temporal.debugView = 13`)
![Sponza 01 NRD REBLUR Denoised Specular](images/gallery/sponza-01-diag-nrd-denoised-spec.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-diag-nrd-denoised-spec.png)</sub>

### Intel New Sponza · ReSTIR-PG 4-Lobe vMF Dominant Guiding Direction (`restirPt.debugView = 7`)
World-space `131,072`-cell spatial hash grid encoding the dominant incident radiance direction `(0.5 + 0.5 * mu)` learned online with zero neural inference overhead.
![Sponza 01 ReSTIR-PG Dominant vMF Direction](images/gallery/sponza-01-diag-pt-pg-vmf.jpg)<br><sub>[Uncompressed PNG](images/gallery/sponza-01-diag-pt-pg-vmf.png)</sub>

### Two-Room 04 · ReSTIR PT Reconnection Bounce `k` Classification (`restirPt.debugView = 1`)
Yellow = direct (`k = 1`), green = 1-bounce reconnection (`k = 2`, dominating the indirectly-lit ceiling, shadowed block faces, and courtyard bounce), cyan/blue = deeper reconnections (`k >= 3`), magenta = pure specular replay (`k = 7`).
![Two-Room 04 ReSTIR PT Reconnection Bounce k](images/gallery/two-room-04-diag-pt-bounce-k.jpg)<br><sub>[Uncompressed PNG](images/gallery/two-room-04-diag-pt-bounce-k.png)</sub>

---

## 6. Historical Phase 6 Development Progression (Tasks 2–8)

Preserved milestone captures tracking the full Phase 6 R&D journey from offline 4096-spp references (**Task 2**) through temporal-only (**Task 3**), reciprocal CGNS spatial (**Task 4**), duplication-map & stagnancy decorrelation (**Task 5**), non-neural ReSTIR-PG vMF guiding (**Task 6**), and the 7-stage wavefront optimization baseline (**Task 8 Wave B8.6**).

### Task 8 — Wave B8.6 Wavefront ReSTIR PT Enhanced Baseline (`2B`, `3440×1440` Mailbox + DLSS Balanced RR, NO EASU)

Captured November 30, 2026 on **RTX 3090** (Release `-O3 -DNDEBUG`, Force LOD 0, Hi-Z ON, `maxBounces = 2`, `PG = 1`, `diCandidates = 8`, `minRoughness = 0.20`, `footprintScale = 2.0`, `decorrelRrFloor = 0.18`, `decorrelMaxProb = 0.36`, `100%` internal resolution — **NO EASU**).

> **Visual & performance highlights vs. Tasks 5–7:** Zero flat-surface RR wrinkling or movement smearing (`32.48 dB` dynamic RR DLAA, `0.000%` fireflies), instant frame-1 candle reflections in Sponza's black glass windows via `mask = 0x02` flame proxies, `0.009%–0.074%` unbiased mean error across `1B`/`2B`/`4B`, and **`3.09×–3.29×` faster PT** on 32.4M-tri Sponza (`43.7–50.2 GPU FPS` RR Balanced; **`54.5–64.3 GPU FPS`** RR Performance, NO EASU).

#### Measured Performance (`3440×1440` Mailbox, `2B`, `PG = 1`, RTX 3090 Release, NO EASU)

| Scene | Mode | Render → Output | App FPS | GPU FPS | Frame | PT Init | PT Temp | PT Spat | PT Shade+Dup | PT Total | DLSS RR | PT VRAM |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Cornell Box** | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`82.4`** | **`91.9`** | `10.88 ms` | `1.41 ms` | `0.69 ms` | `0.74 ms` | `0.29 ms` | `2.96 ms` | `7.34 ms` | `672.0 MiB` |
| **Sandbox 64** (64 lights + metal) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`73.2`** | **`80.8`** | `12.38 ms` | `1.87 ms` | `1.06 ms` | `0.59 ms` | `0.49 ms` | `4.28 ms` | `7.56 ms` | `672.3 MiB` |
| **Two-Room 01** (Interior Area Lights) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`69.0`** | **`75.4`** | `13.27 ms` | `2.25 ms` | `1.37 ms` | `0.60 ms` | `0.86 ms` | `5.11 ms` | `7.86 ms` | `672.3 MiB` |
| **Two-Room 02** (Overhead Courtyard) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`79.4`** | **`88.9`** | `11.25 ms` | `1.42 ms` | `0.66 ms` | `0.79 ms` | `0.35 ms` | `3.12 ms` | `7.44 ms` | `672.3 MiB` |
| **Two-Room 03** (Sunlit Courtyard) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`71.3`** | **`79.0`** | `12.66 ms` | `1.95 ms` | `1.12 ms` | `0.62 ms` | `0.62 ms` | `4.56 ms` | `7.69 ms` | `672.3 MiB` |
| **Two-Room 04** (Sun Through Doorway) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`70.2`** | **`77.2`** | `12.95 ms` | `2.49 ms` | `1.39 ms` | `0.60 ms` | `0.88 ms` | `5.21 ms` | `7.62 ms` | `672.3 MiB` |
| **Intel New Sponza 01** (Main Atrium) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`41.1`** | **`43.7`** | `22.87 ms` | `8.97 ms` | `3.12 ms` | `1.43 ms` | `0.99 ms` | `14.28 ms` | `6.89 ms` | `696.9 MiB` |
| **Intel New Sponza 03** (Lion Archway) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`40.9`** | **`43.5`** | `23.01 ms` | `9.84 ms` | `3.11 ms` | `1.52 ms` | `0.73 ms` | `15.20 ms` | `6.93 ms` | `696.9 MiB` |
| **Intel New Sponza 04** (Upper Colonnade) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`47.1`** | **`50.2`** | `19.91 ms` | `6.85 ms` | `2.60 ms` | `1.32 ms` | `0.72 ms` | `11.61 ms` | `7.28 ms` | `696.9 MiB` |
| **Intel New Sponza 01** (Main Atrium) | **DLSS Perf RR** | `1720×720 → 3440×1440` | **`50.7`** | **`54.5`** | `18.35 ms` | `6.47 ms` | `2.12 ms` | `1.22 ms` | `0.67 ms` | `10.61 ms` | `6.12 ms` | `532.2 MiB` |
| **Intel New Sponza 04** (Upper Colonnade) | **DLSS Perf RR** | `1720×720 → 3440×1440` | **`58.6`** | **`64.3`** | `15.54 ms` | `4.79 ms` | `1.94 ms` | `1.11 ms` | `0.56 ms` | `8.69 ms` | `6.28 ms` | `532.2 MiB` |

#### Cornell Box — Task 8 DLSS Balanced RR (`1995×835 → 3440×1440` cropped `1440×1440`, `82.4 App / 91.9 GPU FPS`)
![Cornell Box ReSTIR PT Task 8 + DLSS Balanced RR](images/cornell-box-restir-pt-t8-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-restir-pt-t8-dlss-rr.png)</sub>

#### Sandbox 64 — Task 8 DLSS Balanced RR (`3440×1440`, `73.2 App / 80.8 GPU FPS`)
![Sandbox 64 ReSTIR PT Task 8 + DLSS Balanced RR](images/sandbox64-restir-pt-t8-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sandbox64-restir-pt-t8-dlss-rr.png)</sub>

#### Two-Room 01 · Interior Area Lights — Task 8 DLSS Balanced RR (`3440×1440`, `69.0 App / 75.4 GPU FPS`)
![Two-Room 01 ReSTIR PT Task 8 + DLSS Balanced RR](images/two-room-01-restir-pt-t8-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-01-restir-pt-t8-dlss-rr.png)</sub>

#### Two-Room 02 · Overhead Courtyard — Task 8 DLSS Balanced RR (`3440×1440`, `79.4 App / 88.9 GPU FPS`)
![Two-Room 02 ReSTIR PT Task 8 + DLSS Balanced RR](images/two-room-02-restir-pt-t8-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-02-restir-pt-t8-dlss-rr.png)</sub>

#### Two-Room 03 · Sunlit Courtyard — Task 8 DLSS Balanced RR (`3440×1440`, `71.3 App / 79.0 GPU FPS`)
![Two-Room 03 ReSTIR PT Task 8 + DLSS Balanced RR](images/two-room-03-restir-pt-t8-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-03-restir-pt-t8-dlss-rr.png)</sub>

#### Two-Room 04 · Sun Through the Doorway — Task 8 DLSS Balanced RR (`3440×1440`, `70.2 App / 77.2 GPU FPS`)
![Two-Room 04 ReSTIR PT Task 8 + DLSS Balanced RR](images/two-room-04-restir-pt-t8-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-04-restir-pt-t8-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Main Atrium — Task 8 DLSS Balanced RR (`3440×1440`, `41.1 App / 43.7 GPU FPS`)
![Intel New Sponza Main Atrium ReSTIR PT Task 8 + DLSS Balanced RR](images/sponza-01-restir-pt-t8-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-01-restir-pt-t8-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Lion Relief Archway — Task 8 DLSS Balanced RR (`3440×1440`, `40.9 App / 43.5 GPU FPS`)
![Intel New Sponza Lion Archway ReSTIR PT Task 8 + DLSS Balanced RR](images/sponza-03-restir-pt-t8-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-03-restir-pt-t8-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Upper Colonnade — Task 8 DLSS Balanced RR (`3440×1440`, `47.1 App / 50.2 GPU FPS`)
![Intel New Sponza Upper Colonnade ReSTIR PT Task 8 + DLSS Balanced RR](images/sponza-04-restir-pt-t8-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-04-restir-pt-t8-dlss-rr.png)</sub>

---

### Task 6 — Non-Neural ReSTIR-PG 4-Lobe vMF Guiding (`3440×1440` + DLSS Balanced RR)

Intermediate Task 6 captures introducing the fixed `22.0 MiB` (`131,072`-cell) world-space 4-lobe vMF hash grid (`pt_pg_common.glsl`, `pt_pg_resolve.comp`) with defensive `50% BSDF + 50% vMF` MIS.

#### Cornell Box — Task 6 Raw 1-spp Native (`1440×1440` Crop) & DLSS Balanced RR
| Native Raw 1-spp | DLSS Balanced RR |
| :---: | :---: |
| ![Cornell Box ReSTIR PT Task 6 Raw 1-spp](images/cornell-box-restir-pt-t6-raw-1spp.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-restir-pt-t6-raw-1spp.png)</sub> | ![Cornell Box ReSTIR PT Task 6 + DLSS Balanced RR](images/cornell-box-restir-pt-t6-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-restir-pt-t6-dlss-rr.png)</sub> |

#### Sandbox 64 — Task 6 DLSS Balanced RR (`3440×1440`)
![Sandbox 64 ReSTIR PT Task 6 + DLSS Balanced RR](images/sandbox64-restir-pt-t6-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sandbox64-restir-pt-t6-dlss-rr.png)</sub>

#### Two-Room 01 · Interior Area Lights — Task 6 DLSS Balanced RR (`3440×1440`)
![Two-Room 01 ReSTIR PT Task 6 + DLSS Balanced RR](images/two-room-01-restir-pt-t6-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-01-restir-pt-t6-dlss-rr.png)</sub>

#### Two-Room 04 · Sun Through the Doorway — Task 6 DLSS Balanced RR (`3440×1440`)
![Two-Room 04 ReSTIR PT Task 6 + DLSS Balanced RR](images/two-room-04-restir-pt-t6-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-04-restir-pt-t6-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Main Atrium — Task 6 DLSS Balanced RR (`3440×1440`)
![Intel New Sponza Main Atrium ReSTIR PT Task 6 + DLSS Balanced RR](images/sponza-01-restir-pt-t6-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-01-restir-pt-t6-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Lion Relief Archway — Task 6 DLSS Balanced RR (`3440×1440`)
![Intel New Sponza Lion Archway ReSTIR PT Task 6 + DLSS Balanced RR](images/sponza-03-restir-pt-t6-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-03-restir-pt-t6-dlss-rr.png)</sub>

---

### Task 5 — Duplication Maps & Stagnancy-Driven Decorrelation (`3440×1440` Mailbox + DLSS Balanced RR)

Captured on **RTX 3090** (Release `-O3 -DNDEBUG`, Force LOD 0, Hi-Z ON, `maxBounces = 4`, `historyLimit = 20`, `diCandidates = 4`, `minRoughness = 0.20`, `footprintScale = 2.0`, `spatialRadius = 12`, `disoccNeighbors = 4`, `dupHistoryStrength = 2.0`, `stagnancyEmaAlpha = 0.25`, `decorrelRrFloor = 0.25`, `decorrelMaxProb = 0.70`).

> **Visual breakthrough vs. Task 4:** Compare the Task 5 captures below directly against Task 4: the red/green wall blotches on **Cornell Box** and orange/blue floor blotches on **Two-Room 04** are completely eliminated, converging smoothly to match the 4096-spp offline references in real time while maintaining `0.036–0.064%` unbiased error and `-16.6%` to `-19.3%` lower 256-frame RMSE on Two-Room 04.

#### Measured Performance (`3440×1440` Mailbox, RTX 3090 Release)

| Scene | Mode | Render → Output | App FPS | GPU FPS | Frame | PT Init | PT Temp | PT Spat | PT Dup+Shade | PT Total | DLSS RR | PT VRAM |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Cornell Box** | Native (Raw 1 spp) | `3440×1440 → 3440×1440` | `88.3` | `98.9` | `10.11 ms` | `4.44 ms` | `1.94 ms` | `2.10 ms` | `1.37 ms` | `9.91 ms` | `—` | `1474.0 MiB` |
| **Cornell Box** | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`78.0`** | **`86.8`** | `11.52 ms` | `1.66 ms` | `0.61 ms` | `0.79 ms` | `0.40 ms` | `3.47 ms` | `7.71 ms` | `495.8 MiB` |
| **Sandbox 64** (64 lights + rough metal) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`61.3`** | **`67.2`** | `14.88 ms` | `4.09 ms` | `1.19 ms` | `0.71 ms` | `0.90 ms` | `6.92 ms` | `7.60 ms` | `496.0 MiB` |
| **Two-Room 01** (Interior Area Lights) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`56.8`** | **`61.0`** | `16.40 ms` | `5.04 ms` | `1.37 ms` | `1.03 ms` | `0.98 ms` | `8.43 ms` | `7.69 ms` | `496.0 MiB` |
| **Two-Room 04** (Sun Through Doorway) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`53.1`** | **`57.3`** | `17.46 ms` | `6.20 ms` | `1.49 ms` | `1.02 ms` | `1.00 ms` | `9.63 ms` | `7.57 ms` | `496.0 MiB` |
| **Intel New Sponza 01** (32.4M tris + 10k candles) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`15.6`** | **`15.9`** | `62.95 ms` | `41.12 ms` | `6.52 ms` | `5.32 ms` | `0.87 ms` | `54.05 ms` | `7.03 ms` | `524.2 MiB` |
| **Intel New Sponza 03** (Lion Archway) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`15.5`** | **`15.8`** | `63.26 ms` | `43.04 ms` | `6.33 ms` | `4.69 ms` | `0.84 ms` | `54.97 ms` | `7.09 ms` | `524.2 MiB` |

#### Cornell Box — Task 5 Raw 1-spp Native (`88.3 FPS`) & DLSS Balanced RR (`78.0 FPS`)
| Native Raw 1-spp (`1440×1440` Crop) | DLSS Balanced RR (`1440×1440` Crop) |
| :---: | :---: |
| ![Cornell Box ReSTIR PT Task 5 Raw 1-spp Native](images/cornell-box-restir-pt-t5-raw-1spp.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-restir-pt-t5-raw-1spp.png)</sub> | ![Cornell Box ReSTIR PT Task 5 + DLSS Balanced RR](images/cornell-box-restir-pt-t5-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-restir-pt-t5-dlss-rr.png)</sub> |

#### Sandbox 64 — Task 5 DLSS Balanced RR (`3440×1440`, `61.3 FPS`)
![Sandbox 64 ReSTIR PT Task 5 + DLSS Balanced RR](images/sandbox64-restir-pt-t5-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sandbox64-restir-pt-t5-dlss-rr.png)</sub>

#### Two-Room 01 · Interior Area Lights — Task 5 DLSS Balanced RR (`3440×1440`, `56.8 FPS`)
![Two-Room 01 ReSTIR PT Task 5 + DLSS Balanced RR](images/two-room-01-restir-pt-t5-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-01-restir-pt-t5-dlss-rr.png)</sub>

#### Two-Room 04 · Sun Through the Doorway — Task 5 DLSS Balanced RR (`3440×1440`, `53.1 FPS`)
![Two-Room 04 ReSTIR PT Task 5 + DLSS Balanced RR](images/two-room-04-restir-pt-t5-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-04-restir-pt-t5-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Main Atrium — Task 5 DLSS Balanced RR (`3440×1440`, `15.6 FPS`)
![Intel New Sponza Main Atrium ReSTIR PT Task 5 + DLSS Balanced RR](images/sponza-01-restir-pt-t5-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-01-restir-pt-t5-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Lion Relief Archway — Task 5 DLSS Balanced RR (`3440×1440`, `15.5 FPS`)
![Intel New Sponza Lion Archway ReSTIR PT Task 5 + DLSS Balanced RR](images/sponza-03-restir-pt-t5-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-03-restir-pt-t5-dlss-rr.png)</sub>

---

### Task 4 — Reciprocal CGNS Spatial Reuse & Disocclusion Large-Kernel (`3440×1440` Mailbox + DLSS Balanced RR)

Captured on **RTX 3090** (Release `-O3 -DNDEBUG`, Force LOD 0, Hi-Z ON, `maxBounces = 4`, `historyLimit = 20`, `diCandidates = 4`, `minRoughness = 0.20`, `footprintScale = 2.0`, `spatialRadius = 12`, `disoccNeighbors = 4`, recursive spatial feedback ON).

> **Note on Task 4 spatial-temporal correlation (pre-Task 5):** Reciprocal CGNS spatial reuse cuts 256-frame RMSE by **35–42%** vs. temporal-only while remaining `< 0.07%` unbiased, but without Task 5's Duplication Map history cap and Stagnancy-Driven `PtInitialCache` decorrelation, recursive spatial-temporal cloning concentrates single-path red/green/orange/blue samples into localized blotches that DLSS 4.5 Ray Reconstruction interprets as surface texture (clearly visible on Cornell Box walls and Two-Room 04 floor). Compare directly against the Task 5 captures above.

#### Measured Performance (`3440×1440` Mailbox, RTX 3090 Release)

| Scene | Mode | Render → Output | App FPS | GPU FPS | Frame | PT Init | PT Temp | PT Spat | PT Shade | PT Total | DLSS RR | PT VRAM |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Cornell Box** | Native (Raw 1 spp) | `3440×1440 → 3440×1440` | `99.4` | `113.0` | `8.85 ms` | `4.50 ms` | `2.11 ms` | `1.78 ms` | `0.43 ms` | `8.65 ms` | `—` | `1436.3 MiB` |
| **Cornell Box** | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`81.2`** | **`90.5`** | `11.05 ms` | `1.59 ms` | `0.60 ms` | `0.53 ms` | `0.15 ms` | `3.09 ms` | `7.61 ms` | `483.1 MiB` |
| **Sandbox 64** (64 lights + rough metal) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`63.0`** | **`69.2`** | `14.45 ms` | `4.34 ms` | `1.14 ms` | `0.89 ms` | `0.22 ms` | `6.61 ms` | `7.55 ms` | `483.3 MiB` |
| **Two-Room 01** (Interior Area Lights) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`59.0`** | **`64.4`** | `15.53 ms` | `5.24 ms` | `1.33 ms` | `0.79 ms` | `0.24 ms` | `7.75 ms` | `7.46 ms` | `483.3 MiB` |
| **Two-Room 04** (Sun Through Doorway) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`54.8`** | **`59.4`** | `16.84 ms` | `6.51 ms` | `1.46 ms` | `0.74 ms` | `0.24 ms` | `9.15 ms` | `7.54 ms` | `483.3 MiB` |
| **Intel New Sponza 01** (32.4M tris + 10k candles) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`15.1`** | **`15.4`** | `64.96 ms` | `43.52 ms` | `6.70 ms` | `5.55 ms` | `0.35 ms` | `55.99 ms` | `7.10 ms` | `511.5 MiB` |
| **Intel New Sponza 03** (Lion Archway) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`14.9`** | **`15.1`** | `66.44 ms` | `46.36 ms` | `6.45 ms` | `5.07 ms` | `0.32 ms` | `58.19 ms` | `7.13 ms` | `511.5 MiB` |

#### Cornell Box — Task 4 Raw 1-spp Native (`99.4 FPS`) & DLSS Balanced RR (`81.2 FPS`)
| Native Raw 1-spp (`1440×1440` Crop) | DLSS Balanced RR (`1440×1440` Crop) |
| :---: | :---: |
| ![Cornell Box ReSTIR PT Task 4 Raw 1-spp Native](images/cornell-box-restir-pt-t4-raw-1spp.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-restir-pt-t4-raw-1spp.png)</sub> | ![Cornell Box ReSTIR PT Task 4 + DLSS Balanced RR](images/cornell-box-restir-pt-t4-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-restir-pt-t4-dlss-rr.png)</sub> |

#### Sandbox 64 — Task 4 DLSS Balanced RR (`3440×1440`, `63.0 FPS`)
![Sandbox 64 ReSTIR PT Task 4 + DLSS Balanced RR](images/sandbox64-restir-pt-t4-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sandbox64-restir-pt-t4-dlss-rr.png)</sub>

#### Two-Room 01 · Interior Area Lights — Task 4 DLSS Balanced RR (`3440×1440`, `59.0 FPS`)
![Two-Room 01 ReSTIR PT Task 4 + DLSS Balanced RR](images/two-room-01-restir-pt-t4-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-01-restir-pt-t4-dlss-rr.png)</sub>

#### Two-Room 04 · Sun Through the Doorway — Task 4 DLSS Balanced RR (`3440×1440`, `54.8 FPS`)
![Two-Room 04 ReSTIR PT Task 4 + DLSS Balanced RR](images/two-room-04-restir-pt-t4-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-04-restir-pt-t4-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Main Atrium — Task 4 DLSS Balanced RR (`3440×1440`, `15.1 FPS`)
![Intel New Sponza Main Atrium ReSTIR PT Task 4 + DLSS Balanced RR](images/sponza-01-restir-pt-t4-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-01-restir-pt-t4-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Lion Relief Archway — Task 4 DLSS Balanced RR (`3440×1440`, `14.9 FPS`)
![Intel New Sponza Lion Archway ReSTIR PT Task 4 + DLSS Balanced RR](images/sponza-03-restir-pt-t4-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-03-restir-pt-t4-dlss-rr.png)</sub>

---

### Task 3 — Real-Time Unified ReSTIR PT Enhanced Temporal Core (`3440×1440` Mailbox + DLSS Balanced RR)

Captured on **RTX 3090** (Release `-O3 -DNDEBUG`, Force LOD 0, Hi-Z ON, `maxBounces = 4`, `historyLimit = 20`, `diCandidates = 4`, `minRoughness = 0.20`, `footprintScale = 2.0`, `1` unified path/pixel/frame).

> **Note on Task 3 temporal-only state:** Task 3 implements temporal reuse only (no Task 4 spatial reuse or Task 5 temporal decorrelation yet). Because an individual pixel holds the same winning path across multiple frames, DLSS Ray Reconstruction can momentarily treat persistent single-path red/green/orange indirect bounces as surface detail (visible as faint speckles on flat walls in Cornell Box and floor corners in Two-Room). Tasks 4 & 5 directly eliminate this correlation.

#### Measured Performance (`3440×1440` Mailbox, RTX 3090 Release)

| Scene | Mode | Render → Output | App FPS | GPU FPS | Frame | PT Init | PT Temp | PT Shade | PT Total | DLSS RR | PT VRAM |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Cornell Box** | Native (Raw 1 spp) | `3440×1440 → 3440×1440` | `117.3` | `137.3` | `7.29 ms` | `4.52 ms` | `2.19 ms` | `0.39 ms` | `7.09 ms` | `—` | `1436.3 MiB` |
| **Cornell Box** | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`84.8`** | **`94.3`** | `10.60 ms` | `1.72 ms` | `0.79 ms` | `0.14 ms` | `2.68 ms` | `7.39 ms` | `483.1 MiB` |
| **Sandbox 64** (64 lights + rough metal) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`66.4`** | **`73.6`** | `13.59 ms` | `4.46 ms` | `1.14 ms` | `0.22 ms` | `5.82 ms` | `7.52 ms` | `483.3 MiB` |
| **Two-Room 01** (Interior Area Lights) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`62.4`** | **`67.7`** | `14.76 ms` | `5.26 ms` | `1.34 ms` | `0.25 ms` | `6.87 ms` | `7.60 ms` | `483.3 MiB` |
| **Two-Room 04** (Sun Through Doorway) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`57.6`** | **`62.4`** | `16.02 ms` | `6.43 ms` | `1.46 ms` | `0.25 ms` | `8.17 ms` | `7.55 ms` | `483.3 MiB` |
| **Intel New Sponza 01** (32.4M tris + 10k candles) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`16.4`** | **`16.7`** | `59.81 ms` | `43.69 ms` | `6.87 ms` | `0.37 ms` | `51.04 ms` | `7.08 ms` | `511.5 MiB` |
| **Intel New Sponza 03** (Lion Archway) | **DLSS Balanced RR** | `1995×835 → 3440×1440` | **`16.1`** | **`16.3`** | `61.39 ms` | `46.28 ms` | `6.68 ms` | `0.34 ms` | `53.25 ms` | `7.17 ms` | `511.5 MiB` |

#### Cornell Box — Task 3 Raw 1-spp Native (`117.3 FPS`) & DLSS Balanced RR (`84.8 FPS`)
| Native Raw 1-spp (`1440×1440` Crop) | DLSS Balanced RR (`1440×1440` Crop) |
| :---: | :---: |
| ![Cornell Box ReSTIR PT 3B Raw 1-spp Native](images/cornell-box-restir-pt-3b-raw-1spp.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-restir-pt-3b-raw-1spp.png)</sub> | ![Cornell Box ReSTIR PT 3B + DLSS Balanced RR](images/cornell-box-restir-pt-3b-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-restir-pt-3b-dlss-rr.png)</sub> |

#### Sandbox 64 (64 Emitters + Rough Metal) — Task 3 DLSS Balanced RR (`3440×1440`, `66.4 FPS`)
![Sandbox 64 ReSTIR PT 3B + DLSS Balanced RR](images/sandbox64-restir-pt-3b-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sandbox64-restir-pt-3b-dlss-rr.png)</sub>

#### Two-Room 01 · Interior Area Lights — Task 3 DLSS Balanced RR (`3440×1440`, `62.4 FPS`)
![Two-Room 01 ReSTIR PT 3B + DLSS Balanced RR](images/two-room-01-restir-pt-3b-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-01-restir-pt-3b-dlss-rr.png)</sub>

#### Two-Room 04 · Sun Through the Doorway — Task 3 DLSS Balanced RR (`3440×1440`, `57.6 FPS`)
![Two-Room 04 ReSTIR PT 3B + DLSS Balanced RR](images/two-room-04-restir-pt-3b-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/two-room-04-restir-pt-3b-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Main Atrium — Task 3 DLSS Balanced RR (`3440×1440`, `16.4 FPS`)
![Intel New Sponza Main Atrium ReSTIR PT 3B + DLSS Balanced RR](images/sponza-01-restir-pt-3b-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-01-restir-pt-3b-dlss-rr.png)</sub>

#### Intel New Sponza (2022) · Lion Relief Archway — Task 3 DLSS Balanced RR (`3440×1440`, `16.1 FPS`)
![Intel New Sponza Lion Archway ReSTIR PT 3B + DLSS Balanced RR](images/sponza-03-restir-pt-3b-dlss-rr.jpg)<br><sub>[Uncompressed PNG](images/sponza-03-restir-pt-3b-dlss-rr.png)</sub>

---

### Task 2 — 4096-spp Offline Ground-Truth Path-Traced References

All offline references use the engine's exact Smith height-correlated GGX ($G_2$) + Bounded VNDF BSDF, O(1) Vose Global + `3×3×3` Local Alias Table Next Event Estimation, Power-Heuristic MIS, Wächter & Binder (2019) ray-origin offsetting, Ray-Cone Texture LOD, `0.53°` solar-disk cone sampling, Russian Roulette (`rrStart = 2`), lossless `RGBA32F` progressive accumulation, ACES tone curve, and `2.2` display gamma with **Force LOD 0** and no denoiser or upscaling.

#### Cornell Box (`1400×1400`, 4096 spp)
Side-by-side comparison of direct illumination (`N = 0`) versus 8-bounce global illumination (`N = 8`), showing ceiling indirect bounce, shadowed block fill, and red/green wall color bleeding onto the white surfaces (`+28.1%` total luminance from indirect transport).

| Direct Only (`N = 0`, 4096 spp) | 8-Bounce Global Illumination (`N = 8`, 4096 spp) |
| :---: | :---: |
| ![Cornell Box Direct Only — 4096 spp](images/cornell-box-direct-4096spp.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-direct-4096spp.png)</sub> | ![Cornell Box 8-Bounce GI — 4096 spp](images/cornell-box-gi-n8-4096spp.jpg)<br><sub>[Uncompressed PNG](images/cornell-box-gi-n8-4096spp.png)</sub> |

#### Two-Room Lighting Sandbox (`N = 8`, 4096 spp)
Rendered at `2100×1400` and horizontally center-cropped to match the exact framing and camera settings of the Phase 5.1 direct-lighting baselines in [capture-settings.md](../5.1/capture-settings.md) (`Force LOD 0`, three static area emitters at emission intensity `1.0`, `0.53°` sun at intensity `2.5` when enabled).

##### 01 · Interior Area Lights (`1920×1400`, Sun Off)
![Two-Room 01 Interior Area Lights — N=8 4096 spp](images/two-room-01-interior-n8-4096spp.jpg)<br><sub>[Uncompressed PNG](images/two-room-01-interior-n8-4096spp.png)</sub>

##### 02 · Overhead Courtyard (`1400×1400`, Sun Off)
![Two-Room 02 Overhead Courtyard — N=8 4096 spp](images/two-room-02-overhead-n8-4096spp.jpg)<br><sub>[Uncompressed PNG](images/two-room-02-overhead-n8-4096spp.png)</sub>

##### 03 · Sunlit Courtyard (`2100×1400`, Sun On: Azimuth 75°, Elevation 23°)
![Two-Room 03 Sunlit Courtyard — N=8 4096 spp](images/two-room-03-courtyard-sun-n8-4096spp.jpg)<br><sub>[Uncompressed PNG](images/two-room-03-courtyard-sun-n8-4096spp.png)</sub>

##### 04 · Sun Through the Doorway (`2100×1400`, Sun On: Azimuth 86°, Elevation 5.5°)
![Two-Room 04 Sun Through the Doorway — N=8 4096 spp](images/two-room-04-doorway-sun-n8-4096spp.jpg)<br><sub>[Uncompressed PNG](images/two-room-04-doorway-sun-n8-4096spp.png)</sub>

#### Intel New Sponza (2022) (`1920×1080`, `N = 4`, 4096 spp)
Full **32,373,689-triangle** LOD 0 scene with all four add-ons (**Colorful Curtains**, **Ivy**, **Trees**, **Emissive Candles**), **8,098** emissive area triangles + **10,000** candle point lights (`16×8×8` spatial alias grid), and the `0.53°` directional sun (azimuth `45°`, elevation `70°`, intensity `4.0`), accumulated at TDR-safe `1` spp/frame.

##### Main Atrium (`PhysCamera001`)
![Intel New Sponza Main Atrium — N=4 4096 spp](images/sponza-01-main-atrium-n4-4096spp.jpg)<br><sub>[Uncompressed PNG](images/sponza-01-main-atrium-n4-4096spp.png)</sub>

##### Lion Relief Archway (`PhysCamera003`)
![Intel New Sponza Lion Relief Archway — N=4 4096 spp](images/sponza-03-lion-archway-n4-4096spp.jpg)<br><sub>[Uncompressed PNG](images/sponza-03-lion-archway-n4-4096spp.png)</sub>

##### Upper Colonnade / Vaulted Aisle (`PhysCamera004`)
![Intel New Sponza Upper Colonnade — N=4 4096 spp](images/sponza-04-upper-colonnade-n4-4096spp.jpg)<br><sub>[Uncompressed PNG](images/sponza-04-upper-colonnade-n4-4096spp.png)</sub>
