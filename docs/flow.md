# Engine Pipeline Flowchart

This diagram illustrates the **`v0.4.1` (Phase 6.1)** frame pipeline shared across **Lighting Sandbox (two rooms)**, **Cornell Box**, **Intel New Sponza (2022)**, and **Large-World (10 km)**. Click the **Fullscreen** button in the top-right corner of the diagram box on GitHub to pan and zoom comfortably.

```mermaid
flowchart TD
    subgraph Init["Initialization"]
        Main["demo/main.cpp"] --> VFS["VFS: engine.pak (143 engine SPIR-V + 11 GLBs + 1 KTX2) or loose files"]
        Main --> Runtime["Streamline SDK or native Vulkan path"]
        Runtime --> Device["Vulkan 1.3 device (vkGetPhysicalDeviceFeatures2 + optional CLAS)"]
        Device --> Targets["Swapchain, geometry slots, HDR, guides, WBOIT, NRD & PT/DI pools"]
        Main --> Assets["MLOD v3 assets (20/24/28 B packed vertices, Castano alpha mips)"]
        Assets --> RTInit["Dual RT init: FAST_TRACE CLAS resident pool + async streaming OR Portable static finest-cut DAG KHR BLAS + Sponza candle proxies"]
        Assets --> Bindless["Device-local ModelRecord, material tables, RtGeometryRecord & textures"]
    end

    subgraph CPU["Frame Scheduling and Input"]
        Targets --> Fence["Wait for reusable frame slot"]
        Fence --> Reflex["Frame token, Reflex options & scheduling sleep"]
        Reflex --> Input["Poll input & PCL pings; update camera, persisted FOV/Quality, transforms & UI"]
        Input --> Acquire["Reconfigure targets if needed; acquire swapchain image"]
        Acquire --> Frame["Gather transforms/bounds, dynamic rayTMax, Infinite Reverse-Z (near 0.01 m), camera-centered clipToPrevClip & LOD-decoupled geometryKey"]
    end

    subgraph Geometry["GPU-Driven Cluster LOD DAG, 2-Pass Hi-Z and Post-GeoPass RT"]
        Frame --> Inst["clod_instances: 5-plane frustum cull & instance classification"]
        Inst --> Trav["clod_traverse: Auto Cluster LOD default (unjittered VP + hysteresis)"]
        Frame --> Lights["prepare_lights: World lights + Global/Local Alias Tables"]
        Trav --> Path{"Hi-Z path"}
        Path -->|"Off / warm-up / unchanged / frozen"| Single["clod_compact -> 3-RasterClass indirect mesh draws (BDA ModelRecord)"]
        Path -->|"Compatible moving or jittered view"| Predict["clod_cull_predict + clod_compact (balanced 2D tile grids > 65,535)"]
        Predict --> Initial["3-RasterClass indirect mesh draws (predicted-visible clusters)"]
        Initial --> CurrentDepth["4-mip fused hiz_fast.comp reverse-Z minimum pyramid"]
        CurrentDepth --> Recover["clod_cull_recover -> 3-RasterClass indirect recovery draws (LOAD)"]
        Single --> Visibility["64-bit R32G32_UINT Visibility Buffer & Infinite Reverse-Z depth"]
        Recover --> Visibility
        Trav --> RTBuild["Post-GeoPass RT: clas_assemble (GPU CBLAS with LOD-bucketed sharing/caching) OR Portable KHR static BLAS"]
        RTInit --> RTBuild
        RTBuild --> TLAS["Zero-copy in-place TLAS update + rtTopologyChanged guard"]
    end

    subgraph Lighting["Lighting Mode Switch (0 MiB Pool Overlap) and WBOIT Blend"]
        Visibility --> ModeLight{"Lighting mode"}
        Lights --> ModeLight
        Bindless --> ModeLight
        TLAS --> ModeLight

        ModeLight -->|"4096-spp MC Reference"| MCPT["mc_pathtrace.comp: vis_barycentrics + Bounded VNDF + Alias/Sun MIS -> RGBA32f"]
        MCPT --> HDR["Linear HDR target (temporal.color)"]

        ModeLight -->|"Direct Only (ReSTIR DI default)"| DirectDI["deferred.comp + ReSTIR DI (vis_barycentrics, material_sample, Hanika+Chiang terminator)"]
        DirectDI --> HDR
        DirectDI --> Guides["Demanded temporal, RR & NRD guides (normal/roughness, viewZ, MV)"]
        DirectDI --> Demod["Optional NRD demodulated diffuse/specular + hitDist"]

        ModeLight -->|"ReSTIR PT Enhanced (100% Internal Res)"| WF1["WF 1: pt_wf_gbuffer (vis_barycentrics + 48B surface + RR/NRD guides + analytic sky MV)"]
        WF1 --> Guides
        WF1 --> WF2["WF 2a Sun (0.53 deg) || WF 2b-RIS (8 / 32-cand RR) -> 1D Shadow (Hanika+Chiang)"]
        WF1 --> WF3["WF 3: Bounce-1 Trace + STBN QMC + lifted ReSTIR-PG vMF -> WF 4 B1 NEE || WF 7 Slow Replay"]
        WF3 --> WF5["WF 5: 4m Cell+Octant Radix Sort + Bounce-2 Trace -> WF 6 B2 NEE"]
        WF2 --> RRSplit{"DLSS 4.5 RR Active?"}
        WF5 --> RRSplit
        RRSplit -->|"No (Native / NRD)"| PTTemp["Split FP32 Temporal Prep (rtTopologyChanged guard) -> Compact Vis & Resolve"]
        PTTemp --> PTSpat["2-Wave Spatial Reuse: Reciprocal CGNS || Disocclusion Pairwise MIS"]
        PTSpat --> PTFinal["Fused Final Shade + Duplication Map + ReSTIR-PG Splat -> PG Resolve"]
        RRSplit -->|"Yes (Uncorrelated 1-spp)"| PTFinal
        PTFinal --> HDR
        PTFinal --> Demod
        PTFinal -.-> HistoryPT["64B PtPackedReservoir ping-pong history + ReSTIR-PG 4-lobe vMF grid"]

        HDR --> WBOITDraw["General AlphaMode::Blend WBOIT: blend.mesh / blend.frag (+ .clas) -> 2x RGBA16F accum/trans (decals + forward PBR translucents)"]
        Visibility --> WBOITDraw
        TLAS --> WBOITDraw
    end

    subgraph Denoise["Denoising, Reconstruction, WBOIT Composite, 4-Stage Flames and Presentation"]
        Demod --> NRDCheck{"Effective NRD (mutually exclusive with RR)"}
        Guides --> NRDCheck
        NRDCheck -->|"RELAX / REBLUR"| NRD["Native Vulkan NRD v4.18.0 + nrd_compose.comp"]
        NRD --> HDR
        HDR --> Mode{"Effective reconstruction"}
        Guides --> SDK
        Guides --> RR
        Mode -->|"DLAA / DLSS K"| SDK["Streamline Model K temporal reconstruction"]
        Mode -->|"DLSS 4.5 RR (preset F)"| RR["Streamline Ray Reconstruction"]
        Mode -->|"Native 100%"| Native["Current HDR directly"]
        Mode -->|"Reduced Native"| Spatial["Bilinear reconstruction"]
        SDK --> WBOITComp["blend_composite.comp: Post-reconstruction WBOIT composite"]
        RR --> WBOITComp
        Native --> WBOITComp
        Spatial --> WBOITComp
        WBOITDraw --> WBOITComp
        WBOITComp --> FlameCull["Sponza 4-Stage GPU Flames: candle_flame_cull (10k AABBs) -> candle_flame_classify"]
        FlameCull --> FlameShade["Dual 1D Indirect: candle_flame_fg (64t compacted) + candle_flame_composite (mirror tiles)"]
        FlameShade --> OptScale["Optional spatial scale: Off (100%) or EASU/RCAS / Bilinear"]
        OptScale --> Display["ACES tone map, clear background & output emitter resolve"]
    end

    subgraph Finish["Hi-Z Finalize, UI, History and Presentation"]
        Display --> FinalDepth["Pre-ImGui compute: 4-mip hiz_fast.comp finalize / F2 freeze capture"]
        Visibility -.-> FinalDepth
        FinalDepth --> UI["Output-resolution F3 HUD, F4 performance, F5 diagnostics & menus"]
        UI --> Submit["Submit frame (aliased timestamps; pre-present sync on Win32 Mailbox)"]
        Submit --> Present["Mailbox / Immediate / FIFO presentation"]
        Submit --> Commit["Commit temporal, PT/DI & depth history snapshots"]
        HistoryPT -.-> Commit
        Commit -.-> Frame
        Present --> Recreate{"Resize or mode recreate?"}
        Recreate -->|"Yes"| Reset["Rebuild affected targets & invalidate history"]
        Reset -.-> Targets
        Recreate -->|"No"| Fence
    end
```

