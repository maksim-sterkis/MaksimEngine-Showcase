# Future Work & Known Limits

Phase 6 (**Unified ReSTIR PT Enhanced**) shipped in `v0.4.0`. The items below track the next architectural milestones (Phase 6.1, Phase 6.2, and Phase 7) and known verification limits. See the [Phase 6.1 Research Dossier](../phase-6.1/README.md) and [Phase 6.2 Research Dossier](../phase-6.2/README.md) for the full codebase audits, live RTX 3090 hardware benchmarks, SDK checks, and 2023–2026 literature surveys.

---

## Force LOD 0 Default & Dynamic LOD Temporal Stability (Phase 6.1)

**Status:** Active default (`Force LOD 0`); full resolution is planned in **[Phase 6.1](../phase-6.1/README.md)**.

- **Current behavior:** The engine starts with `Force LOD 0` active rather than automatic screen-space LOD (`0` key for Auto LOD and `1`–`6` for manual LOD inspection remain available at runtime).
- **Root cause (7 breakage cascades audited in `v0.4.0`):** Moving under `Auto LOD` currently triggers full-screen history resets (because `geometryKey` and ReSTIR `frame.geometry` hash per-instance `(lod, rtLod)` — wiping DLSS 4.5 RR, NRD, Hi-Z, ReSTIR PT/DI, and the `22 MiB` ReSTIR-PG grid while triggering CPU light-alias rebuilds), overwrites `previousModel` in `restore_previous_fast` (corrupting moving-object motion vectors), causes synchronous `vkDeviceWaitIdle` lazy BLAS hitches, lacks shadow-terminator mitigation in PT/DI, stalls Sponza tree simplification at LOD 2 (`562,736` tris) via global `SimplifyLockBorder`, and hides a `PT_NO_PREV_TLAS=1` inverse-visibility MIS bias trap if `geometryKey` is decoupled naively.
- **Planned resolution ([Cluster LOD & CLAS](../phase-6.1/cluster-lod-and-clas.md) · [Temporal Stability](../phase-6.1/temporal-stability-and-restir.md)):**
  - Build crack-free **MLOD v3** Cluster LOD DAGs with `meshoptimizer v1.3` + `demo/clusterlod.h` (replacing archived `nv_cluster_lod_builder`), `24 B` vertex compression (`-600–750 MiB` Sponza geometry+AS VRAM), alpha-coverage-preserving mipmaps, and single-queue GPU-driven 3-`RasterClass` indirect mesh draws with 2-pass conservative Hi-Z.
  - Ship a dual RT backend: **`FAST_TRACE` `VK_NV_cluster_acceleration_structure` (CLAS + CBLAS)** — empirically verified on the RTX 3090 at `-24.6%` AS VRAM, `35×` faster `61 µs`/10k-cluster cut rebuilds, and `+17.6%` faster incoherent trace — alongside a clean static DAG-level `VK_KHR_acceleration_structure` fallback on AMD/Intel/non-CLAS GPUs.
  - Fix all 7 temporal-reset cascades, enforce unjittered `<= 0.5–1.0 px` Cluster LOD with hysteresis and `rtTopologyChanged` gating (`PT_NO_PREV_TLAS` guard), add **Hanika (2021) + Chiang (2019)** dual shadow-terminator mitigation, optimize Sponza's `candle_flame_composite.comp` (`-2–3 ms`), and verify via **`VKE_LOD_STABILITY_AUDIT`** before flipping the default to **Auto Cluster LOD**.
  - *Note on Wang et al. (SIGGRAPH 2026, `ReSTIR-LoD`):* Evaluated and **dropped from Phase 6.1** (zero benefit under DLSS 4.5 RR `effectiveAblation=1`, bloats the `64 B` reservoir to `80–96 B`, struggles with tiled architectural UVs, and conflicts with zero-atomic split-temporal gather); parked as a telemetry-gated Phase 7 option.

---

## Infinite Reverse-Z, VisBuffer Precision & Large-World Scale (Phase 6.1 / Phase 7)

**Status:** Finite `0.01–1000` Reverse-Z (`D32_SFLOAT`) is the `v0.4.0` baseline; Infinite Reverse-Z & camera-relative matrix math are scheduled for **[Phase 6.1](../phase-6.1/infinite-reverse-z-and-precision.md)**, and full FP64/camera-relative floating-origin world rebasing (`10 km`–`100 km+`) is scheduled for **Phase 7**.

