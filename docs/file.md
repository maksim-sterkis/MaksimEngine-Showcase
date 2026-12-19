# File Architecture and Verification Limits

Overview of MaksimEngine's source layout, GPU shader pipeline, offline asset tools, and verification coverage as of **`v0.4.1`** (Phase 6.1 — Auto Cluster LOD, Dual CLAS/KHR RT, Infinite Reverse-Z, WBOIT & Large-World). For a visual frame diagram, see [Pipeline Flowchart](flow.md).

---

## `demo/` (Interactive Application)

- **`demo/main.cpp`**: Application entry point, scene lifecycle, ECS setup, trimmed active hotkeys (`WASD`/`Space`/`Shift`, mouse wheel, `P`, `Esc`, `F2`, `F3`, `F4`, `F5`), ESC Pause menu, tabbed **Settings** (`Display` with persisted `cameraFov` and `geometryQuality`, `Lighting & Upscaling`, `Controls`), live capability-filtered **Recommend... Settings Advisor**, fixed-width `F3` HUD (including OS VRAM budget warnings), sectioned `F4` performance overlay, `F5` diagnostics inspector, and `crash.log` error reporting.
- **`demo/geometry_inspector.hpp`**: `F5 → Geometry and culling` live diagnostics UI exposing Auto/Manual Cluster LOD override, `1–10` Geometry Quality (`24.00 → 0.25 px`), culling toggles, `7` geometry debug views, cluster/tile/RT backend counters, and live temporal-reset telemetry.
- **`demo/sandbox.hpp` / `.cpp`**: Manages the built-in scenes (**Lighting Sandbox (two rooms)** with ceiling-mounted area lights at `y = 3.995` and `0.53°` sun, **Cornell Box**, **Intel New Sponza**, and **Large-World (10 km)**) alongside the `F5` Path Tracing & Lighting research UI (integrator selector, one-click `4096-spp` reference progress bar, algorithm toggles, `11` PT debug views, and Direct/Indirect/Combined isolation).
- **`demo/sponza.hpp` / `.cpp`**: Discovers and streams MLOD v3 Intel New Sponza packages (`base`, `curtains`, `ivy`, `trees`, `candles`), flags blend-only models (`skipOpaqueRaster`/`skipRtTlas`) for WBOIT, defines six authored camera presets, and provides `10,000` exact candle flame AABBs plus spatial `8×4×4` candle proxy clusters (`115` LOD-5 wax + `115` LOD-2 `mask = 0x02` flame BLASes).
- **`demo/large_world.hpp` / `.cpp`**: Procedural **1.067-billion-triangle** (`75,894`-instance, `18,100`-light) `10 km` Large-World scene (`20 km × 20 km` valley, 15.4K boulders, arches, monoliths, 10–11 km mountain ring, embedded full Intel New Sponza at `(0,0,0)`, 4 camera presets, and `bulkAnchorCam` bulk RT anchoring).

---

## `src/core/` (Platform, Settings & Telemetry)

- **`window.hpp` / `.cpp`**, **`input.hpp` / `.cpp`**, **`camera.hpp` / `.cpp`**: GLFW window/surface lifecycle, mouse/keyboard input, Reflex PCL click markers, and Infinite Reverse-Z camera/frustum math.
- **`settings.hpp` / `.cpp`**: INI persistence (`settings.ini`) storing `[Display]` (including `cameraFov = 45°` and `geometryQuality = 8` / `1.00 px`), `[Lighting]`, `[Reconstruction]`, `[Latency]`, and `[Controls]` separately from effective runtime fallback state.
- **`pathtracing_settings.hpp`**, **`spatial_settings.hpp`**, **`denoiser_settings.hpp`**, **`presentation_mode.hpp`**, **`reflex_settings.hpp`**: Option enums, sanitizers, mutual-exclusion resolution (NRD vs. DLSS RR), and aspect-preserving resolution helpers.
- **`upscale_advisor.hpp`**: Capability-filtered live **Settings Advisor** probing active scenes across DI and PT presets to recommend monotonic `Quality`, `Balanced`, and `Fastest` configurations (including non-RTX GPUs via `Native 100%` + `EASU+RCAS 85–50%` × `NRD`).
- **`system_telemetry.hpp` / `.cpp`**: Background `250 ms` polling of system RAM, `VK_EXT_memory_budget` VRAM, engine allocations, and NVML/NVAPI GPU sensors.
- **`vfs.hpp` / `.cpp`**: Windows memory-mapped `engine.pak` reader with automatic loose-file fallback during development.

