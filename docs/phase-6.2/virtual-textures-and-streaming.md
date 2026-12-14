# Phase 6.2 Research: Virtual Textures & Out-of-Core Streaming Architecture

This document details the architectural shootout, tile/border anisotropic filtering math, path-tracing secondary-hit integration, `.vtex` container design, async DMA streaming pipeline, and temporal-stability guarantees for MaksimEngine Phase 6.2.

---

## 1. Architecture Shootout: SVT vs. Hardware Sparse Residency vs. Whole-Mip Streaming

| Engineering Criterion | **Software Virtual Texturing (SVT — Selected)** | Hardware Vulkan Sparse (`VK_IMAGE_CREATE_SPARSE_RESIDENCY_BIT`) | Whole-Mip Streaming Only |
| :--- | :--- | :--- | :--- |
| **Page / Tile Size** | **Flexible:** `128×128` logical + `8 px` border = **`144×144` physical (`20.25 KiB` BC7/BC5)** — **4× finer** spatial packing than HW sparse! | **Fixed `64 KiB`:** `256×256` texels for `BC7`/`BC5`, `128×128` for `RGBA8`. Wastes 4× cache space on sparse/glancing UVs. | Whole mip levels (`16 MiB` for 4K BC7 mip 0; `64 MiB` for 8K). Fails on 4K/8K atlases & UDIMs. |
| **Hardware `16×` Aniso & `textureGrad`** | **Supported** via `8 px` BC-aligned borders + clamped physical tile gradients (`<= 15.0` texels) + analytical `vis_barycentrics.glsl` derivatives computed **before** `fract(uv)` (zero wrap-seam spikes!). | Native hardware `16×` aniso + trilinear + `REPEAT`, zero border overhead. | Native hardware `16×` aniso + trilinear. |
| **Windows 11 / Driver Sync Behavior** | **Deterministic & zero-stall:** pure `vkCmdCopyBufferToImage` on dedicated async DMA Queue Family 1 + Timeline Semaphores. Zero kernel MMU lock storms. | **Volatile:** `vkQueueBindSparse` executes outside command buffers and triggers WDDM page-table locks (10s–100s ms CPU spikes on scattered tile updates + documented post-555 NVIDIA driver regressions). | Standard copy commands, but causes VRAM fragmentation on image reallocation. |
| **Bindless Descriptor Footprint** | **3–4 format-typed 2D-Array atlases** (`BC7_SRGB`, `BC7_UNORM`, `BC5_UNORM`, opt. `BC4`) + **1 unified BDA page table**. Scales to `10,000+` textures/UDIMs with zero descriptor pressure. | 1 sparse `VkImage` + `VkImageView` per texture in `textures[]` + per-image opaque mip-tail bind. | 1 `VkImage` + view per texture. |
| **Secondary PT Bounce Fallback** | **O(1) branchless:** `vt_pagetable_propagate.comp` pre-propagates closest resident ancestor down to the permanently resident `<= 128×128` mip tail. **Zero retry loops, zero black tiles.** | **Divergent:** `sparseTextureGradARB` returns a residency bit; on miss, divergent RT lanes must loop to coarser mips unless whole-texture `minLod` is clamped (losing partial residency). | O(1) via `minLod`, but forces entire texture to drop resolution. |
| **Cross-Vendor Portability & Phase 7 NTC Path** | **100% portable** Vulkan 1.3 across NVIDIA/AMD/Intel; Phase 7 **RTX NTC-to-BC7 on-load transcoding** writes directly into the SVT physical BC7 cache with zero shader changes. | Brittle `sparseTextureGradARB` & BC-block quirks across vendors; cannot store transcoded NTC tiles in a unified physical atlas without sparse aliasing. | Portable, but inadequate VRAM reduction for 4K/8K scenes. |

**Verdict:** Adopt **Software Virtual Texturing (SVT)** as MaksimEngine's primary Phase 6.2 architecture.

---

## 2. Tile Geometry, `16×` Anisotropic Filtering & Analytical `REPEAT` Math

