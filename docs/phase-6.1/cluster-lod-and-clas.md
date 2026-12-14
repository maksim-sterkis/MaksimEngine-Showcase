# Phase 6.1 Research: Cluster LOD DAG, GPU-Driven Geometry, Compression & Live RTX 3090 CLAS Evaluation

All geometry measurements, hardware limits, and microbenchmark timings below were measured directly from the live MaksimEngine workspace (`v0.4.0`), the 150 compiled Intel New Sponza `.glb` assets on disk, and live Vulkan queries/executions on the baseline **NVIDIA GeForce RTX 3090 (Ampere GA102, Driver `621.47`, Vulkan `1.4.357`, SDK `1.4.350.0`)**.

---

## 1. Current Geometry, Visibility Buffer & RT Baseline (`v0.4.0`)

### 1.1 Exact Data Layouts & Bit Budgets
- **`Vertex` (`48 B`, `src/scene/model.hpp:14-30`):** `vec3 position` (`@0`), `vec3 color` (`@12`), `vec3 normal` (`@24`), `vec2 uv` (`@36`), `float alpha` (`@44`), loaded as `3 × vec4` across `shader.mesh`, `surface_access.glsl`, and `rt_hit_eval.glsl`. On Sponza (`8,132,534` vertices), `124.09 MiB` (`33%` of the `372.28 MiB` vertex buffer) is spent on mostly unused FP32 `color + alpha`.
- **`Material` (`64 B`, `src/scene/model.hpp:61-73`):** Fully packed. `doubleSided` (`uint32_t`) encodes **bit 0** = double-sided, **bit 1** = `Flame_MAT` (`mask = 0x02` proxy flag), and **bits `[31:16]`** = Q8.8 `0.5 * log2(W * H)` mip bias (`asset_pool.cpp:108-127`), eliminating `nonuniformEXT textureSize()` TXQ waterfalls inside `ray_cone.glsl`.
- **MLOD v2 Binary Trailer (`src/scene/meshlet_payload.hpp:15-206`):** Stores 6 discrete whole-mesh LODs (`Meshlet 16 B`, `Bounds 48 B`, `Surface 16 B`, `uint32_t vertices`, `uint8_t triangles`, `uint32_t meshletSurfaces`) with max `64` vertices and `124` triangles per meshlet.
- **64-Bit Visibility Buffer (`R32G32_UINT`, `src/scene/scene_math.hpp:11-16`, `shaders/shader.mesh:112`):**
  - `vis.r` (`32` bits): model-local `meshletIndex` (`0xFFFFFFFFu` = sky) → **`4,294,967,294` clusters/model**.
  - `vis.g` (`32` bits): `(instanceIndex << 7) | primitiveID` → **`128` tris/cluster (`0..127`)** and **`16,777,215` instances** (24-bit cap matching Vulkan `maxInstanceCount`, with 1 spare bit).
  - **Key takeaway:** Keeping Cluster LOD DAG leaves at `<= 64v / 124t` (or `<= 128t`) requires **zero format changes** across all 5 VisBuffer-reading compute shaders (`deferred.comp`, `pt_wf_gbuffer.comp`, `pt_initial.comp`, `mc_pathtrace.comp`, `candle_flame_composite.comp`).
- **RT Geometry & Alpha-Visibility (`src/scene/rt_geometry.hpp`, `src/scene/model.cpp:461-682`):**
  - `pack_lod_rt_geometry()` re-flattens meshlets per LOD into material-sorted `opaqueIndices` (BLAS Geom 0, `VK_GEOMETRY_OPAQUE_BIT_KHR`) and `alphaIndices` (BLAS Geom 1), emitting `RtMaterialRun` (`8 B`) and single-cache-sector `RayAlphaTri` (`32 B`).
  - `VkAccelerationStructureInstanceKHR::instanceCustomIndex` (24-bit, `raytracing.hpp:68-71`): bits `[20:0]` = `modelIndex * 8 + lod`, bit `21` = identity transform fast-path (`W2O = 0`), bit `22` = `mask = 0x02` candle flame proxy, bit `23` = baked candle cluster (`localPrim = primIndex % primCount`).

