# Phase 6.2 Research: Intel Jungle Ruins (1-Trillion-Triangle Scene) & Massive-Scale Engine Audit

All external scene facts below were verified against Intel Labs, Traverse Research, and Vulkan specifications. Details not published in Intel's public summaries are explicitly marked **`[Unverified]`** and gated behind a mandatory Day-0 local OpenUSD inspection script upon downloading `Content ID 844047`. All MaksimEngine code limits were verified directly against workspace source files and live RTX 3090 `vulkaninfo` queries.

---

## 1. Verified Intel Jungle Ruins Dossier (`Content ID 844047`)

| Field | Verified Fact / Status | Source |
| :--- | :--- | :--- |
| **Official Title** | **Jungle Ruins Scene Package** (Intel Content ID **`844047`**), flagship scene for Intel Labs' *"Path Tracing a Trillion Triangles"* research | [Intel GPU Research Samples](https://www.intel.com/content/www/us/en/developer/topic-technology/graphics/gpu-research-samples.html) · [Content ID 844047](https://www.intel.com/content/www/us/en/content-details/844047/jungle-ruins-scene-package.html) |
| **Creators & Release** | **Intel Labs** & **Traverse Research** (Anton Sochenov, Gabor Liktor, Tobias Zirr, Miroslaw Pawlowski, Manu Mathew Thomas, Cristiano Siqueira, Akshay Jindal et al.). Published **March 19, 2025**; 5-part technical blog series (May–June 2025); showcased at **SIGGRAPH 2025** and **HPG 2025**. | [Traverse Research](https://traverse.nl/path-tracing-a-trillion-triangles-with-intel/) · [Intel Technical Art Blog](https://community.intel.com/t5/Blogs/Tech-Innovation/Client/Jungle-Ruins-Scene-Technical-Art-Meets-Real-Time-Path-Tracing/post/1689619) |
| **License** | **Creative Commons Attribution 4.0 International (`CC BY 4.0`)** | Intel GPU Research Samples |
| **Total Instanced Triangles** | **Over 1 trillion (`> 1,000,000,000,000`)** instanced triangles (exact trailing digits `[Unverified]`) | Verified (Intel / Traverse) |
| **Total Mesh Instances** | **~9 million (`~9,000,000`)** instances distributed across the forest with a central hero pyramid area of interest | Verified verbatim from Intel's May 20, 2025 blog |
| **Unique Geometry & Textures** | Constrained unique triangle budget heavily reused via instancing; exact unique mesh/tri counts, texture count, resolution distribution (`2K`/`4K`/`8K`/UDIM), and exact world AABB are **`[Unverified]`** until download. | Bounded on disk by the verified **`4.0 GB`** combined archive (holding **both** `.blend` and `.usd` + textures) |
| **Shipped File Formats** | **Blender (`.blend`)** and **OpenUSD (`.usd` / `.usdc`)** ONLY — **no `.gltf` or `.fbx`** | Verified (Intel GPU Research Samples) |
| **Scene Characteristics** | PBR materials, ancient central stone pyramid ruins, dense **alpha-tested vegetation** + fine modeled micro-geometry, wind-animated foliage, dappled rainforest canopy sunlight + GI + emissive lighting (`UsdPreviewSurface`/`MaterialX` specifics, water/volumetrics `[Unverified]`). | Verified (Intel Community & Traverse Research) |
| **Intel Reference Benchmark** | **30 FPS @ `1440p`** on an **Intel Arc B580 (`12 GB`)** at 1 spp (RIS + neural denoising/upsampling), using **partitioned TLAS fragments** (`7×` faster TLAS updates; warning loose partition bounds hurt traversal) and traversal-level LOD. | Verified (Intel Community May 2025) |

> **Mandatory Day-0 Gate (Phase 6.2 Task 1):** Immediately upon downloading `844047` (`4.0 GB`), run a 50-line `pxr.Usd` + image-header inspection script to lock: (1) unique mesh/vertex/triangle counts, (2) `UsdGeomPointInstancer` nesting depth & per-prototype counts, (3) `det < 0` mirrored instance count, (4) exact world AABB in meters (confirming playable camera envelope vs. Phase 6.1's `<= 1 km` origin limit), and (5) texture count, dimensions, UDIM usage, alpha sparsity, and raw BC7/BC5 VRAM footprint.

---

## 2. All 14 Hard Engine & Hardware Scaling Limits Audited in `v0.4.0`

| # | Subsystem / Limit | Source Location | Current Ceiling | Impact on 1T-Tri / Jungle Ruins & Fix |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **VisBuffer `instanceIndex`** | `scene_math.hpp:11-16`, `shader.mesh:112`, `restir_packing.h:5-6` | **`16,777,215`** (`2^24 - 1`) | Safe for `9M` flat instances, **exceeded** if nested leaf instancers flatten past `16.77M` → solved by two-level spatial cell active window (`~50K–300K` active!). |
| 2 | **`scene::capacity_for()` off-by-one bug** | `src/scene/scene_math.hpp:17-24` | **`8,388,608`** (`2^23`) | Throws `"Scene capacity overflow"` at `8,388,609` (half of `2^24`!) → **fix in Phase 6.1 Task 1** (clamp power-of-2 growth to `maxInstance`). |
| 3 | **`validate_transform()` mirrored check** | `src/scene/scene_math.hpp:28-29` | Throws on `det <= 1e-10f` | USD/Blender foliage scatters routinely use `det < 0` negative scale → bake flipped-winding mirrored prototypes offline in `import_usd.py` or support negative-det normal/culling flip. |
| 4 | **HW RT `maxInstanceCount` & SBT Offset** | RTX 3090 `vulkaninfo`, `raytracing.cpp:904, 933` | **`16,777,215`** (24-bit) | A flat 9M-instance dual ping-pong TLAS (`64 B/inst × 9M = 549 MiB` × buffers + BVH) burns `~4–6 GiB` VRAM alone → solved by cell-streamed active TLAS + distant merged cell proxies! |
| 5 | **TLAS `instanceCustomIndex` Model ID** | `raytracing.hpp:68-71`, `rt_hit_eval.glsl:128-135` | **`262,144`** unique models (18-bit) | Safe for Jungle Ruins' constrained unique prototype count; CLAS `ClusterID` further frees LOD bits. |
| 6 | **`InstanceGpu` (`288 B`) + `InstanceData` (`240 B`)** | `scene.hpp:16-20`, `engine.hpp:47-53` (×3 slots + staging) | **`maxStorageBufferRange` (4 GiB)** overflows at `14.9M` | At `8.39M` instances, burns **`~14 GiB VRAM + 14 GiB RAM`**! Fix via compact `64–96 B` static instances (separate dynamic prev-transform table), single GPU resident buffer, and two-level cell expansion. |
| 7 | **Batched Task `groupCountY` HW Overflow** | `cull.comp:193`, `shader.task:151`; RTX 3090 `maxTaskWorkGroupCount[1] = 65535` | **`65,535`** visible instances/batch | **GPU hang / device lost** if any foliage/rock prototype exceeds `65,535` visible instances! Fixed by Phase 6.1's 1D compute cluster-cull queue. |
| 8 | **`vke::maxBatches = 64`** | `engine.hpp:55`, `demo/main.cpp:2640` | **`64`** batched models | Eliminated in Phase 6.1 via single-queue 3-`RasterClass` BDA indirect mesh draws. |
| 9 | **`VkDescriptorPool` Caps & Overcommit** | `engine.cpp:1731-1746`, `asset_pool.cpp:151-177` | `~950–990` unique models (`maxSets=1056`); `COMBINED_IMAGE_SAMPLER` 100% overcommitted | Eliminating per-model Set 0 via BDA removes the ~990-model cap; fix pool sampler budget in Phase 6.1/6.2. |
| 10 | **Per-Texture `VkSampler` Allocation Cap** | `texture.cpp:251, 699`; RTX 3090 `maxSamplerAllocationCount = 4000` | **`4,000`** samplers | Enforce shared samplers everywhere (and SVT collapses all virtual textures onto 3–4 shared atlas samplers!). |
| 11 | **Hi-Z Recovery Buffer & `131,072` Pair Cap** | `demo/main.cpp:2709-2721`, `occlusion.cpp:28` | `131,072` batched pairs | Replaced in Phase 6.1 by bounded fail-open cluster recovery buffer driven by active instances only. |
| 12 | **ECS & `std::unordered_map` CPU RAM** | `ecs.hpp:39-49`, `scene.hpp:105` (`previousByEntity`) | `> 8 GiB` CPU RAM at `10M` entities | Do **not** register 9M static scatter foliage instances as individual ECS entities — store static scatters in compact binary cell arrays (`.instbin`) streamed directly to GPU! |
| 13 | **`pak_compiler.cpp` Full-RAM OOM & `128 B` Path** | `tools/pak_compiler.cpp:22, 98-152`, `src/core/vfs.cpp:100-107` | OOMs on 10–30 GB packs; truncates paths `>= 128` chars | Rewrite `pak_compiler` to 2-pass streaming with 64 KiB alignment, store multi-GB VT tiles in sidecar `.vtex`, and add `vfs::read_range()` (`FILE_FLAG_OVERLAPPED`). |
| 14 | **`HOST_VISIBLE` `modelTable` & `materialSSBO` + `LocalAlias` 27× Replication** | `asset_pool.cpp:545-599`, `light_alias_math.hpp:191-214`, `restir_pt_pg.hpp:149` | `modelTable`/`materialSSBO` sit in PCIe system RAM! `LocalAlias` blows 4 GiB at `~13.2M` lights | Migrate `modelTable` & `materialSSBO` to **`DEVICE_LOCAL` VRAM**; keep emissive light counts reasonable or spatially clustered; lift `PT_PG` max level (Phase 6.1). |

---

## 3. OpenUSD Ingestion & Two-Level Spatial Cell Architecture

### 3.1 Offline Importer (`tools/import_usd.py`, Pixar `usd-core` / `pxr`)
Using Python `usd-core` keeps CMake/MinGW C++ builds clean and zero-bloat (mirroring `tools/import_sponza.mjs`):
1. Opens the `.usd`/`.usdc` stage via `pxr.Usd` and enumerates unique prototype meshes (preserving instancing — **never** flattening 9M instances!).
2. Expands `UsdGeomPointInstancer` and nested prototypes into flat world transforms, splits or flips `det < 0` mirrored prototypes cleanly, and tightens alpha-masked leaf card polygons around opaque texels offline (reducing empty-alpha RT candidate hits on Ampere GA102, which lacks hardware OMM!).
3. Feeds unique prototypes into `tools/model_compiler.cpp` → **MLOD v3 `.glb`** (`24 B` vertices, page-aligned Cluster LOD DAGs) and compiles all PBR maps into sidecar **`.vtex`** (`144×144` BC7/BC5/BC4 tiled banks with Castaño 2010 alpha-coverage mips).
4. Bins all ~9M instances into **`16–32 m` spatial grid cells** written to a compact binary manifest **`.instbin`** (compact `48–64 B` static instance records: `3×4` FP32 row-major matrix + `modelId` + flags), generates **coarse merged cell proxy meshes** for distant forest cells, and writes **3 tiered density manifests**.
5. Translates `UsdPreviewSurface` / `MaterialX` parameters, cameras, and sun/sky lighting (cross-checking `.blend` via headless Blender Python if USD omits hero camera presets).

### 3.2 Two-Level Spatial Cell Culling + Conditional Cluster-Page Streaming
- **Level 1 (`1K–16K` Cell AABBs):** GPU compute tests cell AABBs against 5-plane frustum + relative Hi-Z (raster) and camera distance + bounce-halo radius (RT).
- **Level 2 (Active Instance Window + Distant Proxies):**
  - **Near/Mid Cells:** Expand individual prototype instances (`~50K–300K` active instances) directly into Phase 6.1's `clod_traverse.comp` and active CLAS/KHR TLAS.
  - **Far Cells:** Swap from `~5,000` individual foliage instances to **1 pre-merged coarse cell proxy mesh** (`1` TLAS instance per `32 m` forest cell!), keeping active TLAS build time well under `~1 ms` even in the full 1-trillion-triangle preset!
- **Conditional MLOD v3 Cluster-Page Streaming:** Because `844047` is `4.0 GB` compressed and Intel reports *"a limited number of unique triangles"*, unique MLOD v3 + CLAS geometry likely fits resident on the 24 GB RTX 3090 (`30M` unique tris ≈ `~1.2 GiB` VRAM with `24 B` verts + `FAST_TRACE` CLAS; `60M` ≈ `~2.4 GiB`). If Task 1's inspection exceeds `~1.5–2 GiB` (or for 8 GB GPU compliance), Phase 6.1's page-aligned MLOD v3 cluster groups plug directly into Phase 6.2's exact same Queue Family 1 async DMA + LRU budget manager!

---

## 4. Foliage Shading, Tiered Density Presets & Phase 7 Boundary

- **Thin-Walled Foliage Diffuse Transmission:** Rainforest canopies look artificially dark without backlit leaf transmission. Adding a compact thin-walled Lambertian back-transmission lobe in `rt_hit_eval.glsl`, `pt_wf_b1/b2`, and `mc_pathtrace.comp` requires **zero bytes** added to `64 B` `PtPackedReservoir` and keeps `< 0.1%` white-furnace conservation.
- **Three Tiered Density Presets (ESC Scene Menu, mirroring Sponza add-ons):**
  1. **`Hero Temple & Clearing` (8 GB Safe):** Central pyramid hero area + core trees & foliage (`~100K–500K` active instances) — fast validation target for VT + ReSTIR PT Enhanced + 4096-spp MC reference.
  2. **`Dense Canopy` (12–16 GB Target):** Expanded forest + dense undergrowth/ferns/vines via cell-streamed active window + distant proxies.
  3. **`Full 1-Trillion-Triangle Jungle` (24 GB RTX 3090 Showcase):** Complete ~9M-instance dataset via two-level spatial cell culling + active instance window + merged distant cell proxies + Virtual Textures + Full-Resolution Wavefront ReSTIR PT Enhanced + DLSS 4.5 RR.
- **Explicitly Deferred to Phase 7:** Wind-animated Jungle Ruins foliage + **`VK_NV_partitioned_acceleration_structure` (PTLAS)** (`7×` dynamic TLAS speedup, verified supported on RTX 3090) + **AMD HPG 2026 `TetCageAPI`**, hardware **Ada/Blackwell OMM**, deep-canopy **NRC (`VK_NV_cooperative_vector`) vs. SHaRC**, volumetric jungle mist, and refractive water caustics.
