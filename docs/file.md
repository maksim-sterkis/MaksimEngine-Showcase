# File Architecture and Verification Limits

Overview of MaksimEngine's source layout, GPU shader pipeline, offline asset tools, and verification coverage as of **`v0.4.0`** (Phase 6 — Unified ReSTIR PT Enhanced). For a visual frame diagram, see [Pipeline Flowchart](flow.md).

---

## `demo/` (Interactive Application)

- **`demo/main.cpp`**: Application entry point, scene lifecycle, ECS setup, hotkeys, ESC Pause menu, tabbed **Settings** (`Display`, `Lighting & Upscaling`, `Controls`), live **Recommend... Settings Advisor**, passive `F3` HUD (including OS VRAM budget warnings), `F4` performance overlay, `F5` diagnostics inspector, and `crash.log` error reporting.
- **`demo/sandbox.hpp` / `.cpp`**: Preloads and manages the built-in scenes (**Boulder**, **Lighting Sandbox** 3/64 emitters, **Two-Room Sandbox** with `0.53°` directional sun, **Cornell Box**, and **Intel New Sponza**) alongside the `F5` Path Tracing & Lighting research UI (integrator selector, one-click `4096-spp` reference progress bar, algorithm toggles, `11` PT debug views, and Direct/Indirect/Combined isolation).
- **`demo/sponza.hpp` / `.cpp`**: Discovers and streams Intel New Sponza packages (`base`, `curtains`, `ivy`, `trees`, `candles`), six authored camera presets, and spatial `8×4×4` candle proxy clusters (`115` LOD-5 wax + `115` LOD-2 `mask = 0x02` flame BLASes).

---

## `src/core/` (Platform, Settings & Telemetry)

- **`window.hpp` / `.cpp`**, **`input.hpp` / `.cpp`**, **`camera.hpp` / `.cpp`**: GLFW window/surface lifecycle, mouse/keyboard input, Reflex PCL click markers, and camera/frustum math.
- **`settings.hpp` / `.cpp`**: INI persistence (`settings.ini`) storing `[Display]`, `[Lighting]`, `[Reconstruction]`, `[Latency]`, and `[Controls]` separately from effective runtime fallback state.
- **`pathtracing_settings.hpp`**, **`spatial_settings.hpp`**, **`denoiser_settings.hpp`**, **`presentation_mode.hpp`**, **`reflex_settings.hpp`**: Option enums, sanitizers, mutual-exclusion resolution (NRD vs. DLSS RR), and aspect-preserving resolution helpers.
- **`upscale_advisor.hpp`**: Non-hardcoded live **Settings Advisor** probing active scenes across both DI and PT presets to recommend monotonic `Quality`, `Balanced`, and `Fastest` configurations.
- **`system_telemetry.hpp` / `.cpp`**: Background `250 ms` polling of system RAM, `VK_EXT_memory_budget` VRAM, engine allocations, and NVML/NVAPI GPU sensors.
- **`vfs.hpp` / `.cpp`**: Windows memory-mapped `engine.pak` reader with automatic loose-file fallback during development.

---

## `src/renderer/` (Vulkan 1.3 Frame Pipeline)

