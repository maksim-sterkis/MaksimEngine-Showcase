# Phase 6.2 Research: 2023–2026 VT Literature Survey & Live RTX 3090 Hardware/Codebase Audit

All external citations below were verified directly against primary sources, and all hardware/codebase facts were captured live from this machine's **NVIDIA GeForce RTX 3090 (Driver `621.47`, Vulkan `1.4.357`, SDK `1.4.350.0`)** and the `v0.4.0` workspace.

---

## 1. Verified 2023–2026 Literature Survey (Virtual Textures, STF, NTC & RT Streaming)

| Reference | Authors & Venue | Verified ID / Link | Key Findings | Phase 6.2 Verdict |
| :--- | :--- | :--- | :--- | :---: |
| **A Texture Streaming Pipeline for Real-Time GPU Ray Tracing** | M. Lee, N. Zeichner, Y. K. Li (Walt Disney Animation Studios) · **ACM SIGGRAPH 2025 Talks**, Art. 12 | `DOI: 10.1145/3721239.3734098` | Streams **1.5 TB** of production textures on disk through a capped **2 GB** VRAM LRU cache + filter-after-shading at **>95%** of untextured GPU ray-tracing throughput with zero stalls. | **`INCLUDE`** (Primary RT streaming blueprint) |
| **Filtering After Shading with Stochastic Texture Filtering (STF)** | M. Pharr, B. Wronski, M. Salvi, M. Fajardo (NVIDIA) · **I3D 2024 (Best Paper)** | [arXiv:2407.06107](https://arxiv.org/abs/2407.06107) | Single-tap Monte Carlo texture filtering after shading; mathematically unbiased for non-linear BSDFs and halves secondary trilinear TMU fetches. | **`ADAPT`** (Secondary PT bounces ONLY; keep HW `16×` aniso on primary guides) |
| **Improved Stochastic Texture Filtering Through Sample Reuse** | B. Wronski, M. Pharr, T. Akenine-Möller · **I3D 2025** / PACMCGIT 8(1) | [arXiv:2504.05562](https://arxiv.org/abs/2504.05562) | Proves raw STF suffers severe magnification aliasing, normal errors, and temporal instability; wave-lane reuse recovers `> 10 dB` PSNR at `0.04–0.14 ms`. | **`DEFER` → Phase 7** (Companion if NTC inference-on-sample is added; validates keeping primary VisBuffer on HW `textureGrad`) |
| **Collaborative Texture Filtering** | T. Akenine-Möller, P. Ebelin, M. Pharr, B. Wronski · **HPG 2025** | [arXiv:2506.17770](https://arxiv.org/abs/2506.17770) | Explicitly confirms raw STF flickers under magnification **even with spatiotemporal denoisers**; distributes software neural texel decodes across wave lanes (`<= 1` eval/px). | **`DEFER` → Phase 7** (Unnecessary when HW TMUs filter BC7/BC5 tiles for free) |
| **Hardware Accelerated Neural Block Texture Compression with Cooperative Vectors** | L. Belcour, A. Benyoub (Intel Labs) · **HPG 2025** | [arXiv:2506.06040](https://arxiv.org/abs/2506.06040) | Neural latent grids in BC1 blocks decoded via Cooperative Vectors (up to `23×` faster than FMA; `~28 MB` per 4K PBR set at `0.55 ms` @ 1080p on Arc B580). | **`DEFER` → Phase 7** (Cross-vendor `VK_EXT_cooperative_vector` bookmark) |
| **NVIDIA RTX Neural Texture Compression (`RTXNTC` SDK 2025–2026)** | NVIDIA (`VK_NV_cooperative_vector` / `VK_EXT_cooperative_vector`) | NVIDIA RTX Kit / SDK | `4×–8×` smaller than BC7. *Inference-on-Sample* costs `~0.5–1.5+ ms` (heavier on Ampere RTX 3090 due to half-rate FP32-accum consumer Tensor cap & divergent RT waves). *Inference-on-Load* transcodes NTC → BC7 on stream! | **`DEFER` → Phase 7** (Plugs **NTC-to-BC7 on-load** straight into Phase 6.2's SVT physical BC7 cache with zero shader changes!) |
| **Explicit LOD-Conditioned Anisotropic Filtering for Neural Texture Compression (AF-NTC)** | S. Fujieda, T. Harada (AMD Research) · **SIGGRAPH Asia 2026** | [arXiv:2611.12650](https://arxiv.org/abs/2611.12650) | Fixes NTC grazing-angle blur via LOD/aspect/orientation-conditioned neural tap lines; still carries per-sample MLP inference cost. | **`DEFER` → Phase 7+** |
| **NVIDIA `vk_lod_clusters` Hit-Based Streaming (2025–2026)** | C. Kubisch, J. Schmid et al. (NVIDIA) | [vk_lod_clusters](https://github.com/nvpro-samples/vk_lod_clusters) | Atomic ray-hit feedback (`groupHitFrames` + `atomicMax` ray-cone width) driving out-of-core streaming for off-screen secondary rays. | **`ADAPT`** (Unified secondary VT & conditional MLOD v3 cluster-page feedback) |

---

## 2. Live RTX 3090 Hardware Audit (`vulkaninfo`, Driver `621.47`)

### 2.1 Queue Families (Unused Async DMA & Compute Hardware Today!)
| Family | `queueCount` | Flags | Present | Current `device.cpp` Usage |
| :--- | ---: | :--- | :---: | :--- |
| **0** | `16` | `GRAPHICS \| COMPUTE \| TRANSFER \| SPARSE_BINDING` | `true` | **1 single queue** used for EVERYTHING (`vkQueueWaitIdle` stalls on every upload!) |
| **1** | **`2`** | **`TRANSFER \| SPARSE_BINDING`** | `false` | **Unused** → Allocate in Phase 6.2 for zero-stall async `.vtex` DMA uploads! |
| **2** | **`8`** | **`COMPUTE \| TRANSFER \| SPARSE_BINDING`** | `true` | Unused (future async compute option) |

- **Timeline Semaphore Bug (`src/renderer/device.cpp:517`):** `vulkan12Features.timelineSemaphore` is ONLY enabled when Streamline hooks `CreateDevice`! Phase 6.2 must enable it unconditionally (Vulkan 1.2 core).

### 2.2 Sparse, Texture, Descriptor & Heap Properties
| Property / Limit | Live RTX 3090 Value | Phase 6.2 Engineering Impact |
| :--- | :--- | :--- |
| `memoryHeaps[0]` (`DEVICE_LOCAL`) | **`23.76 GiB`** (live budget **`23.01 GiB`**) | Pure VRAM target for `VK_EXT_memory_budget` VT cache auto-sizing |
| `memoryHeaps[1]` (Host RAM) | `15.87 GiB` (budget `15.12 GiB`) | CPU staging / `.vtex` I/O scratch |
| `memoryHeaps[2]` (`DEVICE_LOCAL \| HOST_VISIBLE` BAR) | **`214.00 MiB`** | `system_telemetry.cpp:250-258` currently sums Heap 0 + Heap 2 — fix to track **Heap 0** strictly! |
| `maxImageDimension2D` / `maxImageArrayLayers` | `32768` / `2048` | `9216×9216` × `6–20` array layers fits with massive margin |
| `maxSamplerAnisotropy` / `maxSamplerAllocationCount` | `16` / **`4,000`** | `texture.cpp:251, 699` leaks 1 `VkSampler`/texture on non-KTX paths → enforce shared samplers |
| `maxDescriptorSetSampledImages` (`UpdateAfterBind`) | `1,048,576` | `engine.cpp:1731-1746` allocates `100,000` pool samplers (100% consumed by `textures[]` alone → overcommit bug) |
| `maxStorageBufferRange` / `maxBufferSize` | **`4 GiB - 1`** / `1 TiB` | BDA bypasses 4 GiB SSBO cap; flat 9M-instance SSBOs overflow it |
| `maxInstanceCount` / `maxTaskWorkGroupCount[1]` | `16,777,215` / **`65,535`** | `cull.comp:193` `groupCountY` overflows past `65,535` visible instances in a single batch! |
| `sparseBinding` / `sparseResidencyImage2D` / `sparseResidencyAliased` / `shaderResourceResidency` / `shaderResourceMinLod` / `sparseAddressSpaceSize` | All `true` · **`1 TiB`** VA space · `64 KiB` std block (`256×256` BC7/BC5) | Hardware sparse works on RTX 3090, but SVT is chosen over it for 4× finer `128×128` tiles, zero WDDM `vkQueueBindSparse` stalls, O(1) secondary-ray fallback, and cross-vendor portability. |

---

## 3. Exact Inventory of All 27 `textures[...]` Sampling Sites in `v0.4.0`

Every single site below currently relies implicitly on `VK_SAMPLER_ADDRESS_MODE_REPEAT` and monolithic resident `VkImage`s. Phase 6.1 centralizes all 27 call sites behind `shaders/material_sample.glsl` so Phase 6.2 swaps in SVT at a single file:

- **Primary VisBuffer & Output-Res Analytical (`textureGrad` — 4 sites):**
  1. `shaders/material_eval.glsl:14` (Normal BC5) · `:24` (Albedo BC7 sRGB) · `:34` (ARM BC7 UNORM) — included by `deferred.comp`, `pt_wf_gbuffer.comp`, `pt_initial.comp`, `mc_pathtrace.comp`.
  2. `shaders/emitter_presentation.glsl:8` (Output-res emitter — `present.comp`, `spatial_upscale.comp`, `spatial_rcas.comp`).
- **Secondary RT Hit Evaluation (`ray_cone` `textureLod` — 6 sites):**
  3. `shaders/rt_hit_eval.glsl:185` (Candle flame proxy `lod=0`), `:402` (Normal), `:411` (Albedo), `:422` (`PT_LEAN_RT_HIT` RM), `:426` (full ARM), `:438` (Emissive).
- **Alpha Cutout (`textureLod` — 2 sites):**
  4. `shaders/material_bindings.glsl:16` (Raster `shader.frag:16`), `shaders/ray_visibility.glsl:38` (Ray-query any-hit cutout across all RT shaders, including standalone `pt_wf_di_shadow.comp:16` & `pt_wf_b1_nee_shadow.comp:16`).
- **Emissive / Area-Light NEE / Flame Composite (`textureLod(..., 0.0)` — 15 sites):**
  5. `shaders/candle_flame_composite.comp:191`, `shaders/light_sampling.glsl:11`, `shaders/restir_full.glsl:129`, `shaders/mc_pathtrace.comp:53`, `shaders/pt_common.glsl:686, 1053, 1182`, `shaders/pt_initial.comp:812`, `shaders/pt_shift.glsl:225`, `shaders/pt_wf_di.comp:138, 224`, `shaders/pt_wf_b1_nee.comp:218`, `shaders/pt_wf_b2_nee.comp:119`, `shaders/pt_wf_slow_replay.comp:234, 496`.
- **`Material` (`64 B`) Preservation:** Keep `Material` strictly `64 B`. Existing `*TexIndex` fields serve directly as VT IDs; keep `doubleSided[31:16]` Q8.8 packed from **virtual** base dimensions so `ray_cone.glsl` stays zero-TXQ; store per-texture VT metadata (`virtualWidth/Height`, `mipCount`, `pageTableOffset`, `smoothMinLod`, `wrapFlags`) in a dedicated `Set 1, Binding 4` SSBO/BDA table; and reserve the `14` free bits in `doubleSided[15:2]` for fast-path material/VT flags.