### 1.2 Exact Measured Intel New Sponza (2022) Geometry & VRAM Breakdown
Measured across all 150 compiled `.glb` files in `assets/models/sponza/{base,curtains,ivy,trees,candles}`:

| Package | Models (`alpha`) | Instances | Vertices | Meshlets (LOD 0..5) | LOD 0 Unique Tris | LOD 0 Alpha Tris | LOD 5 Unique Tris | GLB / MLOD Disk |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `base` | `115` (`4`) | `115` | `2,049,137` | `91,315` | `3,747,018` | `8,140` | `209,723` | `184.0 / 49.7 MiB` |
| `curtains` | `17` (`0`) | `17` | `1,059,862` | `46,962` | `1,997,366` | **`0`** | `88,918` | `96.1 / 25.9 MiB` |
| `ivy` | `11` (`0`) | `11` | `3,285,647` | `143,654` | `5,065,558` | **`0`** | `388,314` | `332.5 / 73.9 MiB` |
| `trees` | `6` (`4`) | `6` | `1,736,596` | `113,011` | `2,023,747` | **`1,354,570`** | `690,865` | `194.0 / 51.6 MiB` |
| `candles` | `1` (`0`) | `10,000` | `1,292` | `57` | `1,954` (`19.54M` inst) | **`0`** | `62` | `0.1 / 0.0 MiB` |
| **TOTAL** | **`150` (`8`)** | **`10,149`** | **`8,132,534`** | **`394,999`** | **`12,835,643`** (`32.37M` inst) | **`1,362,710`** | **`1,377,882`** | **`806.7 / 201.1 MiB`** |

- **Current Scene Geometry + RT VRAM (`~1,258 MiB` at Force LOD 0, excluding `464.05 MiB` KTX2 textures):**
  - `vertexBuffer` (`48 B × 8.13M`): **`372.28 MiB`**
  - Meshlet GPU buffers (`395k` meshlets across ALL 6 LODs upfront): **`202.67 MiB`** (`~108 MiB` dead LOD 1–5 data under Force LOD 0)
  - Duplicated RT index buffers (`lodIndexBuffers[0]` + 11 small/candle LOD 1–5): **`147.32 MiB`** (plus `170.09 MiB` CPU RAM → balloons to **`316.98 MiB`** VRAM under Auto LOD)
  - `RayAlphaTri` (`32 B × 4.295M` across ALL 6 LODs upfront): **`131.08–178.5+ MiB`** (LOD 0 alone is `~43.6–61.7 MiB` → `~87–117 MiB` dead LOD 1–5 overhead)
  - Compacted KHR BLASes (`sponza-bounces-2.log`): **`358.07 MiB`** (`Base 103.43`, `Curtains 53.25`, `Ivy 107.25`, `Trees 65.30`, `115` LOD-5 wax `13.85`, `115` LOD-2 flames `14.99`; uncompacted peak `860.48 MiB`; lazy LOD 1–5 adds `+300–400 MiB`)
  - TLAS + Scene/Light/Hi-Z recovery + permanent host staging (`~14 MiB`): **`~50–60 MiB`**

### 1.3 Major Geometry Bottlenecks Uncovered
1. **Global `meshopt_SimplifyLockBorder` Foliage Stall (`src/scene/meshlet_builder.hpp:55-57`):** Locking every open edge of disconnected leaf cards causes all 4 cypress foliage models (`trees/mesh-{1,2}-{0,1}.glb`, `1.35M` L0 tris) to **permanently stall at LOD 2 (`562,736` tris)**:
   - Unique alpha tris across LOD 0..5: `1,362,710` → `681,480` → **`562,736` → `562,736` → `562,736` → `562,736`** — wasting `~51.5 MiB` of `RayAlphaTri` and `~25 MiB` of meshlets!
   - Furthermore, `meshlet_builder.hpp:53` passes only tiny UV weights `{0.05f, 0.05f}` and **zero normal weights**, warping shading normals across LOD switches.
   - Note also: `curtains` (`2.00M` tris) and `ivy` (`5.07M` tris) have **zero** alpha-masked triangles; only `trees` (`4` models, `4.2%` of total scene tris) and `base` (`4` models, of which 3 floor decals are `skipRtTlas=true`) use alpha cutout.
