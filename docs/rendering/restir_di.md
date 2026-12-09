# ReSTIR DI: Direct Lighting and Shadows

MaksimEngine's **ReSTIR DI** pipeline (`Direct Only` mode) computes direct illumination and ray-traced shadows from emissive triangle lights, punctual candle lights, and the `0.53°` directional sun. Introduced in Phase 5 (`v0.3.0`) and hardened through Phases 5.1 and 6 (`v0.4.0`), it remains fully intact alongside [Unified ReSTIR PT Enhanced](restir_pt.md) as a mutually exclusive lighting mode (`0 MiB` reservoir overlap) for baseline comparisons and high-FPS direct-lighting workloads.

---

## Architecture & Coexistence with ReSTIR PT

- **Shared Lighting Infrastructure:** Both ReSTIR DI and ReSTIR PT share the **48-byte packed primary surface cache** (`DiPackedSurface`), the **Smith height-correlated GGX ($G_2$) + Bounded VNDF** BSDF, the O(1) Vose Global + `32×12×16` Local Alias Tables, Bit-21 identity TLAS flags, Sponza's `115` LOD-5 wax + `115` LOD-2 `mask = 0x02` flame proxy BLASes, and the output-resolution `candle_flame_composite.comp` SSAA pass (skipping local-grid point-light RIS on smooth mirrors and dark glass so all 30 Sponza windows reflect candles uniformly).
- **Mutually Exclusive Memory Pools:** Switching between `Direct Only (ReSTIR DI)` and `ReSTIR PT Enhanced` in `Settings → Lighting & Upscaling` releases the inactive reservoir pool completely (`0 MiB` overlap; `0.00 MiB` drift across 3-cycle VRAM soak).
- **32-Byte Reservoirs & 48-Byte Surfaces:** Each internal pixel uses two 48B surface snapshots and three 32B reservoir slots (`192 B/px` total; `~169 MiB` at `1280×720` and `~907 MiB` at `3440×1440` Native), preserving full FP32 coordinates, targets, and weights with octahedral normals and exact surface/material IDs.

---

## Sampling, Reuse & Denoiser Policies

Following [Bitterli et al. (SIGGRAPH 2020)](https://research.nvidia.com/labs/rtr/publication/bitterli2020spatiotemporal/) and [NVIDIA RTXDI bias guidance](https://github.com/NVIDIA-RTX/RTXDI/blob/main/Doc/NoiseAndBias.md) (implemented natively in GLSL/C++ with no external RTXDI runtime):

1. **Initial RIS & Emission Payload Caching:** Emitter templates cache immutable material emission and global texture indices into world-light records so candidate evaluation avoids dependent material-table lookups. Default Basic mode draws `4` initial candidates (`32` under DLSS 4.5 RR with Bitterli initial visibility reuse).
2. **Temporal Reuse & Dual TLAS Snapshots:** Current/previous light mapping matches stable `(entity, model, surface, triangle, material)` keys so moving lights and area/intensity changes reweight smoothly without resetting history. Two frame-owned TLAS snapshots preserve actual prior-frame geometry for source-frame validation.
3. **Spatial Reuse & Final Shading:** Stable pixels use a register-lean scalar spatial kernel (`restir_spatial_one.comp` for dense scenes), while disoccluded pixels test up to `8` proposals. Final shading traces fresh shadow rays (`Basic` uses unoccluded source targets; `Ray-traced` reference policy evaluates full source visibility). Final spatial reservoirs feed next-frame history by default, with a temporal-only history toggle retained in `F5`.
4. **Denoiser-Aware Policies (`v0.4.0`):**
   - **DLSS 4.5 RR (`preset F`):** Bypasses temporal/spatial reservoir reuse and boosts initial DI RIS to `32` candidates with Bitterli visibility reuse so neural accumulation receives clean uncorrelated inputs (`0.02%` boiling on `3440×1440` Sponza).
   - **NVIDIA NRD (`RELAX` / `REBLUR`):** Uses unjittered deterministic temporal reprojection, `denoisedHistCap = 8`, `denseNeighbors = 3`, and independent 2D PCG solar-disk sampling (`0.01%` boiling and `0` fireflies on `DLSS Q + REBLUR`).

---

## Controls & Diagnostics

- **Settings → Lighting & Upscaling:** Persists `Direct Only (ReSTIR DI)` vs. `ReSTIR PT Enhanced` in `settings.ini`.
- **F5 Inspector:** Switches between `Conventional MC`, `ReSTIR DI`, and the independent unjittered `4096-spp` reference, exposes candidate/radius/history/correction controls, and provides diagnostic views (selected lights, effective `M`, normalized weights, visibility-ray counts, reuse acceptance).

---

## Verified Performance & Accuracy (RTX 3090, `3440×1440`)

- **Sustained `3440×1440` Mailbox Benchmarks (`Sandbox64Interior`, 30 runs / 226,201 frames):** Averaged **`174.3–174.5 FPS` DLAA** (`4.82 ms` GPU), **`250.9–251.1 FPS` DLSS Quality** (`3.07 ms` GPU), and **`267.4–268.3 FPS` Native** (`2.85 ms` GPU); **Boulder** exceeded **`320 FPS` DLAA**.
- **Equal-GPU-Cost Audit (`ReSTIR4` vs. `MC8` across 16 trajectories × 256 frames):** `ReSTIR4` (`2.68 ms` lighting) achieved **37.2% lower raw RGB MSE** and **77.9% lower raw luminance MSE** in 64-emitter `Sandbox64Interior`, and **42.3% lower raw luminance MSE** in `Sandbox64Exterior`.
- **Intel New Sponza (`3440×1440`, 32.4M tris + 10k candle lights, Force LOD 0):** **`78.4 GPU FPS`** (`68.9` wall Mailbox / `72.9` Immediate) on `RR Balanced`, **`99.9 GPU FPS`** on `RR Performance`, **`94.3 GPU FPS`** on `DLSS Quality + NRD RELAX`, and **`96.2 GPU FPS`** on `DLSS Quality + NRD REBLUR`. See [Intel New Sponza](../5.1/new-sponza.md) and [Cornell Box](../5.1/cornell-box.md).
