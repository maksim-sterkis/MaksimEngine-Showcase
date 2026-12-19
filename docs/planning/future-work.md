# Future Work & Known Limits

Phase 6.1 (**Auto Cluster LOD, Dual CLAS/KHR RT, Infinite Reverse-Z, WBOIT & 1.067B-Triangle Large-World**) shipped in **`v0.4.1`** (December 18, 2026). The items below track the next architectural milestones (**Phase 6.2** and **Phase 7**) and open verification limits. See the [Phase 6.1 Task 8 Report](../phase-6.1/task-8.md) for the closed Phase 6.1 deliverables and the [Phase 6.2 Research Dossier](../phase-6.2/README.md) for the Virtual Texture and Intel Jungle Ruins architecture.

---

## Dynamic Cluster LOD & Optional Phase 7 `ReSTIR-LoD` Splatting

**Status:** **Core Phase 6.1 shipped in `v0.4.1`** ([Task 8 Audit](../phase-6.1/task-8.md)) · Optional UV scatter-splatting parked for Phase 7.

- `v0.4.1` shipped crack-free **MLOD v3** Cluster LOD DAGs (`meshoptimizer v1.3` + `clusterlod.h`), adaptive `20/24/28 B` vertex compression (`-624.41 MiB` Sponza `withTlas` VRAM), Castaño alpha-coverage mipmaps, GPU-driven 3-`RasterClass` indirect draws + 4-mip `hiz_fast.comp`, dual `FAST_TRACE` NVIDIA CLAS + Portable static finest-cut DAG `VK_KHR` RT (`100%` bit-exact LOD 0 parity), 7-cascade Auto-LOD temporal stability + `rtTopologyChanged` inverse-visibility guarding, Hanika+Chiang dual shadow-terminator mitigation, **`25/25`** `VKE_LOD_STABILITY_AUDIT` passes, and **`Auto Cluster LOD`** as the shipping default.
- **Optional Phase 7 follow-up (Wang et al., SIGGRAPH 2026, `ReSTIR-LoD`):** UV-space scatter splatting was intentionally excluded from Phase 6.1 (zero benefit under DLSS 4.5 RR `effectiveAblation=1`, bloats the `64 B` reservoir to `80–96 B`, struggles with tiled architectural UVs, and conflicts with zero-atomic split-temporal gather). It remains parked as a telemetry-gated Phase 7 option only if ultra-aggressive sub-detail LOD cuts are later introduced.

---

## Large-World Scale & Floating-Origin Precision (Phase 7)

**Status:** **Infinite Reverse-Z & `10 km` Large-World shipped in `v0.4.1`** ([Large-World Benchmarks](../phase-6.1/task-7-benchmarks.md) · [Task 8](../phase-6.1/task-8.md)) · Full `10–100 km+` floating-origin camera traversal planned for Phase 7.

- `v0.4.1` shipped Infinite Reverse-Z (`near = 0.01 m`), 5-plane frustum culling, relative Hi-Z bias, translation-free view-space unprojection, camera-centered `clipToPrevClip`, dynamic scene-derived `rayTMax`, shared shifted-homogeneous `vis_barycentrics.glsl`, lifted `ReSTIR-PG` hash levels, and the verified **1.067-billion-triangle** (`75,894`-instance, `18,100`-light) `10 km` Large-World + embedded Sponza scene.
- **Phase 7 upgrade (camera-relative floating origin):** Keep authoritative world transforms in `double` (FP64) on CPU and rebase GPU `instance.model`, TLAS matrices, lights, `PtPackedSurface`, ReSTIR-PT reservoir `rcPos` origin-delta shifts, and ReSTIR-PG spatial cells into camera-relative FP32 so vertex and Wächter–Binder ray-origin precision stays sub-millimeter across `10 km`–`100 km+` full camera traversal.

---

## Phase 6.2: Virtual Textures, Out-of-Core Streaming & Intel Jungle Ruins (1-Trillion-Triangle Scene)

**Status:** Planned *(Immediate Next Milestone)* · [Phase 6.2 Research Dossier](../phase-6.2/README.md)