- **Current baseline (`0.01–1000` Reverse-Z):** `near = 0.01 m` (`1 cm`) and `far = 1000 m` (`1 km`), verified natively compatible with local NRD `v4.18.0` (MathLib `v11`) and Streamline `2.14.16` for upgrading to infinite Reverse-Z.
- **Phase 6.1 upgrades (`0.01 m` foreground to `10+ km` vistas from `<= 1 km` camera origin):**
  1. **Infinite Reverse-Z projection:** Switch to $P_{22} = 0,\; P_{32} = n$ (`near = 0.01 m` kept as default — `1 mm` default is **dropped** because it adds zero FP32 Reverse-Z precision while tightening Streamline's `minRelativeLinearDepthObjectSeparation = 40.0` 10× down to `4 cm`), supplying a finite `cameraFar` sentinel (`>= 1e5f`) to Streamline.
  2. **5-plane frustum culling:** Remove the degenerate infinite far plane in `cull.comp` (fixing a confirmed division-by-zero `NaN` at `cull.comp:96`) and `shader.task`.
  3. **Relative Hi-Z depth bias:** Replace `-1e-6` in `shader.task:131` and zero-bias in `cull.comp:140` with relative tolerance `nearest < farthest * (1.0 - relEps)` plus `clip.z > clip.w` near-plane guard.
  4. **Camera-relative ray/sky unprojection & `clipToPrevClip`:** Replace all 4 GPU `inverse(VP) - cameraPosition` cancellation sites with translation-free view-space unprojection, and switch `reconstruction_settings.hpp:67-69` to camera-centered `clipToPrevClip` (per Streamline `sl_matrix_helpers.h`).
  5. **Unified dynamic ray `tMax` & `ReSTIR-PG` scale:** Replace all `31` hardcoded `1000.0` ray limits across `13` shaders with dynamic `rayTMax` (keeping the `5` NRD sun-miss `100.0` sentinels decoupled and enforcing `rayTMax <= denoisingRange < NRD_SKY_VIEWZ`), and lift `ReSTIR-PG`'s max hash cell level above `8 m`.
  6. **Shared `vis_barycentrics.glsl` (Shifted Homogeneous Edges):** Replace perspective-divide-first barycentrics across all 4 VisBuffer decoders with Olano & Greer (1997) scale-normalized homogeneous edge equations — fixing `clip.w <= 0` near-plane straddling, removing sky-hole bugs in `mc_pathtrace.comp` and `pt_initial.comp`, and protecting exact `dUVdx/dUVdy` for Phase 6.2 Virtual Textures.
  7. **Procedural Large-World Stress Scene (`0.05 m → 10 km`):** Added in Phase 6.1 to validate >1 km Reverse-Z, Hi-Z, continuous multi-kilometer Cluster LOD, and high-instance GPU culling.
- **Phase 7 upgrade (camera-relative floating origin):** Keep authoritative world transforms in `double` (FP64) on CPU and rebase GPU `instance.model`, TLAS matrices, lights, `PtPackedSurface`, ReSTIR-PT reservoir `rcPos` origin-delta shifts, and ReSTIR-PG spatial cells into camera-relative FP32 so vertex and Wächter–Binder ray-origin precision stays sub-millimeter across `10 km`–`100 km+` full camera traversal.

---

## Phase 6.2: Virtual Textures, Out-of-Core Streaming & Intel Jungle Ruins (1-Trillion-Triangle Scene)

**Status:** Planned after Phase 6.1 · [Phase 6.2 Research Dossier](../phase-6.2/README.md)

- **Software Virtual Texturing (SVT) & Async DMA Streaming ([Architecture](../phase-6.2/virtual-textures-and-streaming.md)):** `128×128` logical + `8 px` border (`144×144` physical BC7/BC5) tiles in 3–4 `9216×9216` 2D-Array atlases + unified flat BDA page table with O(1) ancestor fallback to a permanent `<= 128×128` mip-tail slab, custom paged `.vtex` sidecar container (per-tile LZ4/Zstd), dedicated **Queue Family 1 (`TRANSFER`)** async uploads + unconditional Timeline Semaphores, asymmetric primary `16×` aniso `textureGrad` + secondary STF mip selection (I3D 2024), Heap-0 `VK_EXT_memory_budget` auto-sizing (`512 MiB` / `1 GiB` / `1.3–1.6 GiB`), and smooth float `minLod` fade ramps (zero global DLSS-RR/NRD/ReSTIR resets). Unlocks full native **4K Intel New Sponza** inside `<= 512 MiB` physical VT cache.
- **Intel Jungle Ruins (`>1T` Instanced Tris, `~9M` Instances) ([Engineering Plan](../phase-6.2/intel-jungle-ruins.md)):** Ingest Intel Content ID `844047` (`4.0 GB` `.usd`/`.blend`, `CC BY 4.0`) via Python OpenUSD importer (`tools/import_usd.py`) with `det < 0` mirrored prototype handling, offline alpha-card tightening, **two-level spatial cell culling (`16–32 m` cells) + distant merged cell proxies** keeping active raster/TLAS instances under `~50K–300K`, conditional MLOD v3 cluster-page streaming on the shared DMA/LRU engine, lightweight thin-walled diffuse foliage transmission (`0 B` reservoir bloat), and 3 tiered density presets (`Hero Temple & Clearing`, `Dense Canopy`, `Full 1-Trillion-Triangle Jungle`).
- **Pre-Requisite Scale & VFS Fixes:** Rewrite `pak_compiler.cpp` to 2-pass streaming (fixing multi-GB full-RAM OOM), add `vfs::read_range()` (`FILE_FLAG_OVERLAPPED`), eliminate per-texture `VkSampler` leaks (`maxSamplerAllocationCount = 4000`), and track Heap 0 strictly in `system_telemetry.cpp`.

---

## Phase 7: Radiance Caching (NRC & SHaRC), Open-World RT & Advanced Path Transport

**Status:** Planned after Phase 6.1 and Phase 6.2 (Virtual Textures).

- **NRC (`VK_NV_cooperative_vector`) vs. SHaRC:** Layer optional deep-bounce termination caches ($k \ge 3$) onto `v0.4.0`'s unbiased ReSTIR PT Enhanced baseline and benchmark **RTX Neural Radiance Cache (NRC)** (plus 2026 baselines such as ORCA and JCGT 2026 BVH-encoded NRC) against non-neural **SHaRC** directly against the 4096-spp MC-PT reference.
- **Open-World RT Extensions:** Optional **PTLAS (`VK_NV_partitioned_acceleration_structure`)** for `10,000+` dynamic instances, hardware-gated **Ada/Blackwell `VK_EXT_opacity_micromap` (OMM)** fast-path (HPG 2026 *Massive Dynamic Foliage*), and tetrahedral-cage animated RT (`TetCageAPI`, HPG 2026) when skeletal/wind deformation enters scope.
- **ReSTCV (*SIGGRAPH 2026*):** Evaluate Spatio-Temporal Control Variates to reduce residual chromatic variance from scalar luminance targets.
- **Forward & Multi-Layer Reservoir Splatting (*SIGGRAPH 2025 / 2026*):** Potential extension if motion blur, depth of field, multi-layer visibility targets, or telemetry-gated aggressive-LOD UV shifts (*ReSTIR-LoD*, SIGGRAPH 2026) are added.
- **Transmissive Glass, Volumetrics & Caustics:** Extend transport beyond opaque, glossy/mirror, and alpha-masked PBR surfaces to refractive dielectrics, participating media, and bidirectional caustics (*ReSTIR BDPT*, SIGGRAPH 2026).

---

## Win32 Mailbox 200 FPS Cap

**Status:** Open (low priority).

Win32 NVIDIA Mailbox presentation (`VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` + pre-present fence sync) runs with zero tearing and zero VBlank stalls in `VK_EXT_present_timing` audits, while a separate ~200 FPS ceiling observed under some Win32 Mailbox configurations remains deferred for future investigation. See [DLSS & Presentation](../rendering/dlss_integration.md#presentation-and-reflex).

---

## Clean-Machine & Multi-GPU/Driver Verification

**Status:** Open.

Automated benchmarks and validation suites run on a Windows 11 **NVIDIA GeForce RTX 3090** (`3440×1440`, driver `621.14`), complemented by a manual **RTX 5060** 4K check on `v0.3.1`. Planned coverage includes:
- Clean Windows 10/11 installations verifying self-contained runtime deployment, Native fallback messaging, and Native + NRD operation on non-RTX hardware.
- Broader GPU/driver testing across NVIDIA Turing/Ada/Blackwell, AMD RDNA, and Intel Arc, including native 4K (`3840×2160`) benchmarks.
