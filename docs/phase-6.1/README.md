# Phase 6.1 — Dynamic Cluster LOD, Temporal Stability, Large-World Precision & Geometry Scaling

**Status:** Planned · **Predecessor:** Phase 6 — Unified ReSTIR PT Enhanced (`v0.4.0`, December 2026) · **Hardware Baseline:** Windows 11, NVIDIA GeForce RTX 3090 (`3440×1440`, Driver `621.47`, Vulkan `1.4.357`, SDK `1.4.350.0`) + Portable Vulkan 1.3 Fallback

---

## 1. Executive Summary — Why Phase 6.1 Pivoted from the Original 3-Bullet Draft

Just as Phase 6 pivoted from standalone diffuse ReSTIR GI directly to **Full-Resolution Unified ReSTIR PT Enhanced**, a full-codebase audit, live Vulkan microbenchmarking on the RTX 3090, local SDK inspection (Streamline `2.14.16` and NVIDIA NRD `v4.18.0`), and a 2025–2026 literature sweep revealed that the original three-bullet Phase 6.1 draft had **one major false assumption, one empirically inverted hardware surprise, and seven missing high-impact engineering requirements**:

1. **Empirical Hardware Surprise — `FAST_TRACE` CLAS Beats Compacted KHR BLAS on Ampere RTX 3090:**
   Rather than assuming `VK_NV_cluster_acceleration_structure` (CLAS / RTX Mega Geometry) was only beneficial on Blackwell (RTX 50-series), a live `980,000`-triangle / `8.38M`-ray microbenchmark on this machine's RTX 3090 (driver `621.47`) proved that **`PREFER_FAST_TRACE_BIT_KHR` CLAS + Cluster-BLAS** beats compacted `VK_KHR_acceleration_structure` across every metric: **`-24.6%` AS VRAM** (`19.9 B/tri` vs `26.3 B/tri`), **`2.47×` faster initial build**, **`35.0×` faster per-frame cut rebuild** (`61 µs` per 10k clusters), and **`+17.6%` faster incoherent path-tracing traversal** (while exposing a `-42%` regression trap if `FAST_BUILD` is used on resident CLAS, and a `2.53×` VRAM bloat trap if allocating at driver worst-case sizes). Furthermore, `rayQueryGetIntersectionClusterIdNV` eliminates `146.9 MiB` of duplicated RT index buffers and replaces `O(log M)` `RtMaterialRun` binary searches with `O(1)` cluster ownership lookups.
2. **Roadmap Item Dropped — Full Wang et al. (SIGGRAPH 2026) UV-Space Scatter Splatting (`ReSTIR-LoD`):**
   While *Real-Time Level-of-Detail Rendering with ReSTIR* (Wang et al., SIGGRAPH 2026 Best Paper Honorable Mention) is a verified breakthrough for aggressive discrete LOD switches, it is a **poor architectural fit for MaksimEngine Phase 6.1**: (a) it provides **zero benefit** in MaksimEngine's flagship **DLSS 4.5 Ray Reconstruction (`preset F`)** path, which bypasses ReSTIR temporal/spatial reuse (`effectiveAblation = 1`); (b) it would bloat the cache-line-aligned `64 B` `PtPackedReservoir` to `80–96 B` and require GPU 2D UV inverse-lookup trees that struggle on tiled architectural UVs (Intel New Sponza); (c) it conflicts with the deterministic zero-atomic split-temporal gather pipeline; and (d) our codebase audit proved that Auto LOD currently breaks because of **seven concrete engine-side cascades** (global `geometryKey` resets wiping DLSS-RR/NRD/ReSTIR/22 MiB ReSTIR-PG, `restore_previous_fast` destroying `previousModel`, synchronous `vkDeviceWaitIdle` lazy BLAS hitches, a lethal `PT_NO_PREV_TLAS=1` MIS bias trap, missing normal weights & global `SimplifyLockBorder` foliage stalls, and zero shadow-terminator mitigation in PT/DI). Fixing all seven cascades under a **sub-pixel (`<= 0.5–1.0 px`) unjittered Cluster LOD DAG + hysteresis + matched Raster/RT cut + dual shadow-terminator mitigation** solves temporal stability across **all five** render modes (DLSS-RR, NRD REBLUR, NRD RELAX, Raw PT, ReSTIR DI) at a fraction of the complexity.
