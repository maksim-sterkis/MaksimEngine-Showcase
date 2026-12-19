# Phase 6.2 — Virtual Textures, Out-of-Core Streaming & Intel Jungle Ruins (1-Trillion-Triangle Scene)

**Status:** Planned · **Predecessor:** [Phase 6.1 — Dynamic Cluster LOD, Temporal Stability & Large-World Precision](../phase-6.1/README.md) (Completed — `v0.4.1`, December 2026) · **Hardware Baseline:** Windows 11, NVIDIA GeForce RTX 3090 (`24 GB` VRAM, Driver `621.47`, Dedicated Async DMA Queue Family 1) + Portable Vulkan 1.3 Fallback (`8–16 GB` GPUs)

---

## 1. Executive Summary

Phase 6.2 breaks MaksimEngine's monolithic VRAM and flat-scene ceilings by adding **Software Virtual Texturing (SVT)**, **dedicated async DMA streaming**, **two-level spatial instance culling**, and **OpenUSD scene ingestion** — validated end-to-end by shipping **Intel Jungle Ruins** (*Intel Content ID `844047`*, **>1 trillion instanced triangles** across **~9 million instances**, `CC BY 4.0`) running under **100% full-resolution Wavefront Unified ReSTIR PT Enhanced**, **NRD `v4.18.0`**, and **DLSS 4.5 Ray Reconstruction (`preset F`)**.