### 2.1 Why `144×144` (`128` Logical + `8 px` Border) Is the Exact Sweet Spot
- **BC7/BC5 Block Alignment:** BC7 and BC5 encode `4×4` texel blocks (`16 B`/block). Both logical dimensions (`128`) and border widths (`8`) must be multiples of `4` so compressed blocks never straddle unrelated neighboring tiles in the physical atlas.
- **Exact `16×` Anisotropic Reach:** With hardware `maxAnisotropy = 16.0`, the TMU walks a major-axis filter line of length $L_{\text{major}} \le 16$ texels centered at the sample coordinate, reaching at most $\frac{1}{2} L_{\text{major}} + 0.5$ texels beyond the logical tile boundary:
  - **`4 px` border (`136×136`, `18.06 KiB`, `+12.9%`):** Clean up to `4×–8×` aniso (`maxGrad <= 7.0` texels).
  - **`8 px` border (`144×144`, `20.25 KiB`, `+26.6%`):** Cleanly supports full **`16×` anisotropic filtering** when physical tile gradients are clamped to `max(|dx_tile|, |dy_tile|) <= 15.0` texels (`7.5` half-major + `0.5` bilinear radius = `8.0 px` max reach — matching Unreal Engine's `r.VT.TileBorderSize=8`, `r.VT.MaxAnisotropy=16`).
- **Zero Wrap-Seam Derivative Artifacts on `REPEAT` Materials:**
  All 27 existing `textures[...]` call sites assume `VK_SAMPLER_ADDRESS_MODE_REPEAT` (Sponza walls/arches/curtains, procedural UVs, `±1.0` wrap-seam unwrapping). Unlike fragment shaders where `dFdx(fract(uv))` spikes across wrap seams, MaksimEngine computes **`dUVdx, dUVdy` analytically** inside `shaders/vis_barycentrics.glsl` *before* wrapping `uvWrapped = fract(uv)`! Offline `.vtex` tile baking fills outer-edge `8 px` borders by wrapping seamlessly across `[0, W)` / `[0, H)`, giving 100% seamless hardware `16×` aniso on repeating architectural surfaces.

### 2.2 Physical Atlas Packing & Primary Trilinear Lookup
- Pack `144×144` tiles into **`9216 × 9216`** 2D-Array atlas layers = **`64 × 64` (`4,096`) tiles/layer** = **`81.0 MiB`/layer** (exact power-of-2 tile-grid bit shifts, well within Vulkan's `maxImageDimension2D >= 16384`).
- Primary VisBuffer (`material_sample.glsl`) computes exact Vulkan anisotropic `lod = log2(minorAxisTexels)` (aspect clamped to `16.0`), clamps `lod = max(lod, texDesc.smoothMinLod)`, reads the unified BDA page table for `m0 = floor(lod)` (and `m1 = m0 + 1` when `frac(lod) ∈ (0.05, 0.95)` and `residentMip0 == m0`), scales `(dUVdx, dUVdy)` by `128.0 / (9216.0 * exp2(residentMip))`, clamps major-axis length to `15.0 / 9216.0`, and issues `textureGrad(physAtlas, vec3(physUV, atlasLayer), dxPhys, dyPhys)` — avoiding the `+25%` VRAM & upload cost of storing 2-mip physical atlases.

---

## 3. Path Tracing + Virtual Textures: Asymmetric Filtering & Secondary Feedback

### 3.1 Asymmetric Primary vs. Secondary Filtering (Verified 2024–2026 SOTA)
- **Why NOT raw Stochastic Texture Filtering (STF) on Primary VisBuffer:**
  While Pharr, Wronski, Salvi & Fajardo (**I3D 2024 Best Paper**, `arXiv:2407.06107`) proved STF is mathematically unbiased for non-linear BSDFs, the same authors' 2025 follow-ups (**Wronski et al., I3D 2025**, `arXiv:2504.05562`; **Akenine-Möller et al., HPG 2025**, `arXiv:2506.17770`) explicitly warn that raw single-tap STF causes **magnification aliasing, normal interpolation errors, and temporal flicker EVEN WITH SPATIOTEMPORAL DENOISERS**. Feeding STF-jittered albedo/normals into `rrDiffuseAlbedo` or `rrNormalRoughness` breaks DLSS 4.5 RR (`preset F`) and NRD demodulation!
- **Optimal Split for MaksimEngine:**
  1. **Primary VisBuffer (`deferred.comp`, `pt_wf_gbuffer.comp`, `mc_pathtrace.comp` k=0):** Exact **hardware `16×` aniso `textureGrad` + deterministic 2-mip trilinear** → razor-sharp, temporally clean DLSS-RR & NRD demodulation guides.
  2. **Secondary PT Bounces (`pt_wf_b1_shade`, `pt_wf_b2_shade`, `rt_hit_eval.glsl`, `mc_pathtrace.comp` k>=1):** **Stochastic Mip Selection (`m = floor(rayConeLod + blueNoise)`) + single-tap hardware bilinear (or stochastic single-texel STF inside the ray-cone footprint)**! Secondary bounces integrate directly into Monte Carlo radiance (never written to primary demodulation guides), making STF both more physically accurate for rough/normal-mapped BSDFs AND **2× cheaper in TMU fetches** (eliminating trilinear's second mip lookup!).

### 3.2 Zero-Miss Secondary Hits, Alpha-Cutout Protection & Unified GPU Feedback
1. **Permanent `<= 128×128` Mip-Tail Slab:** Loaded once in a single sequential read at scene startup (`~21.8 KiB`/BC7 texture = **`~43 MiB`** for 2,000 textures). Never evicted.
2. **Unified Flat BDA Page Table (`uint32_t` / virtual page):**
   - Bit packing: `physTileX` (`6b`, 0..63), `physTileY` (`6b`, 0..63), `atlasLayer` (`6b`, 0..63), `residentMip` (`4b`, 0..15), `validFlag` (`1b`), priority/flags (`9b`).
   - Size: 4K texture = `1,365` pages = `5.46 KiB` → 4,000 4K textures = **`21.8 MiB`** total!
   - **`vt_pagetable_propagate.comp` (`< 0.03 ms`):** Whenever tiles commit or evict, propagates resident parents top-down (`mipCount - 2` down to `0`) over dirty textures only so every unmapped page holds its closest resident ancestor's physical coordinates + `residentMip`. Secondary bounces resolve in **one 32-bit L2 load with zero loops**.
3. **Zero-Stall Deduplicated Atomic Feedback Hash Table:**
   - Fixed **`16,384 × uint64_t` (`128 KiB`)** hash table cleared via `vkCmdFillBuffer` each frame; key = `pack(texId:16, mip:4, tileX:10, tileY:10, priority:4)` (4–8 linear probes; drop on collision — caught next frame).
   - **Primary VisBuffer (`1/8 × 1/8` spatiotemporal subsampling via R2/Halton):** Only 1/64 pixels writes per frame (~32K writes @ 1440p; zero extra geometry pass).
   - **Secondary PT Hits (adapted from NVIDIA `vk_lod_clusters` Hit-Based Streaming):** When `residentMip > desiredMip`, emit lower-priority feedback with probability `1/64` so off-screen mirrors, walls, and bounce receivers automatically stream in their needed detail.
   - **`vt_feedback_compact.comp` (`< 0.03 ms`)** compacts non-zero requests (typically `64–1,024` unique tiles) into a host-visible ring buffer read back by the CPU with 1–2 frames of latency (**zero GPU stalls**).
4. **Alpha-Cutout Foliage Protection (`ray_visibility.glsl`):**
   - Pin foliage opacity masks (ideally in a half-memory `BC4_UNORM` pool at `10.125 KiB`/tile) at `>= 256×256` (`32 KiB`) with Castaño (2010) alpha-coverage mips + elevated LRU priority so shadow/visibility rays never disagree with primary leaf silhouettes. Emit secondary feedback inside the `rayQueryProceedEXT` candidate loop at most `1/256` on misses to avoid atomic contention in dense overlapping jungle canopies.

---

## 4. `.vtex` Container, Async Queue Family 1 DMA & Temporal Stability

### 4.1 Why Sidecar `.vtex` (Outside `engine.pak`) Instead of Loose KTX2
- Khronos KTX2 Zstd supercompression compresses **per whole mip level**, not per spatial tile (extracting one `144×144` tile from 4K mip 0 requires decompressing the entire `16 MiB` mip!).
- Storing multi-GB photogrammetry tile banks in sidecar **`.vtex`** files keeps `engine.pak` lean and supports O(1) scatter-gather reads:
  - **Header + Texture Table** (`width`, `height`, `mipCount`, `vkFormat`, `isAlphaCutout`, `mipTailOffset`, `firstTileDirIdx`)
  - **Contiguous `<= 128×128` Mip-Tail Slab** (single sequential read at scene load)
  - **`16 B` Tile Directory** (`{ uint64_t byteOffset; uint32_t compressedBytes; uint16_t flags; uint16_t checksum; }`)
  - **Independently Compressed `144×144` BC7/BC5/BC4 Tiles:** **LZ4** default (`2–4+ GB/s/core` CPU decode, `~1.3–1.8×` on BC7) or optional **Zstd L1–L3** (`~1.5–2.2×`). At steady-state budgets of `32–64` tiles/frame (`~40–160 MB/s`), 4–8 CPU workers easily saturate streaming with **zero GPU compute contention against path tracing** (no D3D12 DirectStorage interop or GPU GDeflate needed!).

### 4.2 Dedicated Async DMA Upload (RTX 3090 Queue Family 1) & LRU Eviction
- Allocate **Queue Family 1 (`VK_QUEUE_TRANSFER_BIT | VK_QUEUE_SPARSE_BINDING_BIT`, 2 queues on RTX 3090)** + dedicated `transferCommandPool`, and enable Vulkan 1.2 **`timelineSemaphore = VK_TRUE` unconditionally** in `device.cpp` (fixing `device.cpp:517`, which currently gates it behind Streamline!).
- Worker threads issue Win32 `ReadFile` (`FILE_FLAG_OVERLAPPED`) + LZ4/Zstd decode directly into a **`32–64 MiB` persistent `HOST_VISIBLE | HOST_COHERENT` Staging Ring Buffer** (zero intermediate heap copies).
- Transfer queue batches `<= 32–64` `vkCmdCopyBufferToImage` calls per frame into the `VK_SHARING_MODE_CONCURRENT` (`{Family 0, Family 1}`) physical atlases and signals `uploadTimelineValue++`.
- Render thread polls `vkGetSemaphoreCounterValue()` non-blockingly — committing tiles to the BDA page table only once `timelineValue <= completedValue`.
- **Segmented LRU + Hard In-Flight Safety:** Pin mip-tails & alpha masks; never overwrite a physical slot until unmapped from the page table AND `(currentFrame - unmapFrame) > MAX_FRAMES_IN_FLIGHT + 1` (`>= 4` frames).
- **Dynamic VRAM Auto-Sizing (`VK_EXT_memory_budget` Heap 0):** Fix `system_telemetry.cpp:250-258` so it reads **Heap 0** (`23.76 GiB` pure VRAM, excluding the `214 MiB` BAR Heap 2!), targeting `heapUsage[0] <= 0.85 * heapBudget[0]` to prevent WDDM system-RAM paging.

### 4.3 Temporal Stability (Zero DLSS-RR / NRD / ReSTIR Flashes)
1. **Hierarchical 1-Mip-Step Promotion:** Ensure parent mip `m + 1` is resident before (or alongside) `m` so surfaces never snap 4 mips in a single frame.
2. **Smooth Float `minLod` Fade Ramp:** Track `smoothMinLod = max(actualResidentMinMip, smoothMinLod - dt * 6.0f)` per virtual texture (~165 ms / 10 frames per mip step), letting primary trilinear blend new detail smoothly into `rrDiffuseAlbedo` / `rrNormalRoughness`.
3. **NEVER trigger global DLSS-RR, NRD, or ReSTIR history resets on tile arrival.**