---

## `src/renderer/` (Vulkan 1.3 Frame Pipeline)

- **`device.hpp` / `.cpp`**, **`device_requirements.hpp`**, **`vulkan_hooks.hpp`**: Vulkan 1.3 instance/device creation using real `vkGetPhysicalDeviceFeatures2` queries (discrete GPU scoring, mesh shaders, descriptor indexing, scalar block layout, BDA, ray queries, optional `VK_NV_cluster_acceleration_structure` with `VKE_DISABLE_CLAS=1` override, `VK_EXT_memory_budget`, `VK_EXT_full_screen_exclusive`, low-latency/present-timing extensions) routed through Streamline hooks when enabled.
- **`swapchain.hpp` / `.cpp`**: Live Mailbox / Immediate / FIFO switching without restart, two frame-owned visibility/depth/Hi-Z slots, and Win32 NVIDIA Mailbox tear-free pacing (`VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` + pre-present fence sync).
- **`engine.hpp` / `.cpp`**, **`pipeline.hpp` / `.cpp`**, **`frame_retirement.hpp`**: Top-level frame orchestration across Cluster LOD geometry/culling, CLAS/KHR RT updates, mutually exclusive lighting modes (`ReSTIR DI`, `4096-spp MC-PT`, `Wavefront ReSTIR PT Enhanced`), WBOIT blend pass, optional NRD or DLSS/RR reconstruction, post-reconstruction WBOIT composite & 4-stage GPU candle flame pipeline, optional EASU/RCAS spatial upscaling, tone mapping, pre-ImGui Hi-Z finalization, ImGui, and deferred GPU resource retirement.
- **`culling.hpp` / `.cpp`**: GPU-driven MLOD v3 Cluster LOD DAG traversal (`clod_instances` → `clod_traverse` → `clod_cull_predict` / `clod_compact` / `clod_cull_recover`), balanced 2D tile grids (`> 65,535` tiles), instance gathering, cached world bounds, and zero-copy in-place TLAS motion updates.
- **`geometry_pass.hpp` / `.cpp`**: Prepares temporal/lighting inputs, records 3-`RasterClass` indirect mesh draws over BDA `ModelRecord`, and runs 2-pass Hi-Z recovery draws.
- **`clas_pool.hpp` / `.cpp`**, **`clas_assembly.hpp` / `.cpp`**, **`clas_plan.hpp`**: NVIDIA `VK_NV_cluster_acceleration_structure` backend — persistent `FAST_TRACE` CLAS resident pool with `OP_TYPE_MOVE_OBJECTS_NV` tight compaction, budget-capped async coarse streaming, post-GeoPass GPU CBLAS assembly with LOD-bucketed sharing/caching, and host/test pool planning math.
- **`raytracing.hpp` / `.cpp`**: Portable Vulkan 1.3 static finest-cut DAG `VK_KHR` BLAS fallback (zero inline `vkDeviceWaitIdle` builds, 100% bit-exact LOD 0 parity with CLAS), Sponza spatial candle proxy BLASes, and dynamic/in-place TLAS updates with `rtTopologyChanged` tracking.
- **`occlusion.hpp` / `.cpp`**: Independent previous/frozen depth history, 4-mip fused `hiz_fast.comp` pyramid, and two-pass conservative Infinite Reverse-Z Hi-Z prediction/recovery.
- **`temporal.hpp` / `.cpp`** & **`temporal_math.hpp`**: Dual-slot HDR, motion, depth, identity, and demand-driven RR/NRD guide targets (`near = 0.01 m`, Infinite Reverse-Z), LOD-decoupled `geometryKey`, coalesced zero-clear frame setup, and `FrameGpu` uniform packing.
- **`bsdf_math.hpp`** & **`light_alias_math.hpp`**: Shared CPU/test mirrors of Smith height-correlated GGX ($G_2$), Bounded GGX VNDF, O(1) Vose Global Alias Tables, and `32×12×16` Local Alias grids.
- **`mc_pathtrace.hpp` / `.cpp`**: Independent progressive RGBA32f N-bounce Monte Carlo path-traced reference (`1..16` bounces).
- **`restir_pt.hpp` / `.cpp`**, **`restir_pt_math.hpp`**, **`restir_pt_pg.hpp` / `.cpp`**: Full-resolution Wavefront Unified ReSTIR PT Enhanced (`64 B` unified reservoirs, 7-stage wavefront queues, 4 m cell+octant Bounce-2 radix sort, split FP32 temporal reuse with `rtTopologyChanged` inverse-visibility guard, 2-wave Reciprocal CGNS & Disocclusion spatial reuse, fused Duplication+Shade+PG, RR uncorrelated bypass, and fixed `22.0 MiB` 4-lobe vMF ReSTIR-PG grid with lifted max hash level).
- **`restir_full.hpp` / `.cpp`**, **`restir_full_math.hpp`**, **`restir_history.hpp`**, **`restir_math.hpp`**: Phase 5 ReSTIR DI (`48 B` packed surfaces shared with PT, `32 B` reservoirs, `0 MiB` overlap when PT is active) and LOD-decoupled temporal history validity (`restir_history.hpp`).
- **`blend_pass.hpp` / `.cpp`**: Mesh-shader McGuire–Bavoil WBOIT pass (`AlphaMode::Blend`) drawing after lighting into `2× R16G16B16A16_SFLOAT` accum/trans targets (dual-path: surface-hugging decals modulating denoised PT lighting + free-standing translucents evaluating forward GGX PBR + RT sun shadows + hemisphere ambient) and compositing post-reconstruction before candle flames.
- **`candle_flame.hpp` / `.cpp`**: 4-stage GPU Sponza candle flame pipeline (`candle_flame_cull` → `candle_flame_classify` → dual 1D indirect `candle_flame_fg` + `candle_flame_composite`).
- **`nrd_denoiser.hpp` / `.cpp`**: Native Vulkan backend for statically linked NVIDIA NRD `v4.18.0` (`RELAX` and `REBLUR`, no NRI, freed to `0 MiB` when inactive or when DLSS RR is active).
- **`reconstruction.hpp` / `.cpp`** & **`reconstruction_settings.hpp`**: Dynamic loader for signature-verified NVIDIA Streamline `2.14.16` / NGX `310.9.16` (Model K DLAA/DLSS SR, Preset F DLSS 4.5 Ray Reconstruction, Reflex, PCL stats, camera-centered `clipToPrevClip`) with Native fallback.
- **`spatial_upscale.hpp` / `.cpp`**: Optional compute EASU/RCAS or Bilinear presentation scaling (`0` bytes VRAM and `0` dispatches when set to `Off (100%)`).
- **`gpu_timing.hpp` / `.cpp`**, **`gpu_timing_math.hpp`**, **`imgui.hpp` / `.cpp`**: Fence-protected demand-driven GPU timestamps with zero-WFI scope aliasing, rolling-average/percentile math, and Dear ImGui Vulkan integration.