### Four Core Architectural Decisions (Research- & Hardware-Verified)
1. **Software Virtual Texturing (SVT) Beats Hardware Vulkan Sparse Residency (`vkQueueBindSparse`) for Path Tracing:**
   - Uses **`128×128` logical + `8 px` BC-aligned border (`144×144` physical, `20.25 KiB` raw BC7/BC5)** tiles packed into **3–4 format-typed 2D-Array physical atlases** (`BC7_SRGB`, `BC7_UNORM`, `BC5_UNORM`, optional `BC4_UNORM` alpha masks) + **1 unified flat BDA page table** with O(1) pre-propagated fallback down to a permanently resident **`<= 128×128` mip-tail slab**.
   - **Why SVT over `VK_IMAGE_CREATE_SPARSE_RESIDENCY_BIT`:** (a) **4× finer spatial granularity** (`128×128` vs. hardware sparse's fixed `64 KiB` = `256×256` BC7 pages); (b) **zero `vkQueueBindSparse` Windows 11 WDDM page-table lock spikes** (uses pure `vkCmdCopyBufferToImage` on dedicated async DMA Queue Family 1 + Timeline Semaphores); (c) **O(1) branchless secondary-ray fallback** (no divergent `sparseTexture*ARB` miss-retry loops inside path-tracing bounces!); (d) **zero `REPEAT` derivative spikes** because `vis_barycentrics.glsl` computes analytical `dUVdx, dUVdy` *before* `fract(uv)` and `8 px` borders preserve exact **hardware 16× anisotropic filtering**; (e) **100% portable across NVIDIA/AMD/Intel Vulkan 1.3**, coexists seamlessly with Phase 6.1's centralized `material_sample.glsl` and `AlphaMode::Blend` WBOIT pass (`blend.frag`), and serves as a drop-in landing pad for **Phase 7 RTX NTC-to-BC7 on-load transcoding**.
2. **Asymmetric Primary vs. Secondary Filtering (2024–2026 SOTA):**
   - **Primary VisBuffer → DLSS 4.5 RR & NRD Guides (and WBOIT `AlphaMode::Blend`):** Exact hardware **`textureGrad` (16× aniso) + deterministic 2-mip trilinear** (`8 px` borders) — zero guide noise. (Wronski et al. I3D 2025 and Akenine-Möller et al. HPG 2025 explicitly confirm raw Stochastic Texture Filtering causes magnification aliasing and temporal flicker *even with spatiotemporal denoisers*.)
   - **Secondary PT Bounces (`pt_wf_b1/b2_shade`, `mc_pathtrace`):** **Stochastic Mip Selection (`floor(rayConeLod + blueNoise)`) + single-tap hardware bilinear / STF** (Pharr et al., I3D 2024 Best Paper) — physically unbiased for non-linear normal/roughness BSDFs and halves secondary TMU bandwidth!
   - **Zero Global History Resets on Tile Arrival:** Per-texture smooth float **`minLod` fade ramp** (`~165 ms` / 10 frames per mip) + hierarchical 1-mip-step streaming prevent DLSS-RR/NRD/ReSTIR flashes when higher-res tiles stream in.
3. **Custom Paged `.vtex` Sidecar Archive + Dedicated Async DMA Transfer Queue (Queue Family 1):**
   - Khronos KTX2 Zstd supercompression compresses **whole mip levels**, not individual tiles. Phase 6.2 compiles a sidecar **`.vtex`** container (outside `engine.pak`) with a contiguous front-loaded `<= 128×128` mip-tail slab and independently **LZ4 / Zstd-compressed `144×144` tiles**, streamed via Win32 `FILE_FLAG_OVERLAPPED` worker threads into a `32–64 MiB` staging ring and uploaded on RTX 3090's dedicated **`VK_QUEUE_TRANSFER_BIT` Family 1** with unconditional Vulkan 1.2 **Timeline Semaphores** (`0` graphics-queue stalls).
   - Also fixes `pak_compiler.cpp`'s full-RAM OOM bug (`lines 98-152`), `char path[128]` truncation, `vfs::read_range()` streaming gap, `system_telemetry.cpp`'s Heap 0 vs. Heap 2 BAR mix-up, and per-texture `VkSampler` leaks (`maxSamplerAllocationCount = 4000`).
4. **Two-Level Spatial Cell Streaming & Distant Proxies for Intel Jungle Ruins (~9M Instances / >1T Instanced Tris):**
   - Phase 6.1 (`v0.4.1`) already proved flat GPU instance pre-culling + balanced 2D tile-grid dispatch (`65429×28` = `1,832,005` Auto tiles) up to **`75,894` instances / `1.067B` opaque+masked triangles** (`85.8–87.9 FPS` 2B PT RR Performance at `3440×1440`) and closed three prerequisite engine limits (`capacity_for()` `2^23 → 2^24` clamp, `DEVICE_LOCAL` `modelTable`/`materialSSBO`, and `groupCountY` `65,535` 2D dispatch). Scaling another 120× to **~9M instances** naively with flat `InstanceGpu` (`288 B`) + `InstanceData` (`240 B`) + TLAS would still burn **`~18–20 GiB`** of VRAM/RAM and overflow `maxStorageBufferRange` (4 GiB).
   - Offline OpenUSD importer **`tools/import_usd.py`** (`pxr`/OpenUSD) preserves prototype instancing, handles `det < 0` mirrored foliage transforms, tightens alpha-card leaf polygons, bins ~9M instances into `16–32 m` spatial cells (`.instbin`), and generates coarse merged distant cell proxies — keeping active raster & TLAS instances in the **`~50K–300K`** sweet spot (directly building on `v0.4.1`'s `75.9K`-instance pipeline) across **3 tiered density presets** (`Hero Temple & Clearing`, `Dense Canopy`, and `Full 1-Trillion-Triangle Jungle`), paired with a lightweight thin-walled diffuse foliage transmission lobe (keeping `PtPackedReservoir` strictly `64 B`).

---

## 2. Research Dossier Index

| Document | Focus & Key Evidence |
| :--- | :--- |
| **[Virtual Textures & Out-of-Core Streaming Architecture](virtual-textures-and-streaming.md)** | SVT vs. Hardware Sparse vs. Whole-Mip shootout, `144×144` BC7/BC5 `16×` aniso border math, GPU deduplicated atomic feedback hash table (`1/8×1/8` primary + stochastic secondary Ray-Cone), asymmetric primary/secondary STF, `.vtex` paged container, Queue Family 1 async DMA + Timeline Semaphores, LRU + `VK_EXT_memory_budget` auto-scaling, and smooth `minLod` temporal stability. |
| **[Intel Jungle Ruins (1-Trillion-Triangle Scene) Engineering Plan](intel-jungle-ruins.md)** | Verified `Content ID 844047` dossier (~9M instances, >1T tris, `4.0 GB` `.usd`/`.blend`, `CC BY 4.0`), mandatory Day-0 `pxr.Usd` inspection gate for `[Unverified]` counts, audited engine/HW scaling limits, OpenUSD `tools/import_usd.py` pipeline, two-level spatial cell culling + distant proxies, conditional MLOD v3 cluster-page streaming, thin-walled foliage translucency, and 3 density presets. |
| **[2023–2026 VT Literature Survey & Live RTX 3090 Hardware/Codebase Audit](literature-and-hardware-audit.md)** | Citation-verified 2023–2026 literature (Pharr I3D 2024, Wronski I3D 2025, Akenine-Möller HPG 2025, Belcour HPG 2025, Disney SIGGRAPH 2025, Fujieda SIGGRAPH Asia 2026, NVIDIA RTXNTC & `vk_lod_clusters`), live RTX 3090 sparse/queue/descriptor/heap properties, and the complete 27-site `textures[...]` shader inventory. |

---

## 3. Master Architectural Triage Matrix (Phase 6.2)

| Technology / Component | Verdict | Rationale |
| :--- | :---: | :--- |
| **Software Virtual Texturing (`128+16 = 144×144` BC7/BC5 2D-Array Atlas + BDA Page Table)** | **INCLUDE** | 4× finer tiles than HW sparse (`256×256`), zero `vkQueueBindSparse` WDDM stalls, 3–4 format atlases instead of thousands of descriptors, O(1) branchless secondary-ray fallback, portable Vulkan 1.3; works across both opaque/masked PT and `v0.4.1`'s `AlphaMode::Blend` WBOIT pass via `material_sample.glsl`. |
| **Permanent Resident `<= 128×128` Mip-Tail Slab + `vt_pagetable_propagate.comp`** | **INCLUDE** | One sequential startup read (`~43 MiB` for 2,000 BC7 textures); guarantees zero black tiles and zero ray stalls across all PT bounces, WBOIT translucent surfaces, and alpha-cutout rays. |
| **Asymmetric Filtering: Primary `16×` Aniso `textureGrad` + Secondary STF Mip (`I3D 2024`)** | **INCLUDE / ADAPT** | Keeps DLSS 4.5 RR & NRD guides flicker-free while halving secondary-bounce TMU bandwidth and improving non-linear BSDF accuracy on bounces. |
| **Custom Paged `.vtex` Sidecar (Per-Tile LZ4/Zstd) + Dedicated Async Queue Family 1 DMA** | **INCLUDE** | True O(1) per-tile random access (KTX2 Zstd is whole-mip only); Win32 `FILE_FLAG_OVERLAPPED` + 4–8 CPU workers sustain 4–10+ GB/s with zero GPU compute contention vs. PT; unconditional Timeline Semaphores. |
| **Atomic Deduplicated GPU Feedback Hash Table + Disney SIGGRAPH 2025 Capped LRU** | **INCLUDE** | `1/8×1/8` primary + stochastic `1/64` secondary feedback (`< 0.03 ms` compact); `VK_EXT_memory_budget` Heap-0 auto-sizing (`512 MiB` / `1 GiB` / `1.5–2 GiB`). |
| **Smooth Float `minLod` Ramp + 1-Mip-Step Streaming (Zero Global History Resets)** | **INCLUDE** | Eliminates DLSS-RR/NRD/ReSTIR temporal flashes as fine VT mips stream in. |
| **OpenUSD Importer (`tools/import_usd.py`) + Two-Level Cell Culling + Distant Proxies** | **INCLUDE** | Ingests Intel Jungle Ruins (`.usd`/`.blend`) preserving prototype instancing, fixing `det < 0` mirrored transforms, tightening alpha cards, and bounding active TLAS to `~50K–300K` instances across 3 presets (building directly on `v0.4.1`'s `75,894`-instance / `1.067B`-tri Large-World pipeline). |
| **Thin-Walled Foliage Diffuse Transmission Lobe + Conditional MLOD v3 Cluster-Page Streaming** | **INCLUDE / CONDITIONAL** | Authentic backlit jungle canopies with `0 B` reservoir growth; activate MLOD v3 cluster-page streaming on the shared DMA/LRU engine if Day-0 `844047` inspection exceeds `~1.5–2 GiB` unique geometry (or on 8 GB GPUs). |
| **Remaining VFS / `pak_compiler` / Heap-0 / Sampler Hygiene Fixes** | **INCLUDE (P0)** | 2-pass streaming `pak_compiler` (fixes multi-GB OOM), `vfs::read_range()`, Heap-0 VRAM telemetry fix, and shared sampler enforcement (`<= 4000` cap). *(Note: `capacity_for()` `2^24` clamp, `DEVICE_LOCAL` `modelTable`/`materialSSBO`, `descriptorPool` sampler cap, and `groupCountY > 65,535` 2D dispatch were already closed in Phase 6.1 `v0.4.1`.)* |
| **Hardware Vulkan Sparse Residency (`VK_IMAGE_CREATE_SPARSE_RESIDENCY_BIT`)** | **REJECT** | WDDM `vkQueueBindSparse` lock spikes, coarse `256×256` BC7 64 KiB granularity, per-texture descriptor explosion, divergent secondary-ray `sparseTexture*ARB` miss loops, and cross-vendor quirks. |
| **Loose KTX2 Runtime Tile Streaming / Whole-Mip Streaming Alone** | **REJECT** | KTX2 Zstd compresses whole mips (reading 1 tile of 4K mip 0 decompresses 16 MiB); whole-mip streaming wastes huge VRAM on 4K/8K UDIM/atlas sheets. |
| **RTX NTC (`VK_NV_cooperative_vector`), Belcour HPG 2025, AF-NTC SIGGRAPH Asia 2026, Collaborative/Reuse STF (`I3D 2025`/`HPG 2025`)** | **DEFER → Phase 7** | Inference-on-sample adds ~0.5–1.5+ ms (worse on Ampere RTX 3090 half-rate FP32-accum Tensor path + divergent RT waves). Phase 7 can plug **NTC Inference-on-Load (transcode-to-BC7)** directly into Phase 6.2's SVT BC7 tile cache with zero shader changes! |
| **DirectStorage (D3D12 Interop) / `VK_NV_memory_decompression` / GPU GDeflate** | **DEFER → Phase 7** | Steady-state SVT bandwidth (`32–64` tiles/frame = `~40–160 MB/s`) is trivially saturated by CPU LZ4/Zstd without D3D12 interop or stealing GPU compute from path tracing. |
| **Wind-Animated Jungle Foliage + PTLAS + `TetCageAPI` + Ada/Blackwell OMM + Volumetric Mist / Refractive Water** | **DEFER → Phase 7** | Keep Phase 6.2 focused on static Virtual Textures + 1T-triangle instancing; unlock dynamic wind animation, PTLAS, OMM, NRC/SHaRC deep-canopy caching, and volumetrics/water in Phase 7. |

---

## 4. Target Phase 6.2 Pipeline Architecture

```mermaid
flowchart TD
    subgraph Offline["Offline OpenUSD & .vtex Asset Pipeline"]
        USD["Intel Jungle Ruins (.usd / .blend, Content ID 844047)"] --> Import["tools/import_usd.py (pxr): Unique Prototypes, det<0 Handling, Alpha-Card Tightening"]
        Import --> MLOD["tools/model_compiler.cpp -> MLOD v3 Prototypes (20/24/28B Verts, Page-Aligned DAGs)"]
        Import --> CellBin["Spatial Cell Manifest (.instbin, 16-32m Cells) + Merged Distant Cell Proxies + 3 Presets"]
        Import --> VTexComp["vtex_compiler -> Sidecar .vtex (Contiguous <=128x128 Mip-Tail Slab + Per-Tile LZ4/Zstd 144x144 BC7/BC5)"]
    end

    subgraph Streaming["Async Out-of-Core Streaming (Dedicated DMA Queue Family 1)"]
        VTexDisk[("Sidecar .vtex + Optional MLOD v3 Pages")] --> Workers["4-8 CPU I/O Workers (Win32 OVERLAPPED Read + LZ4/Zstd Decode -> 32-64 MiB Staging Ring)"]
        Workers --> DMA["Dedicated VK_QUEUE_TRANSFER_BIT (Family 1): vkCmdCopyBufferToImage (32-64 tiles/frame) + Timeline Semaphore"]
        DMA --> Atlases[("3-4 Physical 2D-Array Atlases (BC7_SRGB, BC7_UNORM, BC5_UNORM, opt. BC4) — Heap-0 Budget Auto-Scaled")]
        MemBudget["VK_EXT_memory_budget (Heap 0 <= 85%) + Segmented LRU (4-Frame In-Flight Pin)"] --> Workers
        MemBudget --> PTProp["vt_pagetable_propagate.comp (<0.03ms): O(1) Ancestor Fallback -> Unified BDA Page Table + Smooth minLod"]
    end

    subgraph Frame["Per-Frame Two-Level Cell Culling + Virtual-Textured Wavefront ReSTIR PT"]
        CellBin --> CellCull["Two-Level Cell Culling (1K-16K Cell AABBs -> Active 50K-300K Instances + Distant Proxies)"]
        CellCull --> CLOD["Phase 6.1 Cluster LOD DAG + 2-Pass Hi-Z + Dual RT Backend (CLAS / KHR) + WBOIT Blend Pass"]
        CLOD --> Primary["Primary VisBuffer & WBOIT (vis_barycentrics.glsl -> material_sample.glsl: HW 16x Aniso textureGrad + 2-Mip Trilinear)"]
        CLOD --> Secondary["Secondary PT Bounces & Alpha Cutout (ray_cone.glsl -> material_sample.glsl: O(1) Fallback + Stochastic Mip STF + Thin-Walled Foliage Transmission)"]
        Atlases --> Primary
        Atlases --> Secondary
        PTProp --> Primary
        PTProp --> Secondary
        Primary -->|"1/8x1/8 Subsampled"| Feedback["Atomic Deduplicated GPU Feedback Hash Table (128 KiB) -> vt_feedback_compact.comp (<0.03ms)"]
        Secondary -->|"Stochastic 1/64 Misses"| Feedback
        Feedback -->|"1-2 Frame Async Readback (Zero Stall)"| Workers
    end
```

---

## 5. Physical VT Cache VRAM Tiers (`VK_EXT_memory_budget` Heap-0 Auto-Scaled)

With `144×144` physical BC7/BC5 tiles (`20,736 B` each, packed into `9216×9216` array layers = `4,096` tiles = `81.0 MiB`/layer):

| GPU VRAM Tier | Target VT Physical Cache | Resident Physical Tiles | Recommended Jungle Ruins Preset | Notes |
| :--- | ---: | ---: | :--- | :--- |
| **8 GB GPUs** | **`~486–567 MiB`** (`6–7` layers) | `24,576–28,672` | **Hero Temple & Clearing** | Leaves headroom for PT pool (upscaled RR/NRD) + CLAS + OS budget (`<= 85%` Heap 0). |
| **12–16 GB GPUs** | **`~972–1,134 MiB`** (`12–14` layers) | `49,152–57,344` | **Dense Canopy** | Matches Intel Arc B580 `12 GB` class; comfortable 4K VT residency. |
| **24 GB RTX 3090 (Baseline)** | **`~1,296–1,620 MiB`** (`16–20` layers) | `65,536–81,920` | **Full 1-Trillion-Triangle Jungle** | E.g., `8` `BC7_SRGB` (`648 MiB`) + `4` `BC5_UNORM` (`324 MiB`) + `4` `BC7_UNORM` (`324 MiB`) + opt. `BC4` alpha pool. |

---

## 6. Ordered Phase 6.2 Implementation Plan (Tasks 1–8)

| Task | Scope | Hard Verification Gate |
| :--- | :--- | :--- |
| **Task 1 — Day-0 Jungle Ruins Inspection + Async Transfer Queue & VFS Overhaul** | Download Intel Content ID `844047` (`4.0 GB`) and run the `pxr.Usd` inspection script locking exact unique mesh/tri/texture/UDIM/mirror counts. Enable dedicated **Queue Family 1 (`TRANSFER`)** + unconditional **Timeline Semaphores** in `device.cpp`, fix `pak_compiler.cpp` full-RAM OOM (2-pass streaming + widened paths + 64 KiB alignment), add `vfs::read_range()` (`FILE_FLAG_OVERLAPPED`), fix Heap-0 `VK_EXT_memory_budget` tracking in `system_telemetry.cpp`, and eliminate per-texture `VkSampler` leaks. | Exact `844047` stats documented; `0` `graphicsQueue` upload stalls during async staging test; `0` Vulkan/SyncVal errors; `ctest` VFS/async-ring tests pass. |
| **Task 2 — Offline `.vtex` Compiler & Permanent Mip-Tail Slab** | Build `vtex_compiler` (or extend `texture_compiler.cpp`) generating `144×144` (`128+8px` wrap-padded BC7/BC5/BC4) tiles with Castaño (2010) alpha-coverage mips, contiguous front-loaded `<= 128×128` mip-tail slab, `16 B` tile directory, and independent per-tile LZ4/Zstd payloads. Recompile Intel New Sponza's `88` 4K textures at **full native 4K** (lifting `v0.3.1`'s 2K cap!) as the first VT verification dataset. | Full-4K Sponza `.vtex` loads all mip tails in one read (`< 5 MiB`); per-tile LZ4 decode verified `> 4 GB/s` on CPU workers; bit-exact wrap-border check across all tile edges. |
| **Task 3 — SVT Physical Atlases, BDA Page Table & `material_sample.glsl` Integration** | Implement `src/renderer/virtual_texture.{hpp,cpp}`: 3–4 format-typed `9216×9216` 2D-Array physical atlases (`VK_SHARING_MODE_CONCURRENT` over Family 0 & 1), unified flat BDA page table, `vt_pagetable_propagate.comp`, atomic 128 KiB feedback hash table + `vt_feedback_compact.comp`, segmented LRU with 4-frame in-flight pinning, `VK_EXT_memory_budget` Heap-0 auto-sizing, and smooth float `minLod` fade ramp. Wire SVT inside centralized `shaders/material_sample.glsl` (covering opaque/masked VisBuffer, secondary PT bounces with STF mip selection, and `v0.4.1`'s `AlphaMode::Blend` WBOIT `blend.frag` pass). | Full-4K Sponza runs in `<= 512 MiB` physical VT cache (vs. `1,856 MiB` monolithic 4K!) with `0` black tiles, `0` tile seams under `16×` aniso, clean WBOIT decal/translucent parity, `0` temporal resets on mip promotion, and `0.00 MiB` 3-cycle VRAM soak drift. |
| **Task 4 — OpenUSD Importer (`tools/import_usd.py`) & Two-Level Spatial Cell Streaming** | Build `tools/import_usd.py` (`pxr`/OpenUSD) to extract unique Jungle Ruins prototypes → MLOD v3 `.glb` (`20/24/28 B` adaptive verts) + `.vtex`, handle `det < 0` mirrored instances, tighten alpha-card leaf geometry, bin ~9M instances into `16–32 m` spatial cells (`.instbin`), and bake coarse merged distant cell proxies + 3 density manifests. Implement GPU two-level `Cell → Active Instance` culling feeding Phase 6.1's shipped `75,894`-instance Cluster LOD DAG, balanced 2D tile-grid dispatch, and dual RT backend (keeping active TLAS `~50K–300K` instances). | `import_usd.py` ingests full `844047` cleanly; `0` `det<0` winding errors; active raster & TLAS instance counts stay bounded under `300K` at any camera position with `0` Vulkan/SyncVal errors. |
| **Task 5 — Conditional MLOD v3 Cluster-Page Streaming (Shared Async DMA/LRU)** | If Task 1's `844047` audit shows unique geometry exceeds `~1.5–2 GiB` VRAM (or for 8 GB GPU compliance), plug Phase 6.1's page-aligned MLOD v3 cluster blocks + hit-based RT feedback (`vk_lod_clusters` pattern) into Task 3's exact async DMA transfer queue & LRU budget manager. | Full Jungle Ruins fits inside `8 GB` (`Hero`) and `24 GB` (`Full 1T`) VRAM budgets with `0` hitches and `0` missing-cluster holes. |
| **Task 6 — Thin-Walled Foliage Diffuse Transmission & Jungle Ruins Scene Integration** | Add lightweight two-sided thin-walled diffuse foliage transmission in `rt_hit_eval.glsl` / `pt_wf_b1/b2` + `mc_pathtrace.comp` (preserving `64 B` `PtPackedReservoir` and `< 0.1%` white-furnace conservation). Add `demo/jungle_ruins.{hpp,cpp}` with authored hero camera presets and ESC menu tiered density selector (`Hero Temple & Clearing`, `Dense Canopy`, `Full 1-Trillion-Triangle Jungle`). | `4096-spp` MC-PT reference parity (`< 1%` unbiased mean error) on backlit jungle foliage; `0` Vulkan/SyncVal errors across preset switches. |
| **Task 7 — F4/F5 VT & Streaming Diagnostics + Live Advisor Calibration** | Add F5 Virtual Texture debug views (resident mip heatmap, cache pressure/thrash view, tile border/aniso probe, feedback request rate, cell-cull & active-instance telemetry, DMA MB/s throughput, and Heap-0 budget gauge) inside `v0.4.1`'s collapsible F5 inspector and extend the capability-filtered RTX + non-RTX **Recommend... Advisor** (unlocked in Phase 6.1 Task 7) to cover Jungle Ruins presets & VT cache budgets. | All new F5 views verified cleanly with zero SyncVal hazards; Advisor produces strictly monotonic `Quality → Balanced → Fastest` recommendations on both RTX and non-RTX GPUs in Jungle Ruins. |
| **Task 8 — Full `3440×1440` Benchmarks, Temporal Stability & Quality Verification** | Benchmark full-4K Sponza (SVT vs. monolithic 2K/4K parity) and Intel Jungle Ruins (`Hero`, `Dense`, `Full 1T`) across DLSS 4.5 RR (`Balanced`/`Performance`), NRD (`REBLUR`/`RELAX`), and 4096-spp MC-PT reference. Verify zero VT-induced DLSS-RR/NRD history resets, `< 0.5 ms` total SVT overhead on primary+secondary shading, `0` tile misses, `0.00 MiB` soak drift, `ctest`, and `spirv-val`. | Full `3440×1440` benchmark report + gallery captures in `docs/phase-6.2/` passing all stability, unbiasedness, and VRAM gates. |