- **`device.hpp` / `.cpp`** & **`vulkan_hooks.hpp`**: Vulkan 1.3 instance/device creation (discrete GPU scoring, mesh shaders, descriptor indexing, scalar block layout, BDA, ray queries, `VK_EXT_memory_budget`, `VK_EXT_full_screen_exclusive`, low-latency/present-timing extensions) routed through Streamline hooks when enabled.
- **`swapchain.hpp` / `.cpp`**: Live Mailbox / Immediate / FIFO switching without restart, two frame-owned visibility/depth/Hi-Z slots, and Win32 NVIDIA Mailbox tear-free pacing (`VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` + pre-present fence sync).
- **`engine.hpp` / `.cpp`** & **`pipeline.hpp` / `.cpp`**: Top-level frame orchestration across geometry/culling, TLAS builds, mutually exclusive lighting modes (`ReSTIR DI`, `4096-spp MC-PT`, `Wavefront ReSTIR PT Enhanced`), optional NRD or DLSS/RR reconstruction, post-reconstruction Sponza candle flame compositing, optional EASU/RCAS spatial upscaling, tone mapping, pre-ImGui Hi-Z finalization, and ImGui.
- **`culling.hpp` / `.cpp`** handle discrete BLAS residency, instance gathering, cached world bounds, batch allocation, compute culling and TLAS updates.
- **`geometry_pass.hpp` / `.cpp`** prepare temporal and lighting inputs, project emitter bounds and record the primary and recovery draws.
- **`occlusion.hpp` / `.cpp`**: Independent previous/frozen depth history and two-pass conservative reverse-Z Hi-Z prediction/recovery.
- **`temporal.hpp` / `.cpp`** & **`temporal_math.hpp`**: Dual-slot HDR, motion, depth, identity, and demand-driven RR/NRD guide targets (`near = 0.01 m`, infinite Reverse-Z), coalesced zero-clear frame setup, and `FrameGpu` uniform packing.
- **`bsdf_math.hpp`** & **`light_alias_math.hpp`**: Shared CPU/test mirrors of Smith height-correlated GGX ($G_2$), Bounded GGX VNDF, O(1) Vose Global Alias Tables, and `32×12×16` Local Alias grids.
- **`mc_pathtrace.hpp` / `.cpp`**: Independent progressive RGBA32f N-bounce Monte Carlo path-traced reference (`1..16` bounces).
- **`restir_pt.hpp` / `.cpp`**, **`restir_pt_math.hpp`**, **`restir_pt_pg.hpp` / `.cpp`**: Full-resolution Wavefront Unified ReSTIR PT Enhanced (`64 B` unified reservoirs, 7-stage wavefront queues, 4 m cell+octant Bounce-2 radix sort, split FP32 temporal reuse, 2-wave Reciprocal CGNS & Disocclusion spatial reuse, fused Duplication+Shade+PG, RR uncorrelated bypass, and fixed `22.0 MiB` 4-lobe vMF ReSTIR-PG grid).
- **`restir_full.hpp` / `.cpp`**, **`restir_full_math.hpp`**, **`restir_math.hpp`**: Phase 5 ReSTIR DI (`48 B` packed surfaces shared with PT, `32 B` reservoirs, `0 MiB` overlap when PT is active).
- **`nrd_denoiser.hpp` / `.cpp`**: Native Vulkan backend for statically linked NVIDIA NRD `v4.18.0` (`RELAX` and `REBLUR`, no NRI, freed to `0 MiB` when inactive or when DLSS RR is active).
- **`reconstruction.hpp` / `.cpp`** & **`reconstruction_settings.hpp`**: Dynamic loader for signature-verified NVIDIA Streamline `2.14.16` / NGX `310.9.16` (Model K DLAA/DLSS SR, Preset F DLSS 4.5 Ray Reconstruction, Reflex, and PCL stats) with Native fallback.
- **`spatial_upscale.hpp` / `.cpp`**: Optional compute EASU/RCAS or Bilinear presentation scaling (`0` bytes VRAM and `0` dispatches when set to `Off (100%)`).
- **`raytracing.hpp` / `.cpp`**: Per-LOD static BLASes, batched compaction, Sponza spatial candle proxy BLASes, and dynamic TLAS updates with Bit-21 identity flags.
- **`gpu_timing.hpp` / `.cpp`** & **`imgui.hpp` / `.cpp`**: Fence-protected demand-driven GPU timestamps with zero-WFI scope aliasing and Dear ImGui Vulkan integration.

---

## `src/scene/` (Assets & ECS)

- **`asset_pool.hpp` / `.cpp`**: Global material/texture slot remapping, `Flame_MAT` (`mask = 0x02`) flagging, emitter emission payload caching, and device-local model and material table uploads.
- **`model.hpp` / `.cpp`** & **`rt_geometry.hpp`**: GLB loader, `vec4`-aligned vertex packing, material-sorted `RtMaterialRun` / `RtGeometryRecord` secondary ray-hit tables, LOD-2 flame proxy selection, and per-LOD BLAS builds.
- **`scene.hpp` / `.cpp`** & **`scene_math.hpp`**: Frame-safe instance/light buffers, previous transforms, and screen-space candle bounds.
- **`meshlet_payload.hpp`**, **`meshlet_builder.hpp`**, **`texture.hpp` / `.cpp`**, **`ecs.hpp` / `.cpp`**: Versioned MLOD v2 meshlet serialization, KTX2/stb_image texture streaming, and ECS Transform/MeshRenderer storage.

---

## `shaders/` (`81` Release Engine SPIR-V + `159` Embedded NRD SPIR-V)

All engine shaders compile offline with `glslc -O --target-env=vulkan1.3` and pack into `engine.pak`:

