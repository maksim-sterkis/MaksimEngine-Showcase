# Phase 6.1 · Task 7 — Heavy `3440×1440` Release Benchmarks (All Non-Native / Non-DLAA Render Modes)

**Hardware & Build Baseline:** Windows 11, NVIDIA GeForce RTX 3090 (Driver `621.47`, Vulkan `1.4.357`, SDK `1.4.350.0`), `3440×1440` borderless output, Release (`-O3 -DNDEBUG`, MLOD v3 Sponza, final `v0.4.1` build with general `AlphaMode::Blend` WBOIT pass & Large-World bulk RT anchor fix, December 18, 2026). Every row is the median & P95 of **48** measured GPU frames after **16** warmup frames (all `14` non-Native/non-DLAA render modes × `8` scene/lighting/LOD suites × `2` RT backends = **224** benchmark jobs).

- **1.067B Large-World + Full Sponza:** `75,894` active instances, **`1,066,718,219`** (`1.067B`) opaque+masked LOD 0 source triangles (Intel New Sponza Base + Curtains + Ivy + 3D Trees + 10,000 Candles + 3 blend-only decal/translucent models routed exclusively through the WBOIT `AlphaMode::Blend` pass + 15,400+ high-poly scanned boulders + 20 km × 20 km centered terraced valley + arches + monoliths + 360° 10–11 km mountain ring), `18,100` lights (`10,000` candle point lights + `8,100` area lights).
- **Standalone Intel New Sponza (`Cam 01`):** `10,149` instances, **`32,365,549`** (`32.4M`) opaque+masked LOD 0 source triangles, all 4 addons + WBOIT `AlphaMode::Blend` decals/translucents + 10,000 candle point lights & flame proxies.

---

## 1. Large-World (`1.067B` Tris + Full Sponza) — 2-Bounce Unified ReSTIR PT (`Auto Cluster LOD`)

### A. Sponza Courtyard (Center) — Inside Sponza surrounded by 10K candles + 1.067B world outside (`drawn ≈ 2.33–2.43M` tris)

| Render Mode | Internal Res | CLAS ms (P95) | CLAS FPS | KHR ms (P95) | KHR FPS | CLAS Geo / Cull / Light / Recon+NRD / Flame (ms) | VRAM (CLAS / KHR) |
| :--- | :---: | ---: | ---: | ---: | ---: | :---: | :---: |
| **RR Quality (67%)** | `2293×960` | `28.36` (`30.39`) | **35.3** | `27.43` (`29.72`) | **36.5** | `0.42 / 2.45 / 15.86 / 8.26 / 0.89` | `4.43 / 4.35 GiB` |
| **RR Balanced (58%)** | `1995×835` | `22.72` (`23.68`) | **44.0** | `22.98` (`23.69`) | **43.5** | `0.39 / 2.43 / 12.13 / 6.59 / 0.89` | `4.09 / 4.01 GiB` |
| **RR Performance (50%)** | `1720×720` | `18.38` (`19.10`) | **54.4** | `17.23` (`18.18`) | **58.0** | `0.34 / 2.40 / 9.30 / 5.18 / 0.88` | `3.81 / 3.73 GiB` |
| **RR UltraPerf (33%)** | `1147×480` | `11.37` (`11.89`) | **88.0** | `11.39` (`11.76`) | **87.8** | `0.28 / 2.32 / 4.33 / 2.77 / 0.85` | `3.39 / 3.31 GiB` |
| **DLSS Quality + REBLUR** | `2293×960` | `30.23` (`31.21`) | **33.1** | `29.05` (`30.12`) | **34.4** | `0.42 / 2.44 / 22.05 / 3.69 / 0.88` | `4.39 / 4.31 GiB` |
| **DLSS Balanced + REBLUR** | `1995×835` | `23.75` (`25.10`) | **42.1** | `23.10` (`24.35`) | **43.3** | `0.39 / 2.43 / 16.35 / 3.13 / 0.88` | `4.07 / 4.00 GiB` |
| **DLSS Performance + REBLUR** | `1720×720` | `19.38` (`20.31`) | **51.6** | `19.88` (`20.18`) | **50.3** | `0.34 / 2.39 / 12.60 / 2.67 / 0.88` | `3.81 / 3.73 GiB` |
| **DLSS UltraPerf + REBLUR** | `1147×480` | `12.81` (`13.49`) | **78.1** | `11.93` (`12.64`) | **83.8** | `0.28 / 2.32 / 6.84 / 1.94 / 0.86` | `3.39 / 3.32 GiB` |
| **DLSS Performance + RELAX** | `1720×720` | `19.47` (`20.57`) | **51.4** | `20.28` (`20.57`) | **49.3** | `0.34 / 2.39 / 12.58 / 2.87 / 0.87` | `3.82 / 3.74 GiB` |
| **EASU+RCAS 85% + REBLUR** | `2924×1224` | `41.05` (`43.86`) | **24.4** | `41.44` (`42.89`) | **24.1** | `0.53 / 2.20 / 33.37 / 3.51 / 0.85` | `5.04 / 4.96 GiB` |
| **EASU+RCAS 75% + REBLUR** | `2580×1080` | `33.31` (`34.74`) | **30.0** | `33.74` (`34.38`) | **29.6** | `0.46 / 2.19 / 26.49 / 2.76 / 0.79` | `4.56 / 4.49 GiB` |
| **EASU+RCAS 67% + REBLUR** | `2294×960` | `27.72` (`28.96`) | **36.1** | `26.79` (`28.17`) | **37.3** | `0.41 / 2.16 / 21.89 / 2.18 / 0.66` | `4.19 / 4.11 GiB` |
| **EASU+RCAS 50% + REBLUR** | `1720×720` | `17.66` (`18.22`) | **56.6** | `16.96` (`18.06`) | **59.0** | `0.32 / 2.11 / 13.04 / 1.25 / 0.56` | `3.59 / 3.51 GiB` |
| **EASU+RCAS 67% + RELAX** | `2294×960` | `27.00` (`27.67`) | **37.0** | `27.62` (`28.86`) | **36.2** | `0.42 / 2.19 / 20.34 / 2.54 / 0.67` | `4.22 / 4.14 GiB` |