2. **CPU Per-Instance Draw Loop & Scaling Caps (`demo/main.cpp:3108-3151`, `engine.hpp:55`):**
   - Models with `< 8` instances (**all 149 non-candle Sponza models**) execute 1 CPU `vkCmdBindDescriptorSets(Set 0)` + push constants + `vkCmdDrawMeshTasksIndirectEXT` per instance even though every buffer is already BDA-accessible in `ModelGpu` (`Set 1 binding 3`).
   - Batched draws are capped at `maxBatches = 64` (`engine.hpp:55`) and batched Hi-Z recovery pairs at `131,072` (`demo/main.cpp:2710`).
   - `shaders/cull.comp:159` hardcodes `tan(radians(45.0) * 0.5)`, ignoring true camera FOV.
3. **Synchronous `vkDeviceWaitIdle` Lazy BLAS Freezes (`demo/main.cpp:2481`):** Large models (`> 4096` tris) only build LOD 0 BLAS at load; `ensure_active_rt_lods()` stalls the entire GPU on first LOD 1..5 use.

---

## 2. Live RTX 3090 Hardware Limits & `glslc` Toolchain Verification

Queried directly via `vkGetPhysicalDeviceProperties2`/`Features2` on **NVIDIA GeForce RTX 3090 (Ampere GA102, Driver `621.47`, Vulkan `1.4.357`, SDK `1.4.350.0`)**:

| Extension / Capability | Queried Values on Dev RTX 3090 |
| :--- | :--- |
| **`VK_NV_cluster_acceleration_structure` (rev 4)** | Supported (`1`); `maxVerticesPerCluster = 256`, `maxTrianglesPerCluster = 256`, `clusterByteAlignment = 128`, `clusterScratchByteAlignment = 256`, `clusterBottomLevelByteAlignment = 256`, `clusterTemplateByteAlignment = 32`, `maxClusterGeometryIndex = 16,777,215` (24-bit) |
| **`VK_NV_partitioned_acceleration_structure` (rev 1)** | Supported (`1`); `maxPartitionCount = 16,777,215` |
| **`VK_EXT_opacity_micromap` (rev 2) / `KHR` (rev 1)** | Exposed (`1`) via **driver software emulation** (no hardware OMM unit on Ampere GA102); `maxOpacity2State/4StateSubdivisionLevel = 12` |
| **`VK_EXT_mesh_shader` (rev 1)** | `maxPreferredTask/MeshWorkGroupInvocations = 32`, `maxMeshOutputVertices/Primitives = 256`, `meshOutputPerVertex/PrimitiveGranularity = 32`, `prefersCompactPrimitiveOutput = true` |
| **`VK_EXT_device_generated_commands` (rev 1)** | Supported (`1`); `maxIndirectSequenceCount = 4,194,303`, supports `TASK_BIT_EXT` + `MESH_BIT_EXT` |
| **`VK_KHR_ray_tracing_position_fetch`** | Supported (`1`) |
| **`VK_NV/EXT_ray_tracing_invocation_reorder`** | Exposed (`1`), **`reorderingHint = NONE (0)`** (confirms no HW SER on Ampere) |

- **Shader Compiler Verification (`C:\VulkanSDK\1.4.350.0\Bin\glslc.exe`, `shaderc v2026.2` / `glslang 16.2.0`):**
  Compiling a compute shader with `#extension GL_NV_cluster_acceleration_structure : require` and `rayQueryGetIntersectionClusterIdNV(rq, true)` via `glslc -O --target-env=vulkan1.3` succeeds (**exit 0**), emits `OpCapability RayTracingClusterAccelerationStructureNV` + `OpRayQueryGetIntersectionClusterIdNV`, passes `spirv-val --target-env vulkan1.3` (**exit 0**), and runs in standard `vkCreateComputePipelines` (no SBT RT pipeline required!).

