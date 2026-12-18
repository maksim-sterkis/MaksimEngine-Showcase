# Two-Pass Conservative Hi-Z Occlusion Culling

MaksimEngine uses a two-pass reject-list conservative Hi-Z culling pipeline (adapted from [NVIDIA's two-pass cluster culling](https://github.com/nvpro-samples/vk_lod_clusters/blob/main/docs/raster_twopass_culling.md) without requiring a full-scene depth prepass) to prevent popping during camera motion, object motion, and DLSS sub-pixel jitter.

---

## Frame Paths & Depth Ownership

`occlusion::DepthHistory` tracks the producing jittered view-projection matrix, render extent, model transforms, and raster LOD independently of lighting history. Previous and frozen (`F2`) metadata advance only after graphics submission succeeds.

1. **Off or warming up** — Frustum and cone tests remain active. The first frame with Hi-Z enabled builds the initial pyramid.
2. **Unchanged sample** — If camera, jitter, transforms, raster cut and extent match, a single geometry pass tests against the preceding submitted pyramid.
3. **Motion or changed jitter** — Prediction projects each cluster sphere through the camera and jitter that produced the previous pyramid. Visible clusters draw immediately. Occluded candidates enter a compact recovery list. Overflow draws the affected clusters immediately. The GPU builds a current minimum pyramid, retests the deferred candidates and draws newly revealed clusters with attachment loads. Each cluster draws at most once.

Before prediction, `clod_traverse.comp` selects the MLOD v3 cut using the unjittered camera-relative view-projection, display focal length and per-instance group history (invalidated on camera cuts, `F2` freeze transitions, and Fine-preset toggles). This selection retains off-screen geometry independently of depth. Fixed and legacy cuts use the same draw queues. `clod_cull_predict.comp` and `clod_cull_recover.comp` operate on 32-candidate tiles stored in `DEVICE_LOCAL` memory, and a 3-stage parallel deterministic scan (`clod_compact.comp`) preserves source order in each of the three indirect draw queues for single-sided opaque, double-sided opaque, and masked or mixed materials.

---

## Conservative Tests, Pre-ImGui Placement & `Flame_MAT` Culling

- **Infinite Reverse-Z** uses four side planes and one near plane. Both culling shaders skip occlusion for bounds crossing the near plane and use `nearest < farthest * (1 - 1e-4)`. A clear depth of zero leaves geometry visible. The relative margin scales with distance.
- **Projected footprint & rapid-turn fallback** — Bound the displacement from the projected sphere center using the clip matrix rows and minimum positive W. Add a 1.5-pixel guard and clip to the viewport. Every overlapping texel must occlude the nearest possible depth. On rapid camera turns (`length(fwdDelta) * focalY_render > renderHeight * 0.125`), the CPU sets the `wideSweep` config bit so prediction falls back to enclosing clip intervals, a coarser mip, and skips footprints touching the previous viewport edge (avoiding cross-pass depth-tie inversions), while recovery keeps the tight current-view test.
- **4-Mip Fast Pyramid (`hiz_fast.comp`)** — For divisible-by-16 render extents (e.g., `3440×1440`, `1280×720`), `hiz_fast.comp` reduces the first 4 mips in a single shared-memory dispatch with bit-exact parity against `hiz.comp`; remaining mips and odd dimensions use `hiz.comp`, which includes overlapping edge texels to preserve the last row and column.
- **Pre-ImGui Compute Subchannel (`v0.4.0`):** Final Hi-Z pyramid construction runs on the compute subchannel immediately after `present.comp` and **before** the ImGui graphics render pass, eliminating a redundant graphics-to-compute context switch at frame end.
- **Candle flame culling** — When Sponza's output-resolution `candle_flame_composite.comp` is active, `clod_cull_predict.comp` discards `Flame_MAT` emissive proxy meshlets before frustum/cone/Hi-Z evaluation so sub-pixel candle flames never alias into the visibility buffer or Hi-Z depth pyramid.
- **Interactive Controls:** Press `9` to toggle Hi-Z culling and `F2` to freeze the culling camera + paired depth pyramid for free-flight inspection. `F5` displays live evaluated, frustum/cone/Hi-Z rejected, deferred, and recovered meshlet counts.

---

## Verification

- **Sponza** — Standard and fine Auto cuts each matched all 144 depth, linear HDR and pre-cull selection captures with Hi-Z disabled and enabled. Six camera presets cover stationary and moving views, shifted jitter, rapid turns and injected recovery exhaustion.
- **Boulder** — All six fixed levels matched across 216 native and odd-size frame pairs at 3440×1440, 1001×777, 751×583 and 501×389. The earlier DLSS Quality verification covered another 144 jittered pairs.
- **Synchronization Validation:** Passed CPU unit tests (`hiz_history` in `ctest`) and forced Vulkan Synchronization Validation with **`0` engine errors or hazards**.