### B. Boulders & Material Plaza — Up-close scanned boulders, metal/cubes & Sponza facade (`drawn ≈ 2.38–4.73M` tris)

| Render Mode | Internal Res | CLAS ms (P95) | CLAS FPS | KHR ms (P95) | KHR FPS | CLAS Geo / Cull / Light / Recon+NRD / Flame (ms) |
| :--- | :---: | ---: | ---: | ---: | ---: | :---: |
| **RR Quality (67%)** | `2293×960` | `16.74` (`17.26`) | **59.7** | `16.44` (`17.45`) | **60.8** | `0.31 / 2.61 / 4.56 / 8.38 / 0.31` |
| **RR Balanced (58%)** | `1995×835` | `13.26` (`14.13`) | **75.4** | `14.66` (`15.58`) | **68.2** | `0.34 / 2.61 / 3.34 / 6.26 / 0.31` |
| **RR Performance (50%)** | `1720×720` | `11.65` (`12.07`) | **85.8** | `11.32` (`12.16`) | **88.4** | `0.31 / 2.55 / 2.73 / 5.19 / 0.31` |
| **RR UltraPerf (33%)** | `1147×480` | `7.38` (`8.12`) | **135.5** | `7.67` (`8.33`) | **130.4** | `0.41 / 2.45 / 1.24 / 2.72 / 0.30` |
| **DLSS Quality + REBLUR** | `2293×960` | `13.28` (`14.17`) | **75.3** | `13.96` (`14.87`) | **71.7** | `0.31 / 2.61 / 6.24 / 2.99 / 0.31` |
| **DLSS Balanced + REBLUR** | `1995×835` | `11.71` (`12.04`) | **85.4** | `11.34` (`12.10`) | **88.2** | `0.33 / 2.55 / 5.28 / 2.59 / 0.31` |
| **DLSS Performance + REBLUR** | `1720×720` | `9.37` (`10.19`) | **106.7** | `10.35` (`10.66`) | **96.6** | `0.31 / 2.52 / 3.66 / 2.25 / 0.31` |
| **DLSS UltraPerf + REBLUR** | `1147×480` | `7.78` (`7.87`) | **128.6** | `7.24` (`8.05`) | **138.1** | `0.40 / 2.43 / 2.18 / 1.73 / 0.29` |
| **DLSS Performance + RELAX** | `1720×720` | `10.30` (`10.56`) | **97.1** | `9.86` (`10.61`) | **101.4** | `0.31 / 2.51 / 3.93 / 2.48 / 0.31` |
| **EASU+RCAS 85% + REBLUR** | `2924×1224` | `15.71` (`16.59`) | **63.6** | `17.71` (`17.95`) | **56.5** | `0.29 / 2.32 / 9.63 / 2.64 / 0.30` |
| **EASU+RCAS 75% + REBLUR** | `2580×1080` | `13.71` (`14.41`) | **73.0** | `13.37` (`13.82`) | **74.8** | `0.28 / 2.28 / 8.17 / 2.28 / 0.26` |
| **EASU+RCAS 67% + REBLUR** | `2294×960` | `10.83` (`11.66`) | **92.3** | `11.99` (`12.27`) | **83.4** | `0.27 / 2.26 / 6.04 / 1.63 / 0.22` |
| **EASU+RCAS 50% + REBLUR** | `1720×720` | `7.43` (`8.18`) | **134.6** | `7.67` (`8.42`) | **130.3** | `0.27 / 2.19 / 3.51 / 0.93 / 0.16` |
| **EASU+RCAS 67% + RELAX** | `2294×960` | `11.94` (`12.39`) | **83.8** | `11.66` (`12.48`) | **85.8** | `0.27 / 2.25 / 6.55 / 2.03 / 0.22` |