## Key Pipeline Notes

- **GPU-Driven Auto Cluster LOD & 2-Pass Hi-Z:** `clod_instances` → `clod_traverse` (unjittered VP + hysteresis, **`Auto Cluster LOD`** default, persisted `1–10` Geometry Quality) feeds `clod_cull_predict` / `clod_compact` (balanced 2D tile grids scaling past `65,535` tiles) into 3-`RasterClass` indirect mesh draws over BDA `ModelRecord`, followed by 4-mip fused `hiz_fast.comp` and `clod_cull_recover` recovery draws. All VisBuffer decoders share `vis_barycentrics.glsl` (Olano & Greer shifted homogeneous edges) and centralized `material_sample.glsl`.
- **Dual RT Backend & Temporal Stability:** NVIDIA GPUs with `VK_NV_cluster_acceleration_structure` run a resident `FAST_TRACE` CLAS pool with budget-capped async coarse streaming, post-GeoPass GPU `clas_assemble` CBLAS sharing/caching, and `O(1)` `rayQueryGetIntersectionClusterIdNV` hit lookup; non-CLAS GPUs (or `VKE_DISABLE_CLAS=1`) run the Portable Vulkan 1.3 static finest-cut DAG `VK_KHR` fallback with zero inline `vkDeviceWaitIdle` builds and 100% bit-exact LOD 0 parity. Motion uses zero-copy in-place TLAS updates; LOD cuts are decoupled from global history (`geometryKey`, NRD, DLSS-RR, ReSTIR-PG, Hi-Z) while `rtTopologyChanged` disables `PT_NO_PREV_TLAS=1` on RT cut changes.
- **Zero-Overlap Lighting & Shadow-Terminator Mitigation:** `Direct Only (ReSTIR DI)` and `ReSTIR PT Enhanced` share the 48-byte packed surface cache and O(1) light alias tables while completely releasing each other's reservoir and wavefront pools (`0 MiB` overlap). Both PT and DI apply Hanika (2021) + Chiang (2019) + `clodRayMismatchLift` terminator fixes (`shadow_terminator.glsl`). Under **DLSS 4.5 RR**, temporal/spatial PT reservoir reuse is bypassed while boosting initial DI RIS to 32 candidates so neural accumulation receives clean, uncorrelated 1-spp inputs.
- **General WBOIT & 4-Stage GPU Sponza Candle Flames:** `AlphaMode::Blend` models (`skipOpaqueRaster`/`skipRtTlas` for blend-only Sponza assets) draw via `blend.mesh`/`blend.frag` after lighting into `2× R16G16B16A16_SFLOAT` McGuire–Bavoil accum/trans targets (dual-path: surface-hugging decals modulating denoised lighting + free-standing translucents evaluating forward GGX PBR + RT sun shadows + hemisphere ambient) and composite via `blend_composite.comp` after reconstruction. On Sponza with candles enabled, the 4-stage GPU pipeline (`candle_flame_cull` → `candle_flame_classify` → dual 1D indirect `candle_flame_fg` + `candle_flame_composite`) resolves primary and mirror-reflected flames in **`0.63–1.01 ms`** at `3440×1440`.
- **Zero-WFI Scheduling & Presentation:** `temporal::begin_frame` skips redundant guide clears when `pt_wf_gbuffer` overwrites every pixel, GPU timestamps alias adjacent scope boundaries, final `hiz_fast.comp` pyramid construction runs before ImGui, and Win32 NVIDIA Mailbox enforces `VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` with pre-present fence synchronization for zero tearing and zero VBlank stalls.

See [File Architecture](file.md) and [ReSTIR PT Enhanced](rendering/restir_pt.md) for implementation details.
