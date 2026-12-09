# Two-Pass Conservative Hi-Z Occlusion Culling

MaksimEngine uses a two-pass reject-list conservative Hi-Z culling pipeline (adapted from [NVIDIA's two-pass cluster culling](https://github.com/nvpro-samples/vk_lod_clusters/blob/main/docs/raster_twopass_culling.md) without requiring a full-scene depth prepass) to prevent popping during camera motion, object motion, and DLSS sub-pixel jitter.

---

## Frame Paths & Depth Ownership

`occlusion::DepthHistory` tracks the producing jittered view-projection matrix, render extent, model transforms, and raster LOD independently of lighting history. Previous and frozen (`F2`) metadata advance only after graphics submission succeeds.

1. **Hi-Z Off or Warm-Up:** Runs current frustum and backface-cone tests in a single geometry pass and builds the initial depth pyramid.
2. **Unchanged View:** When camera, jitter, transforms, LOD, and extent match the prior submitted pyramid exactly, a single geometry pass tests directly against that pyramid with zero recovery overhead.
3. **Moving or Jittered View (Predict + Recover):**
   - **Pass 1 (Predict):** Projects each meshlet's local AABB through the previous producing camera/jitter and tests against the previous reverse-Z pyramid. Predicted-visible meshlets rasterize immediately; predicted-occluded meshlets append to a GPU recovery list (failing open immediately if the list fills).
   - **Pass 2 (Recover):** Builds the current reverse-Z minimum pyramid from Pass 1's depth, dispatches GPU-indirect recovery tests against the compact reject list, and rasterizes newly revealed meshlets with attachment `LOAD`. Each meshlet rasterizes at most once.

Whole-object compute culling (`cull.comp`, `64`-thread workgroups) handles frustum rejection and LOD selection without whole-object Hi-Z rejection so candidate meshlets are never hidden before recovery.

---

## Conservative Tests, Pre-ImGui Placement & `Flame_MAT` Culling

- **Complete Footprint & Odd-Size Pyramids:** Projected bounds enclose all eight corners of each meshlet's bounding box; near-plane crossings and edge bounds fail open. The nearest reverse-Z depth is tested against the minimum of every overlapped pyramid texel, and `hiz.comp` covers overlapping boundary texels on odd dimensions so the last row/column is never dropped.
- **Pre-ImGui Compute Subchannel (`v0.4.0`):** Final Hi-Z pyramid construction runs on the compute subchannel immediately after `present.comp` and **before** the ImGui graphics render pass, eliminating a redundant graphics-to-compute context switch at frame end.
- **Task-Shader `Flame_MAT` Culling (`v0.4.0`):** When Sponza's output-resolution `candle_flame_composite.comp` is active, `shader.task` discards `Flame_MAT` emissive proxy meshlets before frustum/cone/Hi-Z evaluation so sub-pixel candle flames never alias into the visibility buffer or Hi-Z depth pyramid.
- **Interactive Controls:** Press `9` to toggle Hi-Z culling and `F2` to freeze the culling camera + paired depth pyramid for free-flight inspection. `F5` displays live evaluated, frustum/cone/Hi-Z rejected, deferred, and recovered meshlet counts.

---

## Verification

- **Byte-for-Byte Depth & HDR Parity:** Verified across **`216`** native/odd-target frame pairs (`3440×1440`, `1001×777`, `751×583`, `501×389`, all 6 LODs, movement, abrupt turns, and injected reject-list overflow) plus **`144`** DLSS Quality jittered pairs — matching Hi-Z-off hardware depth and linear HDR byte-for-byte with exact CPU-to-GPU pyramid parity at every mip.
- **Synchronization Validation:** Passed CPU unit tests (`hiz_history` in `ctest`) and forced Vulkan Synchronization Validation with **`0` engine errors or hazards**.