---

## `src/scene/` (Assets & ECS)

- **`asset_pool.hpp` / `.cpp`**: Global material/texture slot remapping, `Flame_MAT` (`mask = 0x02`) flagging, emitter emission payload caching, and device-local model and material table uploads.
- **`model.hpp` / `.cpp`**, **`packed_vertex.hpp`**, **`cluster_geometry.hpp`**, **`rt_geometry.hpp`**: GLB loader, adaptive compressed GPU vertex packing (`20 B CompactVertex` / `24 B PackedVertex` / `28 B WideVertex`), MLOD v3 cluster DAG GPU layouts, `skipOpaqueRaster`/`skipRtTlas` blend-only flags, material-sorted `RtMaterialRun` / `RtGeometryRecord` secondary ray-hit tables, LOD-2 flame proxy selection, and CLAS/KHR BLAS builders.
- **`scene.hpp` / `.cpp`** & **`scene_math.hpp`**: Frame-safe instance/light buffers, rigid `previousModel` preservation across LOD cuts, and screen-space candle bounds.
- **`meshlet_payload.hpp`**, **`meshlet_builder.hpp`**, **`meshlet_indices.hpp`**, **`texture.hpp` / `.cpp`**, **`ecs.hpp` / `.cpp`**: Versioned MLOD v3 meshlet/DAG serialization, compressed cluster index packing, KTX2/stb_image texture streaming, and ECS Transform/MeshRenderer storage.

---

## `shaders/` (`143` Compiled Engine SPIR-V + `159` Embedded NRD SPIR-V)

