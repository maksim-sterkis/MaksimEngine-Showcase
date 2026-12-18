# Engine Pipeline Flowchart

This diagram illustrates the **Phase 6.1 Task 1** frame pipeline shared across Boulder, Lighting Sandbox, Two-Room Sandbox, Cornell Box, and Intel New Sponza (2022). Click the **Fullscreen** button in the top-right corner of the diagram box on GitHub to pan and zoom comfortably.

```mermaid
flowchart TD
    subgraph Init["Initialization"]
        Main["demo/main.cpp"] --> VFS["VFS: engine.pak or loose files"]
        Main --> Runtime["Streamline SDK or native Vulkan path"]
        Runtime --> Device["Vulkan 1.3 device and dispatch hooks"]
        Device --> Targets["Swapchain, geometry slots, HDR, guides, NRD and PT/DI pools"]
        Main --> Assets["Preloaded Boulder, Sandbox, Two-Room, Cornell, and Sponza GLBs"]
        Assets --> BLAS["Six LOD BLAS + Sponza LOD-5 wax & LOD-2 flame proxy BLASes"]
        Assets --> Bindless["Device-local model and material tables, RtGeometryRecord and textures"]
    end

    subgraph CPU["Frame Scheduling and Input"]
        Targets --> Fence["Wait for reusable frame slot"]
        Fence --> Reflex["Frame token, Reflex options & scheduling sleep"]
        Reflex --> Input["Poll input & PCL pings; update camera, transforms, UI"]
        Input --> Acquire["Reconfigure targets if needed; acquire swapchain image"]
        Acquire --> Frame["Gather transforms and scene bounds, set ray range and infinite Reverse-Z projection"]
    end

    subgraph Geometry["Culling and Visibility"]
        Frame --> Cull["Five-plane object frustum culling (64t) & LOD selection (Force LOD 0 default)"]
        Cull --> TLAS["Update/cache current & previous TLAS snapshots"]
        Frame --> Lights["Prepare world lights + Global/Local Alias Tables"]
        BLAS --> TLAS
        Cull --> Path{"Hi-Z path"}
        Path -->|"Off / warm-up / unchanged / frozen"| Single["Single geometry pass (culls Flame_MAT when candle composite active)"]
        Path -->|"Compatible moving or jittered view"| Predict["Predict visibility against previous producing-camera depth"]
        Predict --> Initial["Raster predicted-visible meshlets; queue deferred meshlets"]
        Initial --> CurrentDepth["Build current reverse-Z minimum pyramid"]
        CurrentDepth --> Recover["GPU indirect recovery test & raster with attachment LOAD"]
        Single --> Visibility["64-bit R32G32_UINT Visibility Buffer & Reverse-Z depth"]
        Recover --> Visibility
    end

    subgraph Lighting["Lighting Mode Switch (0 MiB Pool Overlap Between DI and PT)"]
        Visibility --> ModeLight{"Lighting mode"}
        Lights --> ModeLight
        Bindless --> ModeLight
        TLAS --> ModeLight

        ModeLight -->|"4096-spp MC Reference"| MCPT["mc_pathtrace.comp: Bounded VNDF + Alias/Sun MIS -> RGBA32f Accum"]
        MCPT --> HDR["Linear HDR target (temporal.color)"]

        ModeLight -->|"Direct Only (ReSTIR DI / Boulder)"| DirectDI["deferred.comp + ReSTIR DI (48B surface, 32B reservoir)"]
        DirectDI --> HDR
        DirectDI --> Guides["Demanded temporal, RR & NRD guides (normal/roughness, viewZ, MV)"]
        DirectDI --> Demod["Optional NRD demodulated diffuse/specular + hitDist"]

        ModeLight -->|"ReSTIR PT Enhanced (100% Internal Res)"| WF1["WF 1: pt_wf_gbuffer (48B surface + RR/NRD guides + analytic sky MV)"]
        WF1 --> Guides
        WF1 --> WF2["WF 2a Sun (0.53 deg) || WF 2b-RIS (8 / 32-cand RR) -> 1D Shadow"]
        WF1 --> WF3["WF 3: Bounce-1 Trace + STBN QMC + PG vMF -> WF 4 B1 NEE || WF 7 Slow Replay"]
        WF3 --> WF5["WF 5: 4m Cell+Octant Radix Sort + Bounce-2 Trace -> WF 6 B2 NEE"]
        WF2 --> RRSplit{"DLSS 4.5 RR Active?"}
        WF5 --> RRSplit
        RRSplit -->|"No (Native / NRD)"| PTTemp["Split FP32 Temporal Prep -> Compact Temporal Vis & Resolve"]
        PTTemp --> PTSpat["2-Wave Spatial Reuse: Reciprocal CGNS || Disocclusion Pairwise MIS"]
        PTSpat --> PTFinal["Fused Final Shade + Duplication Map + ReSTIR-PG Splat -> PG Resolve"]
        RRSplit -->|"Yes (Uncorrelated 1-spp)"| PTFinal
        PTFinal --> HDR
        PTFinal --> Demod
        PTFinal -.-> HistoryPT["64B PtPackedReservoir ping-pong history + ReSTIR-PG 4-lobe vMF grid"]
    end

    subgraph Denoise["Denoising, Reconstruction, Candle Composite and Presentation"]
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
        SDK --> FlameComp["Optional candle_flame_composite.comp: Output-res 4x->16x SSAA Primary + Mirror-Reflected Flames"]
        RR --> FlameComp
        Native --> FlameComp
        Spatial --> FlameComp
        FlameComp --> OptScale["Optional spatial scale: Off (100%) or EASU/RCAS / Bilinear"]
        OptScale --> Display["ACES tone map, clear background & output emitter resolve"]
    end

    subgraph Finish["Hi-Z Finalize, UI, History and Presentation"]
        Display --> FinalDepth["Pre-ImGui compute: Finalize Hi-Z pyramid / F2 freeze capture"]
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

- **Zero-Overlap Lighting Pools:** `Direct Only (ReSTIR DI)` and `ReSTIR PT Enhanced` share the 48-byte packed primary surface cache and O(1) light alias tables while completely releasing each other's reservoir and wavefront pools (`0 MiB` overlap).
- **Wavefront ReSTIR PT & RR Policy:** Primary path tracing runs in coherent wavefront stages (`WF 1..7`) with 4 m cell+octant radix-sorted Bounce-2 rays and isolated slow-tail replay for multi-bounce specular chains. Native and NRD paths run full split FP32 temporal reuse and 2-wave concurrent Reciprocal CGNS / Disocclusion spatial reuse. Under **DLSS 4.5 RR**, temporal/spatial reservoir reuse is bypassed while boosting initial DI RIS to 32 candidates (retaining ReSTIR-PG and Bitterli initial visibility) so neural accumulation receives clean, uncorrelated 1-spp inputs.
- **Output-Resolution Candle Flame Composite:** On Sponza with candles enabled, `shader.task` culls flame meshlets from the internal G-buffer, and `candle_flame_composite.comp` traces adaptive `4×→16×` SSAA primary flames and tile-detected exact-mirror Fresnel reflections against TLAS `mask = 0x02` LOD-2 flame proxies after reconstruction.
- **Zero-WFI Scheduling & Presentation:** `temporal::begin_frame` skips redundant guide clears when `pt_wf_gbuffer` overwrites every pixel, GPU timestamps alias adjacent scope boundaries to avoid pipeline flushes, final Hi-Z pyramid construction runs on the compute subchannel before ImGui, and Win32 NVIDIA Mailbox enforces `VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` with pre-present fence synchronization for zero tearing and zero VBlank stalls.

See [File Architecture](file.md) and [ReSTIR PT Enhanced](rendering/restir_pt.md) for implementation details.