- **Visibility & Culling**: `cull.comp`, `cull_frustum.glsl`, `shader.task` (with `Flame_MAT` culling), `shader.mesh` / `shader_opaque.mesh`, `shader.frag` / `shader_opaque.frag`, `hiz.comp`, `occlusion_setup.comp`.
- **Shared Geometry, BSDF & RT**: `scene_data.glsl`, `model_records.glsl`, `vis_barycentrics.glsl`, `material_sample.glsl`, `material_eval.glsl`, `light_sampling.glsl`, `prepare_lights.comp`, `bsdf_sampling.glsl`, `ray_cone.glsl`, `ray_visibility.glsl`, `rt_hit_eval.glsl`.
- **Direct Lighting & ReSTIR DI**: `deferred.comp` (+ `deferred_temporal.comp.spv`), `restir_temporal.comp`, `restir_spatial.comp`, `restir_spatial_one.comp`, `restir_shade.comp`, and shared ReSTIR GLSL helpers.
- **Ground-Truth MC Reference**: `mc_pathtrace.comp`.
- **Wavefront ReSTIR PT Enhanced**: `pt_pack_fast_lights.comp`, `pt_wf_gbuffer.comp`, `pt_wf_sun.comp`, `pt_wf_di.comp`, `pt_wf_di_shadow.comp`, `pt_wf_b1_trace.comp`, `pt_wf_b1_nee.comp`, `pt_wf_prefix_sum.comp`, `pt_wf_b2_idx_scatter.comp`, `pt_wf_b2_trace.comp`, `pt_wf_b2_nee.comp`, `pt_wf_slow_replay.comp`, `pt_temporal_prep.comp`, `pt_temporal_vis_resolve.comp`, `pt_temporal_slow.comp`, `pt_spatial_reciprocal.comp`, `pt_spatial_disocclusion.comp`, `pt_spatial_recip_slow.comp`, `pt_spatial_disocc_slow.comp`, `pt_final_shade.comp`, `pt_final_slow.comp`, `pt_pg_resolve.comp` (plus `_nrd`, `_static`, `_general`, and ablation variants).
- **Denoising, Candle Composite & Presentation**: `nrd_compose.comp`, `candle_flame_composite.comp`, `reconstruct.comp`, `spatial_prep.comp`, `spatial_upscale.comp`, `spatial_rcas.comp`, `present.comp` (plus output-emitter variants).

---

## Build, Offline Tools & Packaging

- **`CMakeLists.txt`**, **`cmake/Shaders.cmake`**, **`cmake/Streamline.cmake`**, **`cmake/NRD.cmake`**: Configures the engine, `81` Release SPIR-V shaders, `159` embedded DXC NRD SPIR-V shaders, pinned Streamline `2.14.16` / NRD `v4.18.0`, offline tools, and `16` opt-in `ctest` suites (`VKE_BUILD_TESTS`).
- **`tools/`**: `model_compiler.cpp` (MLOD v2 GLB + embedded KTX2), `sandbox_assets.cpp`, `import_sponza.mjs`, `texture_compiler.cpp`, and `pak_compiler.cpp` (`engine.pak` builder).
- **`package_release.ps1`** builds the `MaksimEngine` and `pak_compiler` targets in Release mode with `VKE_BUILD_TESTS=OFF`. It strips `MaksimEngine.exe`, packs `engine.pak`, and bundles the NVIDIA and MSVC runtimes, license notices, and optional Intel New Sponza assets in a portable ZIP. See the [README](../README.md#release-downloads-v040) for the published v0.4.0 downloads and checksums.

---

## Verification and Limits

### `v0.4.0` Verification Summary (RTX 3090, `3440×1440`, Driver `621.14`)
- **Offline & Build Gates:** `15/15` CTest suites, `81/81` Release engine SPIR-V + `159` NRD SPIR-V (`spirv-val --target-env vulkan1.3`), clean `VKE_BUILD_TESTS=OFF` Release build with zero external MinGW DLL dependencies.
- **GPU Validation & Memory:** `0` engine Vulkan/Synchronization Validation hazards across ReSTIR PT (all `11` debug views + `0.0 MiB` DI↔PT pool overlap), RR, NRD, and Hi-Z (`144/144` exact depth/HDR parity); `0.00 MiB` VRAM drift across a 3-cycle multi-scene/mode/resize memory soak.
- **Quality & Performance:** Detailed unbiasedness (`0.044%–0.134%`), equal-cost (`+7.88` to `+20.54 dB`), dynamic motion (`0.000%` fireflies), temporal stability (`0.01%–0.04%` Sponza boiling), and `3440×1440` Mailbox benchmark tables live in the [Phase 6 Benchmarks & Verification Report](6/task8-optimization-and-verification-report.md).

### Memory Pool Sizing (`3440×1440` Output)
- **ReSTIR PT Enhanced Pool** (64B reservoirs, 16B initial cache, wavefront/sort queues, 80B/px split-temporal rays, dup/stagnancy maps, `22.0 MiB` ReSTIR-PG grid): `1,963.6 MiB` Native · `903.2 MiB` Quality · `696.9 MiB` Balanced · `532.2 MiB` Performance (`0 MiB` when Direct Only is active).
- **ReSTIR DI Pool** (shared 48B surfaces + 32B reservoirs): `907.2 MiB` Native (`0 MiB` reservoir overlap when PT is active).
- **NRD Pool (`RELAX`)**: `746.0 MiB` Native · `332.1 MiB` DLSS Quality (`0 MiB` when Off or when DLSS RR is active).
- **DLSS RR Engine Guides**: `282.2 MiB` Native · `125.6 MiB` RR Quality (`0 MiB` on switchback to Native).

### Coverage Limits
- Automated verification targets a single local Windows 11 **NVIDIA GeForce RTX 3090** baseline (plus a manual `v0.3.1` RTX 5060 4K check). Clean-machine deployment testing, multi-GPU/vendor coverage (Turing/Ada/Blackwell/RDNA/Arc), dynamic LOD temporal stability (Phase 6.1), and the optional Win32 Mailbox 200 FPS cap are tracked in [Future Work](planning/future-work.md).