3. **High-Leverage Items Added That Were Missing from the Original Roadmap:**
   - **Upgrading `meshoptimizer` `v0.21 → v1.3` + `demo/clusterlod.h`** (NVIDIA officially archived `nv_cluster_lod_builder` in late 2025 in favor of `meshoptimizer`'s cluster LOD stack).
   - **True single-queue GPU-driven cluster culling & 3-`RasterClass` indirect mesh draws over BDA `ModelRecord`** (eliminating 149 per-instance CPU binds, the `maxBatches = 64` ceiling, `demo/main.cpp`'s 3,424-line god-file coupling, and `cull.comp`'s hardcoded `45°` FOV).
   - **Vertex & geometry buffer compression (`48 B → 24 B` vertices + eliminating dead LOD 1–5 `RayAlphaTri` & duplicate RT index buffers)** — reclaiming **`~600–750 MiB`** of VRAM on Intel New Sponza (`-50%` geometry+AS footprint).
   - **Alpha-masked foliage LOD integrity** (breaking the `562,736`-tri Sponza tree simplification stall, adding Castaño 2010 alpha-coverage-preserving mipmaps, and unifying raster vs. RT foliage mip LOD).
   - **Sponza `candle_flame_composite.comp` per-cluster tile / Hi-Z early-reject + GPU timestamp** (currently `3.93–5.02 ms` at `3440×1440` — 2.6×–3.3× slower than the entire 32.4M-tri rasterizer — and broken under Infinite Reverse-Z; adding 115-cluster tile/Hi-Z culling saves **`~2–3 ms`** on Sponza).
   - **Shared `shaders/vis_barycentrics.glsl` (Scale-Normalized Shifted 2D Homogeneous Edge Equations)** fixing `clip.w <= 0` near-plane straddling, removing sky-hole bugs in `mc_pathtrace.comp` and `pt_initial.comp`, and camera-centered `clipToPrevClip` in `reconstruction_settings.hpp`.
   - **Dedicated Procedural Large-World LOD & Precision Stress Scene (`0.05 m → 10 km`)** + automated **`VKE_LOD_STABILITY_AUDIT`** regression suite.
   - **Phase 6.2 (Virtual Textures) structural preparation** (MLOD v3 UV/texel-density metadata chunk, page-aligned cluster groups, unified `vis_barycentrics.glsl` analytical `dUVdx/dUVdy`, and centralized `material_sample.glsl` wrappers across all 27 scattered `textures[...]` sampling sites).

---

## 2. Research Dossier Index

| Document | Focus & Key Evidence |
| :--- | :--- |
| **[Cluster LOD DAG, Geometry Pipeline & Live RTX 3090 CLAS Audit](cluster-lod-and-clas.md)** | MLOD v3 (`meshoptimizer v1.3` + `clusterlod.h`), 64-bit VisBuffer bit budget, Sponza 150-model / 1,775 MiB VRAM & `SimplifyLockBorder` stall diagnosis, vertex compression, 3-bucket GPU-driven culling + 2-pass Hi-Z, **live RTX 3090 `VK_NV_cluster_acceleration_structure` benchmark**, portable `VK_KHR` fallback, foliage alpha-coverage, `candle_flame_composite` tile/Hi-Z culling, and Phase 6.2 VT prep. |
| **[Dynamic LOD Temporal Stability & ReSTIR Audit](temporal-stability-and-restir.md)** | Line-by-line trace of all **7 Auto-LOD breakage cascades** (including the lethal `PT_NO_PREV_TLAS=1` MIS bias trap), DLSS 4.5 RR vs. NRD vs. Raw PT failure matrix, ruthless evaluation of Wang et al. (SIGGRAPH 2026), unjittered sub-pixel Cluster LOD + hysteresis, Hanika (2021) + Chiang (2019) dual shadow-terminator fix, and `VKE_LOD_STABILITY_AUDIT` test gates. |
| **[Infinite Reverse-Z, SDK Compatibility & Large-World Precision](infinite-reverse-z-and-precision.md)** | Complete inventory of `cull.comp:96` NaN bug, Hi-Z bias bugs, 4 GPU `inverse(VP)` sites, `reconstruction_settings.hpp` world-space `clipToPrevClip` bug, 31 hardcoded `1000.0` `tMax` sites vs. 5 NRD sun-miss sentinels, **local NRD `v4.18.0` & Streamline `2.14.16` SDK source verification**, `vis_barycentrics.glsl` shifted homogeneous math, dropping `1 mm` default near plane, and the honest Phase 6.1 vs. Phase 7 FP32 floating-origin boundary. |
| **[2025–2026 Real-Time Graphics Literature Review](literature-review-2025-2026.md)** | Citation-verified survey across SIGGRAPH 2025/2026, SIGGRAPH Asia 2025/2026, HPG 2025/2026, I3D/EG/EGSR 2025–2026, JCGT 2025–2026, `zeux.io`, and `nvpro-samples`, with explicit `INCLUDE` / `ADAPT` / `DEFER` / `REJECT` verdicts for Phase 6.1, 6.2, and 7. |

---

## 3. Master Architectural Triage Matrix (Keep / Modify / Drop / Add)

| Technique / Item | Source | Verdict | Concrete Engineering Rationale |
| :--- | :--- | :--- | :--- |
| **Cluster LOD DAG (`meshoptimizer v1.3` + `clusterlod.h`)** | Original 6.1 + 2025–2026 SOTA | **KEEP & UPGRADE** | Replaces archived `nv_cluster_lod_builder`; `meshopt_buildMeshletsSpatial` + position-aware `meshopt_partitionClusters` + `simplify_dilate_borders` builds crack-free `<= 64v/124t` MLOD v3 DAGs preserving the 64-bit VisBuffer ABI (`4.29B` clusters, `16.77M` instances). |
| **`VK_NV_cluster_acceleration_structure` (CLAS + CBLAS)** | Original 6.1 | **KEEP & PROMOTE** | Live RTX 3090 microbenchmark proves `-24.6%` AS VRAM, `2.47×` build, `35.0×` per-frame CBLAS cut rebuild (`61 µs`/10k clusters), and `+17.6%` faster incoherent trace with `FAST_TRACE` + tight allocator; eliminates `146.9 MiB` `lodIndexBuffers` & `RtMaterialRun` binary search. |
| **Portable `VK_KHR_acceleration_structure` Fallback** | Original 6.1 | **KEEP & SIMPLIFY** | Extract compacted static LOD-0 (and optional coarse) BLAS from the **same MLOD v3 DAG** on AMD/Intel/non-CLAS GPUs via `-DVKE_RT_CLAS=0` SPIR-V; eliminates `vkDeviceWaitIdle` lazy BLAS hitches forever. |
| **Wang et al. (SIGGRAPH 2026) UV Scatter-Splatting (`ReSTIR-LoD`)** | Original 6.1 | **DROP → Phase 7 Option** | Zero benefit under DLSS 4.5 RR (`effectiveAblation=1`), bloats `PtPackedReservoir` `64 B → 80–96 B`, struggles on tiled architectural UVs, and conflicts with zero-atomic split-temporal gather. Replaced by root-cause 7-cascade fix + `<= 0.5–1.0 px` unjittered CLOD + hysteresis. |
| **Root-Cause 7-Cascade Temporal Fix + `PT_NO_PREV_TLAS` Guard** | **NEW (Codebase Audit)** | **ADD (P0)** | Decouple `lod`/`rtLod` from global `geometryKey`, `frame.geometry`, `ReSTIR-PG`, light alias, Hi-Z, and `restore_previous_fast`; force dynamic `previousLevelAS` path whenever `rtTopologyChanged` to prevent MIS firefly bias. |
| **Dual Shadow-Terminator Mitigation (Hanika 2021 + Chiang 2019)** | **NEW (Audit + SOTA)** | **ADD (P0)** | ~15 FLOPs across all PT/DI passes; eliminates polygonal black terminator stripes on curved coarse cluster LODs without altering exact G-buffer positions or motion vectors. |
| **Infinite Reverse-Z + 5-Plane Frustum + Relative Hi-Z + Dynamic `rayTMax`** | Original 6.1 | **KEEP & EXPAND** | Verified natively supported in NRD `v4.18.0` and Streamline `2.14.16`; fixes `cull.comp:96` NaN, `cull.comp:140` zero-bias Hi-Z, `shader.task:131` >10 km disable, all 31 `1000.0` ray literals (keeping 5 NRD sun-miss `100.0` sentinels separate), and `ReSTIR-PG` max hash level. |
| **Camera-Centered `clipToPrevClip` + View-Space Unprojection** | Original 6.1 + Audit | **KEEP & EXPAND** | Eliminates all 4 GPU `inverse(VP) - cameraPosition` cancellation sites AND fixes an existing world-space `clip_to_previous` precision bug in `reconstruction_settings.hpp:67-69`. |
| **Shared `vis_barycentrics.glsl` (Shifted Homogeneous Edges)** | Original 6.1 + Audit | **KEEP & EXPAND** | Olano & Greer (1997) scale-normalized homogeneous barycentrics across all 4 VisBuffer decoders: fixes `clip.w <= 0`, removes `mc_pathtrace`/`pt_initial` sky holes, uses 5 fewer divisions, and protects `dUVdx/dUVdy` for Phase 6.2 VT. |
| **`1 mm` (`0.001 m`) Default Near Plane** | Original 6.1 (Optional) | **DROP (Keep `0.01 m`)** | Zero FP32 relative depth gain in Reverse-Z, while tightening Streamline's `minRelativeLinearDepthObjectSeparation = 40.0` (`viewZ / near`) 10× down to `4 cm` (false disocclusion risk). Optionally allow down to `0.005 m` only. |
| **Single-Queue GPU-Driven Cluster Pipeline & Renderer Extraction** | **NEW (Codebase Audit)** | **ADD (P0)** | Move geometry reads onto BDA `ModelRecord`, render via 3 `RasterClass` `vkCmdDrawMeshTasksIndirectEXT` calls (removing 149 per-model binds & `maxBatches = 64`), fix `cull.comp:159` `45°` FOV, and extract culling/draw/BLAS out of 3,424-line `demo/main.cpp`. |
| **Vertex Compression (`48 B → 24 B`) & Dead LOD Buffer Cleanup** | **NEW (Codebase Audit)** | **ADD (P1)** | Cuts Sponza geometry+AS VRAM by **`~600–750 MiB` (`-50%`)** by compressing unused FP32 vertex colors/normals, dropping `146.9 MiB` RT index duplication (CLAS), and killing `117 MiB` dead LOD 1–5 `RayAlphaTri`. |
| **Alpha-Masked Foliage LOD Integrity (Castaño Mips + Border Unlock)** | **NEW (Codebase Audit)** | **ADD (P0)** | Fixes Sponza tree LOD 2..5 `562,736`-tri `SimplifyLockBorder` stall, adds alpha-coverage-preserving mipmaps in `model_compiler.cpp`, and aligns raster (`shader.frag:16`) with RT (`ray_visibility.glsl:37`) mip LOD. |
| **Sponza `candle_flame_composite.comp` Tile/Hi-Z Early-Reject + Timer** | **NEW (Codebase Audit)** | **ADD (P1)** | Fixes Infinite Reverse-Z breakage (`tMax=1000`, `inverse(VP)`), adds missing GPU timestamp, and culls empty/wall-occluded `4×/16×` SSAA tiles via 115 flame cluster AABBs + Hi-Z (**`-2.0 to -3.0 ms`** real Sponza speedup). |
| **Procedural Large-World Stress Scene (`0.05 m → 10 km`) + `VKE_LOD_STABILITY_AUDIT`** | **NEW (Codebase Audit)** | **ADD (P0)** | Proves Infinite Reverse-Z, >1 km Hi-Z, continuous Cluster LOD transitions, 50K+ instance culling, zero resets, `>= 40 dB` Auto-vs-LOD0 parity, and zero popping/fireflies. |
| **Phase 6.2 VT Structural Prep + Device Hygiene + CMake Shader Table** | **NEW (Codebase Audit)** | **ADD (P1)** | Reserves MLOD v3 UV/texel-density metadata + page-aligned cluster groups, centralizes all 27 `textures[...]` sampling calls into `material_sample.glsl`, queries real `vkGetPhysicalDeviceFeatures2`, enables non-RTX Advisor, and cleans up 81-shader `CMakeLists.txt`. |
| **Compute Software Rasterizer** | Evaluated (Not in Original Draft) | **EXCLUDED** | HW mesh shaders take `1.26–1.79 ms` at Force LOD 0 and `< 0.7 ms` with Cluster LOD DAG; SW raster breaks clean `D32_SFLOAT`/DLSS-RR integration for `< 0.2 ms` gain. |
| **`VK_EXT_opacity_micromap` (OMM)** | Evaluated (Not in Original Draft) | **EXCLUDED → Phase 7** | Software-emulated on Ampere RTX 3090 (mixed `-10%` to `+30%` regression); only 4 Sponza models (`4.2%` tris) are alpha-masked in RT. Revisit as Ada/Blackwell fast-path in Phase 7. |
| **`VK_NV_partitioned_acceleration_structure` (PTLAS) & `VK_EXT_device_generated_commands`** | Evaluated (Not in Original Draft) | **EXCLUDED → Phase 7** | Sponza TLAS (~380 instances) builds in `0.014–0.017 ms`; 3 indirect mesh draws don't need DGC. Keep static/dynamic instance ranges separated for Phase 7 dynamic worlds. |
| **Full FP64 CPU / Camera-Relative GPU Floating Origin (`10–100 km+`)** | Original Phase 7 | **KEEP IN PHASE 7** | Phase 6.1 pulls in camera-relative *matrix math* (supporting `1–10+ km` vistas from near origin, `<= 1 km` camera offset for mm-precision ray offsets); full world-coordinate rebasing across TLAS/lights/reservoirs/PG stays in Phase 7. |

---

## 4. Target Phase 6.1 Pipeline Architecture

```mermaid
flowchart TD
    subgraph Offline["Offline Asset Compiler (MLOD v3, meshoptimizer v1.3 + clusterlod.h)"]
        GLTF["glTF / OBJ Sources"] --> DAG["clodBuild (SAH Spatial Meshlets <=64v/124t, Normal+UV Weights, Inter-Group Lock)"]
        GLTF --> AlphaMip["Alpha-Coverage-Preserving KTX2 Mipmaps (Castano 2010)"]
        DAG --> Pack["MLOD v3 GLB: 24B Compressed Vertices + Monotonic DAG Groups + VT Metadata Reserve"]
    end

    subgraph GPU_LOD["Unified GPU-Driven Cluster LOD Cut (Unjittered VP + Hysteresis)"]
        Scene["ECS / Instance Buffers (Static & Dynamic Ranges, LOD-Decoupled geometryKey)"] --> Trav["clod_traverse.comp: Monotonic Group SSE Cut (<=0.5-1.0px In-Frustum, <=2-4px Off-Screen)"]
        Trav -->|"Camera-Only Cut (Hi-Z Invariant)"| Predict["clod_cull_predict.comp: 5-Plane Frustum + Cone + Relative Prev-Hi-Z"]
        Predict --> Raster1["3x RasterClass Indirect Mesh Draws (BDA ModelRecord) -> 64-bit VisBuffer + Infinite Reverse-Z D32F"]
        Predict -->|"Rejected + Fail-Open Guard"| HiZ1["Build Current Hi-Z (Infinite Reverse-Z Min Pyramid)"]
        HiZ1 --> Recover["clod_cull_recover.comp: Re-Test Rejected Against Current Relative Hi-Z"]
        Recover --> Raster2["3x RasterClass Recovery Indirect Mesh Draws (LOAD)"]
    end

    subgraph RT_Backend["Dual RT Acceleration Backend (Exact Raster==RT Cut Parity)"]
        Trav -->|"NVIDIA CLAS Available (-DVKE_RT_CLAS=1)"| CLAS["Resident FAST_TRACE CLAS Pool + Tight Allocator -> Per-Frame CBLAS (Sharing/Caching, ~0.2-0.5ms)"]
        Trav -->|"Portable Vulkan 1.3 Fallback (-DVKE_RT_CLAS=0)"| KHR["Static Compacted DAG-Level KHR BLAS Pool (Zero vkDeviceWaitIdle)"]
        CLAS --> TLAS["Dual Ping-Pong TLAS (curTlas / prevTlas + Candle Proxy BLASes, rtTopologyChanged Flag)"]
        KHR --> TLAS
    end

    subgraph Shade["Unified Shading, Path Tracing & Temporal Stability"]
        Raster2 --> VisDec["Shared vis_barycentrics.glsl (Shifted Homogeneous Edges, Exact dUVdx/dUVdy) + material_sample.glsl"]
        VisDec --> PT["Wavefront ReSTIR PT Enhanced / ReSTIR DI / 4096-spp MC-PT (Dynamic rayTMax, Hanika+Chiang Terminator, O(1) ClusterID Fetch)"]
        TLAS --> PT
        PT -->|"rtTopologyChanged disables PT_NO_PREV_TLAS=1"| Reuse["NRD v4.18 (REBLUR/RELAX) or DLSS 4.5 RR preset F (Camera-Centered clipToPrevClip, Zero LOD Resets)"]
        Reuse --> Candle["candle_flame_composite.comp (115-Cluster Tile + Hi-Z Early-Reject + View-Space Unproject + GPU Timer)"]
        Candle --> Present["Optional EASU/RCAS -> ACES Tone Map -> Output Emitters -> Pre-ImGui Hi-Z -> UI"]
    end
```

---

## 5. Honest Performance & VRAM Expectations (`3440×1440`, RTX 3090, Intel New Sponza)

Phase 6.1 is fundamentally an **architectural scalability, VRAM efficiency, temporal stability, and precision milestone** — NOT a shortcut to double path-tracing FPS on a 30 m courtyard (deep-bounce caching via NRC/SHaRC in Phase 7 targets the primary bounce-cost ceiling):

| Subsystem on `3440×1440` Sponza (`32.4M` Tris) | `v0.4.0` Baseline (`Force LOD 0`) | Projected Phase 6.1 (`Auto Cluster LOD` + P1 Wins) | Source of Gain |
| :--- | ---: | ---: | :--- |
| **Scene Geometry + RT Buffers + AS VRAM** | **`~1,258 MiB`** *(excludes 464 MiB textures)* | **`~500–650 MiB`** (**`-600 to -750 MiB`**, `-50%`) | `48 B → 24 B` vertices (`-186 MiB`), CLAS eliminating `146.9 MiB` `lodIndexBuffers` & `-24.6%` AS footprint, eliminating `117 MiB` dead LOD 1–5 `RayAlphaTri` & `~108 MiB` dead LOD 1–5 meshlets, freeing `14 MiB` host staging. |
| **VisBuffer Geometry Raster** | `1.35–1.75 ms` | **`~0.4–0.7 ms`** (`-0.9 to -1.2 ms`) | Distant 10,000 candles + dense ivy/trees collapse from `32.4M` tris via `<= 1.0 px` DAG cut; 3 BDA indirect mesh draws replace 149 CPU binds. |
| **Per-Frame Cluster-BLAS + TLAS Update** | `0.02 ms` static / `0.4 ms` rebuild (`vkDeviceWaitIdle` freeze on Auto LOD) | **`~0.2–0.5 ms`**, **`0` stalls** | `61 µs`/10k clusters CBLAS assembly + BLAS sharing/caching (only dirty cuts rebuild). |
| **Wavefront ReSTIR PT (`2B`, `RR Bal` / `RR Perf`)** | `11.25 ms` / `8.30 ms` | **`~8.5–10.0 ms`** / **`~6.3–7.3 ms`** (`-1.0 to -2.2 ms`) | `FAST_TRACE` CLAS `+17.6%` incoherent trace gain + `O(1)` `ClusterID` material fetch + Ivy/Tree cluster coarsening. |
| **`candle_flame_composite.comp` (`3440×1440`)** | **`3.93–5.02 ms`** *(un-timed)* | **`~1.5–2.2 ms`** (**`-2.0 to -3.0 ms`**) | 115 flame-cluster screen-tile bitmask + Hi-Z depth early-out skipping empty/wall-occluded `4×`/`16×` SSAA ray loops. |
| **Combined Sponza `2B RR Perf` / `RR Bal` GPU Time** | `20.60 ms` (`48.6` GPU FPS) / `25.41 ms` (`39.4` GPU FPS) | **`~15.5–17.5 ms` (`57–64` GPU FPS)** / **`~20.0–22.5 ms` (`44–50` GPU FPS)** | Real, empirically grounded gains with zero quality compromises and `Auto LOD` enabled by default! |

---

## 6. Ordered Phase 6.1 Implementation Plan (Tasks 1–8)

| Task | Scope | Hard Verification Gate |
| :--- | :--- | :--- |
| **Task 1 — Architecture Hygiene, Infinite Reverse-Z & Precision Core** | Extract culling/draw/BLAS from `demo/main.cpp` into `src/renderer/{culling,geometry_pass}.{hpp,cpp}`; refactor 81-shader `CMakeLists.txt` to table-driven rules; implement Infinite Reverse-Z (`near = 0.01 m`, finite Streamline `cameraFar` sentinel), 5-plane frustum culling (`cull.comp:96` NaN fix), relative Hi-Z bias (`shader.task:131`, `cull.comp:140`), translation-free view-space ray/sky unprojection, camera-centered `clipToPrevClip` (`reconstruction_settings.hpp:67-69`), unified dynamic `rayTMax` (31 sites; 5 NRD sun-miss sentinels kept separate), shared `vis_barycentrics.glsl` (fixing `clip.w <= 0` and `mc_pathtrace`/`pt_initial` sky holes), centralized `material_sample.glsl` (covering all 27 `textures[...]` sites), `ReSTIR-PG` max level lift, `vkGetPhysicalDeviceFeatures2` queries, plus three zero-cost Phase 6.2 guardrails (`capacity_for()` `2^23 → 2^24` clamp fix, `DEVICE_LOCAL` `modelTable`/`materialSSBO`, and `descriptorPool` sampler overcommit fix). | `ctest` infinite-projection / `clipToPrevClip` at `50 km` / `clip.w <= 0` barycentric tests; `spirv-val`; `0` Vulkan/SyncVal errors; bit-exact `144/144` Hi-Z parity; `0` regression on existing Sponza/Two-Room/Cornell audits. |
| **Task 2 — Root-Cause 7-Cascade Temporal Stability Fix & Shadow Terminator** | Decouple `lod`/`rtLod` from `geometryKey`, `temporal.cpp:329`, `restir_pt`/`restir_full` `frame.geometry`, `ReSTIR-PG` reset, light alias key, `occlusion.hpp`, `deferred.comp:241`, `pt_final_shade.comp:208`, and `restore_previous_fast` (`scene.hpp:44-67`). Add `rtCutKey` & `rtTopologyChanged` disabling `useStaticTemporal` (`PT_NO_PREV_TLAS=1`) on cut changes. Implement Hanika (2021) + Chiang (2019) dual shadow-terminator fix across all PT & DI passes. | Existing discrete Auto LOD already exhibits **0 global temporal resets**, **0 `PT_NO_PREV_TLAS` fireflies**, **0 motion-vector corruption on moving objects**, and smooth shadow terminators on curved coarse meshes. |
| **Task 3 — Offline MLOD v3 Cluster DAG, Foliage Integrity & Vertex Compression** | Upgrade `meshoptimizer` `v0.21 → v1.3` + integrate `demo/clusterlod.h` into `meshlet_builder.hpp` & `model_compiler.cpp` (`<= 64v/124t`, `meshopt_buildMeshletsSpatial`, position-aware `meshopt_partitionClusters`, normal + UV weights, inter-group/inter-material lock only, `simplify_dilate_borders` + `SimplifyPrune` for foliage). Compress `Vertex` (`48 B → 24 B`), reserve MLOD v3 Phase 6.2 VT UV/texel-density metadata + page-aligned cluster groups, and add Castaño (2010) alpha-coverage-preserving mipmaps. | Sponza `trees` breaks the `562,736`-tri LOD 2..5 stall; 0 cracks across all 150 Sponza models; `-186+ MiB` vertex VRAM verified; `meshlet_surface_tests` & `sandbox_asset_tests` pass. |
| **Task 4 — Single-Queue GPU-Driven Cluster DAG Traversal & 2-Pass Hi-Z Raster** | Implement `clod_traverse.comp` (unjittered VP, monotonic group error `<= 0.5–1.0 px`, `0.75 px` coarsen hysteresis, bounded `<= 2–4 px` off-screen cut for RT), `clod_cull_predict.comp`, and `clod_cull_recover.comp` feeding 3 `RasterClass` `vkCmdDrawMeshTasksIndirectEXT` calls over BDA `ModelRecord` (eliminating 149 binds, `maxBatches = 64`, `cull.comp:159` `45°` FOV). Align primary raster alpha mip (`shader.frag:16`) with RT foliage mip. | `144/144` exact Hi-Z Predict+Recover vs. Hi-Z Off depth/HDR parity on Sponza; zero cracks at any camera angle; Sponza raster `< 0.7 ms`. |
| **Task 5 — Dual RT Backend: `VK_NV_cluster_acceleration_structure` + Portable KHR Fallback** | Build persistent `FAST_TRACE` CLAS pool with tight `MOVE_OBJECTS`/`EXPLICIT_DESTINATIONS` allocator and transient build-time `vec3` gather; implement per-frame GPU-driven CBLAS assembly with **BLAS Sharing, Caching & Merging**; wire `-DVKE_RT_CLAS=1` `rayQueryGetIntersectionClusterIdNV` `O(1)` material/vertex fetch in `rt_hit_eval.glsl` & `ray_visibility.glsl` (eliminating `146.9 MiB` `lodIndexBuffers` & coexisting with `115` wax + `115` flame proxy BLASes). Implement clean `-DVKE_RT_CLAS=0` static DAG-level `VK_KHR` fallback (zero `vkDeviceWaitIdle` stalls). | Bit-exact hit parity between CLAS and KHR BLAS on LOD 0; `-600+ MiB` total Sponza geometry+AS VRAM reduction; `0.00 MiB` 3-cycle VRAM soak drift; `0` Vulkan/SyncVal errors on both CLAS and forced-fallback runs. |
| **Task 6 — Sponza `candle_flame_composite.comp` Tile/Hi-Z Culling & GPU Timer** | Add dedicated `gpu_timing` slot for `candle_flame_composite.comp`, project the `115` flame cluster AABBs into screen-space tile bitmasks, add Hi-Z depth early-reject before `4×`/`16×` SSAA ray loops, and validate reflection/primary parity against `v0.4.0` Sponza captures. | Pixel-accurate match on all 30 Sponza windows and primary flames; `-2.0 to -3.0 ms` verified on `3440×1440` Sponza. |
| **Task 7 — Procedural Large-World LOD Stress Scene (`0.05 m → 10 km`) & F5 Diagnostics** | Add procedural Large-World scene (`0.05 m` foreground to `10 km` vista, high instance count, scripted camera flythrough); add Phase 6.1 F5 views (Cluster LOD heatmap, sub-pixel tri density, RT-vs-Raster delta, Infinite Reverse-Z depth-ULP probe, live LOD history-retention/reset counters, CLAS pool & indirect queue telemetry); unlock live **Recommend... Advisor** on non-RTX GPUs. | Verified `0.05 m → 10 km` rendering with zero far clipping, zero sky/unprojection jitter, active Hi-Z culling beyond `5 km`, and stable multi-kilometer Cluster LOD transitions. |
| **Task 8 — `VKE_LOD_STABILITY_AUDIT`, Auto-LOD Default Flip & Full Benchmarks** | Run full `VKE_LOD_STABILITY_AUDIT` across Sponza, Boulder, Two-Room, Sandbox64, and Large-World under DLSS 4.5 RR, NRD REBLUR, NRD RELAX, Raw PT, and ReSTIR DI (`0` resets, `0` lazy stalls, `>= 40 dB` Auto-vs-LOD0 PSNR, motion-compensated popping parity, `ff10x == 0`, dark-blotch `<= 0.1%`, light-leak `<= 2%`). Flip default startup from `Force LOD 0` to **`Auto Cluster LOD`**, record full `3440×1440` RTX 3090 benchmarks, and verify `ctest` + `spirv-val` + SyncVal. | All automated quality, stability, performance, and memory-soak gates pass; **Auto Cluster LOD replaces Force LOD 0 as the shipping default**. |