All `143` CMake-compiled engine shaders (`93` base/KHR + `50` `.clas.spv` variants; `47` ray-query + `3` split-shade) compile offline with `glslc -O --target-env=vulkan1.3` and pack into `engine.pak`:

- **Cluster LOD, Culling & Visibility**: `clod_instances.comp`, `clod_traverse.comp`, `clod_cull_predict.comp`, `clod_cull_recover.comp`, `clod_compact.comp`, `clod_cull.glsl`, `clod_access.glsl`, `cluster_indices.glsl`, `cluster_stats.glsl`, `cull_frustum.glsl`, `shader.task`, `shader.mesh`, `shader.frag`, `shader_opaque.frag`, `hiz_fast.comp`, `hiz.comp`, `occlusion_setup.comp`, `occlusion_data.glsl`, `draw_push.glsl`, `meshlet_block.glsl`.
- **CLAS Assembly & Vertex Helpers**: `clas_gather.comp`, `clas_assemble.comp`, `packed_vertex.glsl`, `alpha_mip.glsl`.
- **Shared Geometry, BSDF, Terminator & RT**: `scene_data.glsl`, `model_records.glsl`, `vis_barycentrics.glsl` (Olano & Greer shifted homogeneous edges), `material_sample.glsl`, `material_bindings.glsl`, `material_eval.glsl`, `surface_access.glsl`, `history_validity.glsl`, `shadow_terminator.glsl` (Hanika 2021 + Chiang 2019 + `clodRayMismatchLift`), `ray_offset.glsl`, `light_sampling.glsl`, `prepare_lights.comp`, `bsdf_sampling.glsl`, `ray_cone.glsl`, `ray_visibility.glsl`, `rt_geometry.glsl`, `rt_vis_common.glsl`, `rt_hit_eval.glsl`.
- **Direct Lighting & ReSTIR DI**: `deferred.comp` (+ `deferred_temporal.comp.spv`), `restir_temporal.comp`, `restir_spatial.comp`, `restir_spatial_one.comp`, `restir_shade.comp` (+ `.clas.spv` variants and shared ReSTIR GLSL helpers).
- **Ground-Truth MC Reference**: `mc_pathtrace.comp` (+ `.clas.spv`).
- **Wavefront ReSTIR PT Enhanced**: `pt_pack_fast_lights.comp`, `pt_wf_gbuffer.comp`, `pt_wf_sun.comp`, `pt_wf_di.comp`, `pt_wf_di_shadow.comp`, `pt_wf_b1_trace.comp`, `pt_wf_b1_nee.comp`, `pt_wf_prefix_sum.comp`, `pt_wf_b2_idx_scatter.comp`, `pt_wf_b2_trace.comp`, `pt_wf_b2_nee.comp`, `pt_wf_slow_replay.comp`, `pt_temporal_prep.comp`, `pt_temporal_vis_resolve.comp`, `pt_temporal_slow.comp`, `pt_spatial_reciprocal.comp`, `pt_spatial_disocclusion.comp`, `pt_spatial_recip_slow.comp`, `pt_spatial_disocc_slow.comp`, `pt_final_shade.comp`, `pt_final_slow.comp`, `pt_pg_resolve.comp` (plus `_nrd`, `_static`, `_general`, ablation, and `.clas.spv` variants).
- **WBOIT Blend, 4-Stage Candle Flames, Denoising & Presentation**: `blend.mesh`, `blend.frag` (+ `blend.frag.clas`), `blend_composite.comp`, `candle_flame_cull.comp`, `candle_flame_classify.comp`, `candle_flame_fg.comp`, `candle_flame_composite.comp` (+ `candle_flame.glsl`, `candle_flame_math.glsl`), `nrd_compose.comp`, `reconstruct.comp`, `spatial_prep.comp`, `spatial_upscale.comp`, `spatial_rcas.comp`, `present.comp` (plus output-emitter variants).

---

## Build, Offline Tools & Packaging

