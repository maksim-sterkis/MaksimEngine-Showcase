# Two-Pass Conservative Hi-Z Occlusion Culling (`v0.4.1`)

MaksimEngine uses a two-pass reject-list conservative Hi-Z culling pipeline (adapted from [NVIDIA's two-pass cluster culling](https://github.com/nvpro-samples/vk_lod_clusters/blob/main/docs/raster_twopass_culling.md) without requiring a full-scene depth prepass) to prevent popping during camera motion, object motion, DLSS sub-pixel jitter, and Phase 6.1 **Auto Cluster LOD** transitions across multi-kilometer billion-triangle worlds (`v0.4.1`, December 18, 2026).

- **Related:** [Phase 6.1 Large-World Benchmarks](../phase-6.1/task-7-benchmarks.md) · [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md) · [Temporal Foundation](temporal_foundation.md)

---

## Frame Paths, GPU Pre-Culling & Depth Ownership

`occlusion::DepthHistory` tracks the producing jittered view-projection matrix, render extent, model transforms, and raster LOD independently of lighting history. Previous and frozen (`F2`) metadata advance only after graphics submission succeeds.

1. **Off or warming up** — Frustum and cone tests remain active. The first frame with Hi-Z enabled builds the initial pyramid.
2. **Unchanged sample** — If camera, jitter, transforms, raster cut and extent match, a single geometry pass tests against the preceding submitted pyramid.
3. **Motion or changed jitter** — Prediction projects each cluster sphere through the camera and jitter that produced the previous pyramid. Visible clusters draw immediately. Occluded candidates enter a compact recovery list. Overflow draws the affected clusters immediately. The GPU builds a current minimum pyramid, retests the deferred candidates and draws newly revealed clusters with attachment loads. Each cluster draws at most once.

Before prediction, **GPU instance pre-culling** filters off-screen instances and builds **balanced 2D tile grids** that scale cleanly beyond Vulkan's `65,535` 1D workgroup limit (verified at **`65429×28` = `1,832,005` Auto tiles** on the 1.067B Large-World scene). `clod_traverse.comp` then selects the MLOD v3 cut (`meshoptimizer v1.3` + `clusterlod.h`) using the unjittered camera-relative view-projection, display focal length, `geometryQuality` (`1–10`, default `8` = `1.00 px`), and per-instance group history (invalidated on camera cuts, `F2` freeze transitions, and quality/LOD changes). This selection retains off-screen geometry independently of depth, and fixed/manual cuts use the same draw queues. `clod_cull_predict.comp` and `clod_cull_recover.comp` operate on 32-candidate tiles stored in `DEVICE_LOCAL` memory, and a 3-stage parallel deterministic scan (`clod_compact.comp`) preserves source order across the **3-`RasterClass` indirect draw queues** (Opaque, Two-Sided, and AlphaMask/Mixed). **`AlphaMode::Blend`** meshes bypass the opaque/masked visibility queues and route into mesh-shader McGuire–Bavoil **WBOIT** (`blend::record_draw` → post-NRD/DLSS/RR `blend_composite.comp`).

---

## Conservative Tests, Pre-ImGui Placement, `Flame_MAT` Culling & Controls

- **Infinite Reverse-Z** uses four side planes and one near plane (`near = 0.01 m`). Both culling shaders skip occlusion for bounds crossing the near plane and use `nearest < farthest * (1 - 1e-4)`. A clear depth of zero leaves geometry visible. The relative margin scales with distance, enabling exact `5–10 km` distant occlusion rejections without depth-precision collapse.
- **Projected footprint & rapid-turn fallback** — Bound the displacement from the projected sphere center using the clip matrix rows and minimum positive W. Add a 1.5-pixel guard and clip to the viewport. Every overlapping texel must occlude the nearest possible depth. On rapid camera turns (`length(fwdDelta) * focalY_render > renderHeight * 0.125`), the CPU sets the `wideSweep` config bit so prediction falls back to enclosing clip intervals, a coarser mip, and skips footprints touching the previous viewport edge (avoiding cross-pass depth-tie inversions), while recovery keeps the tight current-view test.
- **4-Mip Fast Pyramid (`hiz_fast.comp`)** — For divisible-by-16 render extents (e.g., `3440×1440`, `1280×720`), `hiz_fast.comp` reduces the first 4 mips in a single shared-memory dispatch with bit-exact parity against `hiz.comp`; remaining mips and odd dimensions use `hiz.comp`, which includes overlapping edge texels to preserve the last row and column.
- **Pre-ImGui Compute Subchannel:** Final Hi-Z pyramid construction runs on the compute subchannel immediately after `present.comp` and **before** the ImGui graphics render pass, eliminating a redundant graphics-to-compute context switch at frame end.
- **Candle flame culling & Task 6 4-stage flame pipeline** — When Sponza's output-resolution **4-stage flame pipeline** (`candle_flame_cull` + `candle_flame_classify` + dual 1D indirect `candle_flame_fg` 64t compacted + `candle_flame_composite` mirror tiles, **`0.63–1.01 ms`**, saving **`2.08–3.57 ms`** vs. `v0.4.0`) is active, `clod_cull_predict.comp` discards `Flame_MAT` emissive proxy meshlets before frustum/cone/Hi-Z evaluation so sub-pixel candle flames never alias into the visibility buffer or Hi-Z depth pyramid.
- **Interactive Controls & `F5` Diagnostics (`v0.4.1`):**
  - Hi-Z, frustum, and cone culling checkboxes live exclusively in **`F5 → Geometry and culling`** (alongside `LOD mode` [`Auto` / `Force LOD 0..5`], the `1–10` Geometry quality slider + Reset, `7` geometry debug views, and the `F2` freeze checkbox). Legacy debug hotkeys (`9`, `7`/`8`, `0`/`1–6`, `T`, `Y`, `F1`/`M`) were removed in `v0.4.1`; **`F2`** remains the active freeze-culling hotkey for free-flight inspection of the frozen camera and paired depth pyramid.
  - Collapsible **`Occlusion & tiles`** (live evaluated, frustum/cone/Hi-Z rejected, deferred, recovered meshlet counts, and 2D tile grid dimensions) and **`Infinite Reverse-Z`** (depth range & Hi-Z mip probe diagnostics) panels provide real-time inspection in `F5 → Geometry and culling`.

---

## Verification (`v0.4.1`)

- **1.067B Large-World (`Task 7`, `75,894` instances):** Passed **`8/8`** exact Hi-Z parity captures across camera sweeps with **`43k–190k`** distant (`5–10 km`) occlusion rejections and **`0` recovery/tile overflows** (`65429×28` = `1,832,005` balanced Auto tiles).
- **Sponza (`32.4M` tris):** Standard and fine Auto cuts matched all **`144/144`** depth, linear HDR, and pre-cull selection captures with Hi-Z disabled vs. enabled across 6 camera presets (stationary, moving, shifted jitter, rapid turns, and injected recovery exhaustion). Native `3440×1440` Sponza Auto raster measures **`0.596 ms` static / `0.641 ms` pan**.
- **Boulder:** All six fixed levels matched across `216` native and odd-size frame pairs (`3440×1440`, `1001×777`, `751×583`, `501×389`), plus `144` jittered DLSS Quality pairs.
- **Automated & Validation Suites:** Passed **`23/23`** `ctest` unit suites (including `hiz_history`), **`143/143`** `spirv-val` shader checks, and forced Vulkan Synchronization Validation with **`0` engine errors or hazards**. See [Phase 6.1 Large-World Benchmarks](../phase-6.1/task-7-benchmarks.md) and [Phase 6.1 Final Release Verification](../phase-6.1/task-8.md).