---

## 3. Live Empirical RTX 3090 CLAS Microbenchmark (Ampere GA102)

A standalone Vulkan microbenchmark was executed directly on this machine's RTX 3090 (`980,000` triangles = `100` models × `100` clusters of `64v / 98t`, tracing **`4,194,304` coherent primary rays** + **`4,194,304` incoherent bounce rays** via inline `rayQueryEXT` + `rayQueryGetIntersectionClusterIdNV(rq, true)`):

| Backend (`980k` tris / `100` models) | Driver Worst-Case Est. | **Actual VRAM (`B/tri`)** | **Initial Build** | **Per-Frame Cut Rebuild** | **4.19M Coherent Rays** | **4.19M Incoherent Bounce Rays** | Hit & `tHash` Parity |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **Compacted KHR BLAS (`FAST_TRACE`)** | `65.95 MiB` | `24.62 MiB` (`26.3 B/t`) | `2.138 ms` (+compact) | `2.138 ms` *(unusable)* | `0.508 ms` (`8.26 Gr/s`) | `2.358 ms` *(min `2.105`)* | `100%` baseline |
| **`CLAS + CBLAS` (`FAST_TRACE`)** | `42.72 + 1.69 MiB` | **`18.56 MiB` (`19.9 B/t`, `-24.6%`)** | **`0.866 ms` (`2.47×`)** | **`0.061 ms` (`35.0×`)** | **`0.505 ms` (`8.31 Gr/s`)** | **`2.005 ms` (`+17.6%`, min `1.755`)** | **100% bit-exact** (`100%` valid `ClusterID`) |
| **`CLAS + CBLAS` (`FAST_BUILD`)** | `42.72 + 1.69 MiB` | `20.35 MiB` (`21.8 B/t`) | `0.238 ms` (`9.0×`) | `0.060 ms` (`35.6×`) | `0.634 ms` (`-25%`) | `2.840 ms` (`-42%`) | **100% bit-exact** |

Live `vkGetClusterAccelerationStructureBuildSizesNV` scaling queries at Intel New Sponza scale:
- `153,397` Sponza LOD 0 clusters (`64v/124t`): `823.91 MiB` worst-case est → at the measured `0.395×` actual/est ratio (`18.1 B/tri`), **actual resident LOD 0 CLAS ≈ `222 MiB` + `24.4 MiB` CBLAS = `~246 MiB`** (vs. `~322 MiB` compacted KHR BLAS + `146.9 MiB` duplicated `lodIndexBuffers`!).
- `394,999` all-LOD clusters → **`~480 MiB`**, dropping to **`~320–380 MiB`** once the stalled tree/ivy LODs are fixed.

### 3.1 Three Mandatory Implementation Rules for CLAS on Ampere & Beyond
1. **ALWAYS build resident CLAS with `PREFER_FAST_TRACE_BIT_KHR`:** `FAST_BUILD` CLAS regresses incoherent bounce traversal by **`-42%`** (`2.840` vs. `2.005 ms`) while saving only `1 µs` on per-frame CBLAS assembly (`0.060` vs. `0.061 ms`). Even without Blackwell's dedicated 4th-gen RT Core Triangle Cluster engines, R570+/621.47 compiles `FAST_TRACE` CLAS into compact Ampere-native mini-BVHs whose smaller footprint increases GA102 6 MiB L2 hit rate on incoherent path-tracing rays.
2. **NEVER allocate persistent CLAS pools at driver worst-case sizes:** Driver worst-case estimates (`45.4 B/tri`) are **`2.53×` larger** than actual built sizes (`18.1 B/tri`). Following `vk_lod_clusters/docs/clas_allocation.md`, build into a transient scratch buffer (or run `OP_MODE_COMPUTE_SIZES_NV`) and pack tightly via `OP_TYPE_MOVE_OBJECTS_NV` or `EXPLICIT_DESTINATIONS`.
3. **Use transient build-time `vec3` position gather:** `VkClusterAccelerationStructureBuildTriangleClusterInfoNV` indexes `vertexBuffer` directly with 8-bit local indices (`0..vertexCount-1`) and does not accept two-level `meshletVertices` indirection. Run a one-time transient compute/CPU gather into a temporary `vec3` scratch buffer during static CLAS creation → **0 bytes persistent vertex duplication**.