- **Software Virtual Texturing (SVT) & Async DMA Streaming ([Architecture](../phase-6.2/virtual-textures-and-streaming.md)):** `128×128` logical + `8 px` border (`144×144` physical BC7/BC5) tiles in 3–4 `9216×9216` 2D-Array atlases + unified flat BDA page table with O(1) ancestor fallback to a permanent `<= 128×128` mip-tail slab, custom paged `.vtex` sidecar container (per-tile LZ4/Zstd), dedicated **Queue Family 1 (`TRANSFER`)** async uploads + unconditional Timeline Semaphores, asymmetric primary `16×` aniso `textureGrad` + secondary STF mip selection (I3D 2024), Heap-0 `VK_EXT_memory_budget` auto-sizing (`512 MiB` / `1 GiB` / `1.3–1.6 GiB`), and smooth float `minLod` fade ramps (zero global DLSS-RR/NRD/ReSTIR resets). Unlocks full native **4K Intel New Sponza** inside `<= 512 MiB` physical VT cache.
- **Intel Jungle Ruins (`>1T` Instanced Tris, `~9M` Instances) ([Engineering Plan](../phase-6.2/intel-jungle-ruins.md)):** Ingest Intel Content ID `844047` (`4.0 GB` `.usd`/`.blend`, `CC BY 4.0`) via Python OpenUSD importer (`tools/import_usd.py`) with `det < 0` mirrored prototype handling, offline alpha-card tightening, **two-level spatial cell culling (`16–32 m` cells) + distant merged cell proxies** keeping active raster/TLAS instances under `~50K–300K`, conditional MLOD v3 cluster-page streaming on the shared DMA/LRU engine, lightweight thin-walled diffuse foliage transmission (`0 B` reservoir bloat), and 3 tiered density presets (`Hero Temple & Clearing`, `Dense Canopy`, `Full 1-Trillion-Triangle Jungle`).
- **Pre-Requisite Scale & VFS Fixes:** Rewrite `pak_compiler.cpp` to 2-pass streaming (fixing multi-GB full-RAM OOM), add `vfs::read_range()` (`FILE_FLAG_OVERLAPPED`), eliminate per-texture `VkSampler` leaks (`maxSamplerAllocationCount = 4000`), and track Heap 0 strictly in `system_telemetry.cpp`.

---

## Phase 7: Radiance Caching (NRC & SHaRC), Open-World RT & Advanced Path Transport

**Status:** Planned after Phase 6.2 (Virtual Textures & Intel Jungle Ruins).

- **NRC (`VK_NV_cooperative_vector`) vs. SHaRC:** Layer optional deep-bounce termination caches ($k \ge 3$) onto `v0.4.1`'s unbiased ReSTIR PT Enhanced baseline and benchmark **RTX Neural Radiance Cache (NRC)** (plus 2026 baselines such as ORCA and JCGT 2026 BVH-encoded NRC) against non-neural **SHaRC** directly against the 4096-spp MC-PT reference.
- **Open-World RT Extensions:** Optional **PTLAS (`VK_NV_partitioned_acceleration_structure`)** for `10,000+` dynamic instances, hardware-gated **Ada/Blackwell `VK_EXT_opacity_micromap` (OMM)** fast-path (HPG 2026 *Massive Dynamic Foliage*), and tetrahedral-cage animated RT (`TetCageAPI`, HPG 2026) when skeletal/wind deformation enters scope.
- **ReSTCV (*SIGGRAPH 2026*):** Evaluate Spatio-Temporal Control Variates to reduce residual chromatic variance from scalar luminance targets.
- **Forward & Multi-Layer Reservoir Splatting (*SIGGRAPH 2025 / 2026*):** Potential extension if motion blur, depth of field, multi-layer visibility targets, or telemetry-gated aggressive-LOD UV shifts (*ReSTIR-LoD*, SIGGRAPH 2026) are added.
- **Transmissive Glass, Volumetrics & Caustics:** General `AlphaMode::Blend` decals and free-standing translucents shipped via mesh-shader WBOIT (`blend_pass`) in `v0.4.1`; Phase 7 extends path-traced transport to physically refractive dielectrics (water/glass), participating media, and bidirectional caustics (*ReSTIR BDPT*, SIGGRAPH 2026).

---

## Win32 Mailbox 200 FPS Cap

**Status:** Open (low priority).

Win32 NVIDIA Mailbox presentation (`VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` + pre-present fence sync) runs with zero tearing and zero VBlank stalls in `VK_EXT_present_timing` audits, while a separate ~200 FPS ceiling observed under some Win32 Mailbox configurations remains deferred for future investigation. See [DLSS & Presentation](../rendering/dlss_integration.md#presentation-reflex--live-settings-advisor).

---

## Clean-Machine & Multi-GPU/Driver Verification

**Status:** Open.

Automated benchmarks and validation suites run on a Windows 11 **NVIDIA GeForce RTX 3090** (`3440×1440`, Driver `621.47`, Vulkan `1.4.357`, SDK `1.4.350.0`), complemented by a manual **RTX 5060** 4K check on `v0.3.1` and local Portable KHR fallback verification via `VKE_DISABLE_CLAS=1`. Planned coverage includes:
- Clean Windows 10/11 installations verifying self-contained runtime deployment, Native fallback messaging, and Native + EASU/RCAS + NRD operation (including the non-RTX live Settings Advisor) on non-RTX hardware.
- Broader native GPU/driver testing across NVIDIA Turing/Ada/Blackwell, AMD RDNA, and Intel Arc — verifying the Portable Vulkan 1.3 static finest-cut DAG `VK_KHR` backend natively on non-NVIDIA hardware and collecting native 4K (`3840×2160`) benchmarks.