### C. Valley Vista (`80 m`) — Full 10 km horizon over Sponza, arches, monoliths & 15.4K boulders (`drawn ≈ 10.49–15.29M` tris)

| Render Mode | Internal Res | CLAS ms (P95) | CLAS FPS | KHR ms (P95) | KHR FPS | CLAS Geo / Cull / Light / Recon+NRD / Flame (ms) |
| :--- | :---: | ---: | ---: | ---: | ---: | :---: |
| **RR Quality (67%)** | `2293×960` | `16.13` (`17.08`) | **62.0** | `17.77` (`18.09`) | **56.3** | `1.13 / 2.52 / 4.10 / 7.73 / 0.19` |
| **RR Balanced (58%)** | `1995×835` | `14.40` (`15.20`) | **69.5** | `14.02` (`14.53`) | **71.3** | `1.20 / 2.46 / 3.38 / 6.93 / 0.18` |
| **RR Performance (50%)** | `1720×720` | `11.38` (`12.28`) | **87.9** | `12.37` (`12.88`) | **80.8** | `1.13 / 2.43 / 2.38 / 4.90 / 0.19` |
| **RR UltraPerf (33%)** | `1147×480` | `7.90` (`8.69`) | **126.5** | `8.00` (`8.25`) | **125.0** | `1.22 / 2.31 / 1.18 / 2.70 / 0.18` |
| **DLSS Quality + REBLUR** | `2293×960` | `13.70` (`14.28`) | **73.0** | `13.61` (`14.42`) | **73.5** | `1.09 / 2.45 / 6.46 / 2.79 / 0.18` |
| **DLSS Balanced + REBLUR** | `1995×835` | `11.27` (`12.09`) | **88.8** | `12.19` (`12.52`) | **82.0** | `1.17 / 2.41 / 4.66 / 2.43 / 0.18` |
| **DLSS Performance + REBLUR** | `1720×720` | `10.41` (`10.79`) | **96.1** | `9.85` (`10.59`) | **101.5** | `1.10 / 2.37 / 3.68 / 2.15 / 0.18` |
| **DLSS UltraPerf + REBLUR** | `1147×480` | `7.58` (`8.34`) | **132.0** | `7.65` (`8.42`) | **130.8** | `1.22 / 2.30 / 1.89 / 1.68 / 0.18` |
| **DLSS Performance + RELAX** | `1720×720` | `9.94` (`10.69`) | **100.7** | `10.76` (`10.90`) | **93.0** | `1.11 / 2.39 / 3.57 / 2.32 / 0.18` |
| **EASU+RCAS 85% + REBLUR** | `2924×1224` | `16.63` (`17.01`) | **60.1** | `15.77` (`16.55`) | **63.4** | `1.00 / 2.21 / 9.90 / 2.50 / 0.17` |
| **EASU+RCAS 75% + REBLUR** | `2580×1080` | `12.86` (`13.80`) | **77.8** | `13.84` (`14.49`) | **72.2** | `1.01 / 2.20 / 7.29 / 1.76 / 0.14` |
| **EASU+RCAS 67% + REBLUR** | `2294×960` | `11.62` (`12.07`) | **86.1** | `11.18` (`11.86`) | **89.4** | `0.99 / 2.16 / 6.32 / 1.40 / 0.11` |
| **EASU+RCAS 50% + REBLUR** | `1720×720` | `7.77` (`8.53`) | **128.7** | `7.89` (`8.64`) | **126.7** | `1.03 / 2.12 / 3.41 / 0.80 / 0.07` |
| **EASU+RCAS 67% + RELAX** | `2294×960` | `11.28` (`12.09`) | **88.6** | `12.25` (`12.60`) | **81.6** | `1.01 / 2.18 / 5.84 / 1.74 / 0.11` |