- **`CMakeLists.txt`**, **`cmake/Shaders.cmake`**, **`cmake/EmbedShaders.cmake`**, **`cmake/Streamline.cmake`**, **`cmake/NRD.cmake`**: Configures the engine, table-driven compilation of `143` Release engine SPIR-V shaders, `159` embedded DXC NRD SPIR-V shaders, pinned Streamline `2.14.16` / NRD `v4.18.0`, offline tools, and `23` opt-in `ctest` suites (`VKE_BUILD_TESTS`).
- **`tools/`**: `model_compiler.cpp` (MLOD v3 GLB + embedded KTX2), `meshlet_builder.cpp` (`meshoptimizer v1.3` + `clusterlod.h` DAG builder), `alpha_coverage.hpp` (Castaño 2010 alpha-coverage mipmaps), `sandbox_assets.cpp`, `import_sponza.mjs`, `texture_compiler.cpp`, and `pak_compiler.cpp` (`engine.pak` builder).
- **`package_release.ps1`**: Builds `MaksimEngine` and `pak_compiler` in Release mode (`VKE_BUILD_TESTS=OFF`), strips `MaksimEngine.exe`, packs `engine.pak` (`143` SPIR-V shaders, `11` GLBs, `1` KTX2), and bundles NVIDIA Streamline/DLSS/RR/Reflex DLLs, MSVC runtimes, license notices, and optional MLOD v3 Intel New Sponza assets in portable ZIPs. See the [README](../README.md#release-downloads-v041) for the published `v0.4.1` downloads.

---

## Verification and Limits

### `v0.4.1` Verification Summary (RTX 3090, `3440×1440`, Driver `621.47`, Vulkan `1.4.357`, SDK `1.4.350.0`)
- **Offline & Build Gates:** `23/23` Release CTest suites (`12.33 s`), `143/143` CMake-compiled engine SPIR-V (`93` base/KHR + `50` `.clas.spv`) + `159` NRD SPIR-V (`spirv-val --target-env vulkan1.3`), clean `VKE_BUILD_TESTS=OFF` Release build with zero external MinGW DLL dependencies.
- **Dynamic LOD Stability & GPU Validation:** `25/25` `VKE_LOD_STABILITY_AUDIT` pairs pass (`0` resets, `0` lazy/WFI stalls, `0` NaNs), `0` engine Vulkan/Synchronization Validation messages, `0.00 MiB` 3-mode soak drift, and 100% bit-exact LOD 0 parity between NVIDIA CLAS and Portable KHR (`VKE_DISABLE_CLAS=1`).
- **Geometry Memory & Performance:** Sponza CLAS LOD 0 geometry+AS VRAM is `609.06 MiB` (`withTlas`, **`-624.41 MiB`** vs. `v0.4.0` `1,233.47 MiB`) / `667.87 MiB` (`withScene`, **`-649.08 MiB`**), with `210.57 MiB` saved by adaptive compressed vertices (`881.18 / 939.99 MiB` on Portable KHR Auto, `0` inline builds) and `0.596 ms` static / `0.641 ms` pan Native `3440×1440` Sponza Auto raster. Full `v0.4.1` tables live in the [Phase 6.1 Task 8 Report](phase-6.1/task-8.md) and [Task 7 Benchmarks](phase-6.1/task-7-benchmarks.md), complementing the [Phase 6 Unbiasedness & Verification Report](6/task8-optimization-and-verification-report.md).

### Memory Pool Sizing (`3440×1440` Output)
- **ReSTIR PT Enhanced Pool** (64B reservoirs, 16B initial cache, wavefront/sort queues, 80B/px split-temporal rays, dup/stagnancy maps, `22.0 MiB` ReSTIR-PG grid): `1,963.6 MiB` Native · `903.2 MiB` Quality · `696.9 MiB` Balanced · `532.2 MiB` Performance (`0 MiB` when Direct Only is active).
- **ReSTIR DI Pool** (shared 48B surfaces + 32B reservoirs): `907.2 MiB` Native (`0 MiB` reservoir overlap when PT is active).
- **NRD Pool (`RELAX`)**: `746.0 MiB` Native · `332.1 MiB` DLSS Quality (`0 MiB` when Off or when DLSS RR is active).
- **DLSS RR Engine Guides**: `282.2 MiB` Native · `125.6 MiB` RR Quality (`0 MiB` on switchback to Native).

### Coverage Limits
- Automated verification targets a single local Windows 11 **NVIDIA GeForce RTX 3090** baseline (plus a manual `v0.3.1` RTX 5060 4K check). Clean-machine deployment testing, native multi-GPU/vendor verification (Turing/Ada/Blackwell, AMD RDNA, Intel Arc — including native vendor runs of the Portable KHR fallback and non-RTX Settings Advisor), and the optional Win32 Mailbox 200 FPS cap are tracked in [Future Work](planning/future-work.md).