### 3.2 How `rayQueryGetIntersectionClusterIdNV` Simplifies RT Shading & Coexists With Candles
- Every single-material CLAS stores `clusterID = model-local clusterIndex` and sets `VK_CLUSTER_ACCELERATION_STRUCTURE_GEOMETRY_OPAQUE_BIT_NV` on opaque clusters (zero candidate/any-hit overhead).
- In `rt_hit_eval.glsl`, **`O(log M)` `rtLookupMaterialRun()` is replaced by `O(1)` `owners[clusterID].y`**, `146.9 MiB` of `lodIndexBuffers` vanish on the CLAS backend, and triangle vertex decoding unifies with the Visibility Buffer.
- Standard `VK_KHR` BLAS hits return `ClusterIDNV == -1` (`0xFFFFFFFFu`), so Sponza's **`115` LOD-5 wax + `115` LOD-2 `mask = 0x02` flame proxy BLASes** coexist unchanged inside the exact same TLAS!
- In `ray_visibility.glsl`, `rayQueryGetIntersectionClusterIdNV(rq, false)` works on candidate intersections, indexing a compact per-alpha-cluster `alphaTriOffset` table (only for the 8 alpha-masked models) to preserve the single-cache-sector `32 B` `RayAlphaTri` test.

### 3.3 Clean Cross-Vendor Fallback (`VK_KHR_acceleration_structure`)
On AMD RDNA, Intel Arc, or Vulkan 1.3 drivers without `VK_NV_cluster_acceleration_structure`:
- Compile pure Vulkan 1.3 SPIR-V (`-DVKE_RT_CLAS=0`) without `GL_NV_cluster_acceleration_structure`.
- Extract a static compacted `VK_KHR` BLAS directly from the **same MLOD v3 DAG's finest level** (plus optional static coarse level for distant proxies) at load time — **zero per-frame BLAS rebuilds and zero `vkDeviceWaitIdle` lazy-LOD hitches**.
- Rasterization still runs the full continuous Cluster LOD DAG; dual shadow-terminator mitigation (Hanika 2021 + Chiang 2019) + Wächter–Binder offsetting suppress coarse-raster vs. LOD-0-RT self-intersection.

---

## 4. MLOD v3 Cluster LOD DAG Design & Geometry Compression