---

## 2. Large-World (`1.067B` Tris + Full Sponza) — ReSTIR DI (`Auto Cluster LOD`)

| Render Mode | Courtyard CLAS ms (FPS) | Courtyard KHR ms (FPS) | Vista CLAS ms (FPS) | Vista KHR ms (FPS) |
| :--- | ---: | ---: | ---: | ---: |
| **RR Quality (67%)** | `25.13` (**39.8**) | `23.80` (**42.0**) | `18.06` (**55.4**) | `19.08` (**52.4**) |
| **RR Balanced (58%)** | `20.65` (**48.4**) | `19.81` (**50.5**) | `15.52` (**64.4**) | `15.23` (**65.7**) |
| **RR Performance (50%)** | `15.90` (**62.9**) | `16.08` (**62.2**) | `12.33` (**81.1**) | `13.35` (**74.9**) |
| **RR UltraPerf (33%)** | `9.99` (**100.1**) | `9.98` (**100.2**) | `8.63` (**115.8**) | `8.31` (**120.4**) |
| **DLSS Quality + REBLUR** | `17.43` (**57.4**) | `15.95` (**62.7**) | `9.31` (**107.5**) | `9.65` (**103.6**) |
| **DLSS Balanced + REBLUR** | `14.08` (**71.0**) | `14.58` (**68.6**) | `8.35` (**119.7**) | `9.24` (**108.2**) |
| **DLSS Performance + REBLUR** | `12.38` (**80.8**) | `11.50` (**87.0**) | `7.60` (**131.7**) | `7.85` (**127.4**) |
| **DLSS UltraPerf + REBLUR** | `8.02` (**124.6**) | `7.86` (**127.3**) | `6.51` (**153.6**) | `6.47` (**154.6**) |
| **DLSS Performance + RELAX** | `12.82` (**78.0**) | `12.65` (**79.1**) | `7.89` (**126.8**) | `8.09` (**123.7**) |
| **EASU+RCAS 85% + REBLUR** | `22.30` (**44.9**) | `21.56` (**46.4**) | `10.64` (**93.9**) | `11.23` (**89.0**) |
| **EASU+RCAS 75% + REBLUR** | `18.78` (**53.2**) | `17.19` (**58.2**) | `8.83` (**113.3**) | `8.90` (**112.4**) |
| **EASU+RCAS 67% + REBLUR** | `14.54` (**68.8**) | `14.61` (**68.4**) | `7.29` (**137.1**) | `7.74` (**129.3**) |
| **EASU+RCAS 50% + REBLUR** | `10.13` (**98.7**) | `10.04` (**99.6**) | `5.80` (**172.6**) | `6.48` (**154.3**) |
| **EASU+RCAS 67% + RELAX** | `15.54` (**64.4**) | `14.53` (**68.8**) | `8.34` (**119.8**) | `8.17` (**122.4**) |

---

## 3. Standalone Intel New Sponza (`32.4M` Opaque+Masked Tris + WBOIT, All 4 Addons + 10K Candles, Cam 01)

Auto Cluster LOD collapses drawn triangles from **`8.58–9.54M`** (Force LOD 0) down to **`2.75–2.86M`** (`-68%` to `-70%`) and cuts raster draw time from **`0.73–0.93 ms`** down to **`0.33–0.55 ms`** (`~2×` faster) while cluster compute stays **`0.16–0.21 ms`**.

