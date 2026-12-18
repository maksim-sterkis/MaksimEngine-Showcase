# Future Work & Known Limits

Phase 6 (**Unified ReSTIR PT Enhanced**) shipped in `v0.4.0`. The items below track the next architectural milestones (Phase 6.1, Phase 6.2, and Phase 7) and known verification limits. See the [Phase 6.1 Research Dossier](../phase-6.1/README.md) and [Phase 6.2 Research Dossier](../phase-6.2/README.md) for the full codebase audits, live RTX 3090 hardware benchmarks, SDK checks, and 2023–2026 literature surveys.

---

## Force LOD 0 Default & Dynamic LOD Temporal Stability (Phase 6.1)

**Status** · [Task 2](../phase-6.1/task-2.md) is implemented for discrete LODs. The default switch remains gated on Task 8.

- The engine starts with `Force LOD 0`. Use `0` for Auto LOD or `1`–`6` for manual inspection.
- Discrete LOD changes retain global history and previous poses. PT switches to the previous TLAS for inverse visibility when the RT cut changes. Hanika and Chiang corrections apply to PT and DI. Preparing all selectable BLASes at load time costs additional memory. The Sponza tree simplification limit and cluster transitions remain open.
- **Planned resolution ([Cluster LOD & CLAS](../phase-6.1/cluster-lod-and-clas.md) · [Temporal Stability](../phase-6.1/temporal-stability-and-restir.md)):**
  - Build crack-free **MLOD v3** Cluster LOD DAGs with `meshoptimizer v1.3` + `demo/clusterlod.h` (replacing archived `nv_cluster_lod_builder`), `24 B` vertex compression (`-600–750 MiB` Sponza geometry+AS VRAM), alpha-coverage-preserving mipmaps, and single-queue GPU-driven 3-`RasterClass` indirect mesh draws with 2-pass conservative Hi-Z.
  - Ship a dual RT backend: **`FAST_TRACE` `VK_NV_cluster_acceleration_structure` (CLAS + CBLAS)** — empirically verified on the RTX 3090 at `-24.6%` AS VRAM, `35×` faster `61 µs`/10k-cluster cut rebuilds, and `+17.6%` faster incoherent trace — alongside a clean static DAG-level `VK_KHR_acceleration_structure` fallback on AMD/Intel/non-CLAS GPUs.
  - Enforce unjittered `0.5–1.0 px` cluster selection with hysteresis, optimize Sponza candle compositing and run `VKE_LOD_STABILITY_AUDIT` before switching the default to Auto Cluster LOD.
  - *Note on Wang et al. (SIGGRAPH 2026, `ReSTIR-LoD`):* Evaluated and **dropped from Phase 6.1** (zero benefit under DLSS 4.5 RR `effectiveAblation=1`, bloats the `64 B` reservoir to `80–96 B`, struggles with tiled architectural UVs, and conflicts with zero-atomic split-temporal gather); parked as a telemetry-gated Phase 7 option.

---

## Infinite Reverse-Z, VisBuffer Precision & Large-World Scale (Phase 6.1 / Phase 7)

[Phase 6.1 Task 1](../phase-6.1/task-1.md) implements infinite Reverse-Z with a 1 cm near plane, five-plane culling, relative Hi-Z depth bias, camera-centered reprojection, scene-dependent ray limits and homogeneous VisBuffer interpolation. The previous `v0.4.0` projection clipped at 1 km.

- **Task 7 verification** will exercise the procedural scene from 5 cm to 10 km with a scripted flythrough, high instance counts, long-range occlusion and continuous cluster transitions. The precision tests in Task 1 cover the math separately.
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