### 4.1 Offline DAG Construction: `meshoptimizer v1.3` + `clusterlod.h`
NVIDIA officially **archived `nv_cluster_lod_builder`** in late 2025 and migrated `vk_lod_clusters` onto **`zeux/meshoptimizer` (`v1.0`–`v1.3`) + `demo/clusterlod.h`**:
- Upgrade `CMakeLists.txt` (`meshoptimizer v0.21 → v1.3`, refreshing local `_deps` cache for `FETCHCONTENT_FULLY_DISCONNECTED ON`).
- Build clusters using **`meshopt_buildMeshletsSpatial`** (`clodDefaultConfigRT()`, `<= 64v / 124t`) for SAH spatial locality (essential for CLAS traversal and tight culling bounds, while matching RTX 3090's `32`-thread mesh-shader warp granularity).
- Partition sibling clusters into decimation groups using position-aware **`meshopt_partitionClusters`** (merges spatially adjacent disconnected components like ivy leaves without requiring external METIS/KaHIP!).
- Simplify each group jointly with **`meshopt_simplifyWithAttributes`** passing **both vertex normals (`weight ~0.5`) and UVs (`weight ~0.25–0.5`, raised to `0.5–1.0` on `alphaMode == MASK`)**, locking **only inter-group and inter-material boundary vertices** (`meshopt_SimplifyVertex_Lock` — **NEVER global `meshopt_SimplifyLockBorder`**!).
- Enable **`simplify_dilate_borders`** and coarse-level **`meshopt_SimplifyPrune` / `meshopt_SimplifyPermissive`** on alpha-masked foliage & modeled leaves, propagating monotonic group error (`parentError > childError`, `clodBounds`) up the DAG so every camera cut is **guaranteed 100% crack-free**.
- Group clusters into **page-aligned blocks** (`vk_lod_clusters` pattern) and reserve a versioned **MLOD v3** metadata chunk for per-cluster UV bounds and texel density (Phase 6.2 Virtual Textures readiness).

### 4.2 Vertex Compression & Dead Buffer Elimination (`-600 to -750 MiB` on Sponza)
- **Shrink `Vertex` from `48 B` → `24 B` (or `16–20 B` cluster-local quantized positions):**
  - `vec3 position` (`12 B`, or cluster-local anchor + quantized offsets matching `clusterlod.h` and CLAS `positionTruncateBitCount` for exact crack-free boundary snapping)
  - `uint32_t oct16Normal` (`4 B`, 16+16-bit octahedral normal, `< 0.003°` error)
  - `uint32_t packedUV` (`4 B`, `f16x2` or range-scaled `snorm16x2` — validate tiled Sponza UV magnitudes `> 16` before picking `fp16` vs. per-cluster UV origin + `unorm16`!)
  - `uint32_t rgba8ColorAlpha` (`4 B`, replacing `16 B` FP32 `color + alpha`)
  - **Savings:** **`-186.14 MiB`** on Sponza alone (`372.28 → 186.14 MiB`) + `2×` L1/L2 vertex cache density across `shader.mesh`, `deferred.comp`, `pt_wf_gbuffer.comp`, and `rt_hit_eval.glsl`.
- **Additional VRAM Reclamation:**
  - Eliminate `146.89 MiB` duplicated `lodIndexBuffers` on CLAS path (and stop hoarding `170.09 MiB` CPU `cpuLodIndices[1..5]`).
  - Eliminate `~117 MiB` dead LOD 1–5 `RayAlphaTri` & `~108 MiB` dead discrete LOD 1–5 meshlet arrays via single-DAG storage.
  - Free `~14 MiB` permanently resident host staging buffers after light alias upload.

### 4.3 Single-Queue GPU-Driven Cluster Traversal & 2-Pass Conservative Hi-Z
To preserve **100% byte-for-byte Hi-Z Predict+Recover parity** (`docs/rendering/hiz_repair.md`):
1. **`clod_traverse.comp` (Camera-Only, Hi-Z-Invariant Cut):** Evaluates each visible instance's DAG hierarchy using **unjittered** camera VP and monotonic group error with hysteresis (`refine > 1.0 px`, `coarsen < 0.75 px`; tighter `<= 0.5 px` foreground preset). Produces an active cluster list identical whether Hi-Z is ON or OFF. Also emits the **non-frustum-culled RT cut** (`<= 0.5–1.0 px` in-frustum, bounded `<= 2–4 px` off-screen/behind-camera so mirrors and bounce GI never lose off-screen occluders) with **BLAS Sharing, Caching & Merging** (`vk_lod_clusters`).
2. **`clod_cull_predict.comp` → 3 `RasterClass` Indirect Mesh Draws:** Applies 5-plane frustum + backface-cone + relative previous-Hi-Z test, appending visible `(instanceIdx, clusterIdx)` into 3 compact indirect mesh-draw queues (`OpaqueSingleSided`, `OpaqueDoubleSided`, `AlphaOrMixed`) reading BDA `ModelRecord` directly — replacing 149 per-model binds, `maxBatches = 64`, and `BatchDraw` special-casing — and appending occluded pairs to `work.rejected[]` (keeping the fail-open overflow guard).
3. **`clod_cull_recover.comp` → 3 Recovery Indirect Draws (`LOAD`):** Builds current Hi-Z from Pass 1 depth, re-tests `work.rejected[]` against current relative Hi-Z, and draws newly revealed clusters once.
4. **Why Compute Software Rasterization is DROPPED:** HW mesh shaders cost only `1.26–1.79 ms` at Force LOD 0 (`32.4M` tris) and `< 0.7 ms` with Cluster LOD DAG; SW rasterization adds 64-bit depth+vis atomics and breaks clean `D32_SFLOAT` / DLSS-RR integration for `< 0.2 ms` savings.

---

## 5. Alpha-Masked Foliage, `candle_flame_composite.comp`, OMM/PTLAS & Phase 6.2 VT Prep

1. **Alpha-Masked Foliage Integrity (`trees` & future vegetation):**
   - Implement **Alpha-Coverage-Preserving Mipmaps** (Castaño 2010) in `tools/model_compiler.cpp:196-237`: binary-search a per-mip scalar alpha multiplier so the fraction of texels passing `alphaCutoff` matches mip 0 (prevents distant foliage thinning/vanishing).
   - Fix raster vs. RT foliage mip mismatch: `shaders/shader.frag:16` currently hardcodes `mipLod = 0.0` while `shaders/ray_visibility.glsl:37` computes `clamp(log2(max(hitT * 0.25, 1.0)), 0.0, 2.5)`. Use consistent derivative/distance mip selection in both paths.
2. **Why `VK_EXT_opacity_micromap` (OMM), `VK_NV_partitioned_acceleration_structure` (PTLAS) & `VK_EXT_device_generated_commands` (DGC) Are Deferred to Phase 7:**
   - **OMM:** Ampere GA102 lacks a hardware OMM engine; driver emulation produces `-10%` to `+30%` regressions on dense foliage, and only `4.2%` of Sponza tris (`4` tree models) are alpha-masked in RT. Revisit as an Ada/Blackwell fast-path in Phase 7.
   - **PTLAS:** Sponza's ~380 TLAS instances build in `0.014–0.017 ms`; PTLAS pays off at `10,000+` dynamic TLAS instances. Keep static/dynamic instance buckets cleanly separated so PTLAS plugs in cleanly in Phase 7.
   - **DGC:** 3 `RasterClass` `vkCmdDrawMeshTasksIndirectEXT` calls do not require GPU pipeline switching.
3. **Sponza `candle_flame_composite.comp` Optimization (`-2.0 to -3.0 ms`):**
   - Currently costs **`3.93–5.02 ms`** at `3440×1440` (no GPU timestamp at `engine.cpp:887`, silently inflating `presentationMs`), tests a single global screen AABB covering ~75–90% of the atrium without checking depth/Hi-Z, and hardcodes `tMax = 1000.0` + `inverse(frame.viewProjection)` (breaking under Infinite Reverse-Z).
   - Project the `115` flame cluster AABBs into an `8×8` screen-tile bitmask + check Hi-Z depth before firing `4×`/`16×` SSAA rays, add its own `gpu_timing` slot, and switch to translation-free view-space ray generation + dynamic `rayTMax`.
4. **Phase 6.2 (Virtual Textures) Structural Preparation (Zero Runtime Cost in 6.1):**
   - Reserve per-cluster UV-bounds / texel-density chunk in **MLOD v3** + page-aligned cluster groups so 6.2 does not force a second 150-GLB recompile.
   - Unify VisBuffer decode into `shaders/vis_barycentrics.glsl` protecting exact analytical `dUVdx/dUVdy` (direct input to 6.2's VT page-feedback buffer).
   - Centralize all `27` scattered `textures[nonuniformEXT(...)]` sampling sites into `shaders/material_sample.glsl` wrappers while keeping zero-TXQ `Ray-Cone LOD` packed mip bias in `Material.doubleSided[31:16]`.