| Render Mode | 2B PT Auto CLAS (FPS) | 2B PT Auto KHR (FPS) | 2B PT LOD0 CLAS (FPS) | 2B PT LOD0 KHR (FPS) | DI Auto CLAS (FPS) | DI Auto KHR (FPS) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **RR Quality (67%)** | `23.75` (**42.1**) | `23.53` (**42.5**) | `23.72` (**42.2**) | `23.86` (**41.9**) | `21.16` (**47.3**) | `22.05` (**45.4**) |
| **RR Balanced (58%)** | `19.78` (**50.5**) | `18.95` (**52.8**) | `20.62` (**48.5**) | `20.09` (**49.8**) | `18.09` (**55.3**) | `16.72` (**59.8**) |
| **RR Performance (50%)** | `14.85` (**67.3**) | `14.92` (**67.0**) | `15.13` (**66.1**) | `14.70` (**68.0**) | `13.01` (**76.9**) | `13.75` (**72.8**) |
| **RR UltraPerf (33%)** | `8.98` (**111.3**) | `8.66` (**115.5**) | `9.56` (**104.6**) | `9.04` (**110.6**) | `7.32` (**136.7**) | `7.23` (**138.3**) |
| **DLSS Quality + REBLUR** | `24.01` (**41.7**) | `22.95` (**43.6**) | `24.83` (**40.3**) | `24.45` (**40.9**) | `14.16` (**70.6**) | `12.99` (**77.0**) |
| **DLSS Balanced + REBLUR** | `20.46` (**48.9**) | `19.70` (**50.8**) | `21.17` (**47.2**) | `20.37` (**49.1**) | `10.88` (**92.0**) | `11.41` (**87.6**) |
| **DLSS Performance + REBLUR** | `16.35` (**61.2**) | `15.22` (**65.7**) | `15.95` (**62.7**) | `15.22` (**65.7**) | `8.96` (**111.6**) | `8.85` (**113.1**) |
| **DLSS UltraPerf + REBLUR** | `10.15` (**98.5**) | `9.77` (**102.3**) | `10.63` (**94.1**) | `9.94` (**100.6**) | `6.35` (**157.4**) | `5.62` (**177.9**) |
| **DLSS Performance + RELAX** | `15.51` (**64.5**) | `14.97` (**66.8**) | `16.57` (**60.4**) | `16.59` (**60.3**) | `9.96` (**100.4**) | `9.51` (**105.2**) |
| **EASU+RCAS 85% + REBLUR** | `35.57` (**28.1**) | `34.85` (**28.7**) | `36.58` (**27.3**) | `35.27` (**28.4**) | `17.91` (**55.8**) | `18.31` (**54.6**) |
| **EASU+RCAS 75% + REBLUR** | `29.79` (**33.6**) | `28.46` (**35.1**) | `30.34` (**33.0**) | `27.94` (**35.8**) | `15.97` (**62.6**) | `14.65` (**68.3**) |
| **EASU+RCAS 67% + REBLUR** | `22.95` (**43.6**) | `22.33` (**44.8**) | `24.16` (**41.4**) | `23.12` (**43.3**) | `12.57` (**79.6**) | `12.90` (**77.5**) |
| **EASU+RCAS 50% + REBLUR** | `15.35` (**65.2**) | `14.75` (**67.8**) | `15.73` (**63.6**) | `15.11` (**66.2**) | `8.18` (**122.3**) | `7.78` (**128.5**) |
| **EASU+RCAS 67% + RELAX** | `24.20` (**41.3**) | `23.27` (**43.0**) | `25.24` (**39.6**) | `22.96` (**43.6**) | `13.89` (**72.0**) | `12.74` (**78.5**) |

---

## Key Observations
1. **1.067 Billion Triangles at Interactive Ultrawide Path-Traced Framerates:** At `3440×1440`, GPU Cluster LOD collapses `1,066,718,219` opaque+masked source triangles down to `2.33–15.29M` drawn triangles (`0.27–1.23 ms` hardware mesh-shader raster) and keeps shared+dynamic CBLASes at `0.00 ms` stationary rebuild cost, hitting **`85.8–135.5 FPS`** in 2-bounce Unified ReSTIR PT (`RR Perf / UltraPerf` & `DLSS Perf + REBLUR` on Plaza/Vista) and **`131.7–172.6 FPS`** in ReSTIR DI (`DLSS Perf + REBLUR` / `EASU+RCAS 50% + REBLUR` on Vista).
2. **Cluster Compute Scaling (`75.9K` Instances, `1.83M` Auto Tiles):** On the `1.067B` world (`1,832,000+` Auto tiles across `75,894` instances), `clod_instances + clod_traverse + clod_cull_predict + clod_compact` takes **`2.09–2.69 ms`** (vs **`0.16–0.21 ms`** on `10,149`-instance Sponza), making cluster compute the primary overhead delta between `1.067B` Large-World and standalone Sponza (`~2.2 ms` difference on Courtyard).
3. **Non-RTX Path (`EASU+RCAS + NRD`):** Runs cleanly at **`56.6–134.6 FPS`** (`50%`) and **`36.1–92.3 FPS`** (`67%`) in 2-bounce PT at `3440×1440` with zero DLSS/RR dependencies (`0.25–0.31 ms` EASU+RCAS pass cost).
4. **Methodology:** Measured via the built-in `VKE_TASK7_BENCH` automated harness (`VKE_PROBE_BORDERLESS=1`, `VKE_FIXED_PRESENT_PROBE=1`) across both NVIDIA CLAS (default) and Portable KHR (`VKE_DISABLE_CLAS=1`) backends.
