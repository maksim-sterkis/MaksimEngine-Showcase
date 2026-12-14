# Phase 6.1 Research: Infinite Reverse-Z, SDK Verification, VisBuffer Barycentrics & Large-World Precision

This document audits every file, shader, and third-party SDK header (NVIDIA NRD `v4.18.0` and NVIDIA Streamline `2.14.16`) involved in upgrading MaksimEngine from its `v0.4.0` finite `0.01–1000 m` Reverse-Z baseline (`36a9746`) to **Infinite Reverse-Z**, camera-centered projection/reprojection math, scale-normalized homogeneous VisBuffer barycentrics, and a dedicated `0.05 m → 10 km` stress benchmark.

---

## 1. Complete Codebase Precision Inventory

Build configuration enforces `GLM_FORCE_DEPTH_ZERO_TO_ONE` (`CMakeLists.txt:7, 26` — note duplicate define to clean up), `VK_FORMAT_D32_SFLOAT` (`src/renderer/swapchain.cpp:264-270`), depth clear `0.0f` (`src/renderer/engine.cpp:661`), and `VK_COMPARE_OP_GREATER` (`src/renderer/pipeline.cpp:84`).

### 1.1 Projection Matrix & `FrameGpu`
- `src/renderer/temporal.hpp:13-19`: `defaultNearPlane = 0.01f`, `defaultFarPlane = 1000.0f`.
- `demo/main.cpp:2458-2459` & `:2532-2533`: `glm::perspective(fov, aspect, farPlane, nearPlane); projection[1][1] *= -1;`.
- `src/renderer/temporal.hpp:31-46` & `shaders/temporal_frame.glsl:7-27`: `FrameGpu` (`736 B`) currently omits `projection`, `previousProjection`, `nearPlane`, `rayTMax`, `hizRelEps`, and `curViewToPrevView`.
- `temporal_math.hpp:51` (`jitter_projection`): adds `offset * row3`, which remains exact under infinite Reverse-Z because row 3 is still `(0, 0, -1, 0)`.

### 1.2 Frustum Plane Extraction — Confirmed `NaN` Bug at `cull.comp:96`
- **`shaders/cull.comp:87-102` (BLOCKING NaN BUG):** Extracts 6 planes (`planes[4] = row2(cullMvp)`, `planes[5] = row3 - row2`) and runs `planes[p] /= length(planes[p].xyz);` with **no zero-length guard**. Under infinite Reverse-Z (`P[2][2] = 0, P[3][2] = n`), row 2 of `P * V * M` is `(0, 0, 0, n)`, so `length(planes[4].xyz) == 0` → `(NaN, NaN, NaN, +Inf)`.
- **`shaders/shader.task:97, 186-195, 214-222`:** Guards `len > 1e-12` (avoiding NaN) but wastes a shared-memory `vec4` and loop iteration per meshlet on the degenerate far plane.
- **Fix:** Switch both `cull.comp` and `shader.task` (and new `clod_cull_*.comp`) to **5 planes** (`left, right, bottom, top, near = row3 - row2`). Also fix `shaders/cull.comp:159` which hardcodes `tan(radians(45.0) * 0.5)` instead of deriving `1.0 / abs(P[1][1])`.

### 1.3 Hi-Z Depth Bias Bugs
- **`shaders/shader.task:131`:** `return nearest < farthest - 1e-6;`. Under infinite Reverse-Z ($z_{\text{ndc}} = n / z_{\text{view}}$), at $n = 0.01\text{ m}$ and $z_{\text{view}} \ge 10\text{ km}$, $z_{\text{ndc}} \le 10^{-6}$, silently **disabling Hi-Z culling beyond 10 km** (and beyond 1 km if $n = 0.001\text{ m}$).
- **`shaders/cull.comp:140` (MISSED IN ORIGINAL ROADMAP):** `if (maxZ < minDepth)` has **zero depth bias**, allowing 1–2 ULP false culling on coplanar AABBs, and `:122` lacks the `clip.z > clip.w` near-plane guard used by `shader.task:109`.
- **`shaders/hiz.comp:44, 98`:** `R32_SFLOAT` min-reduction from `D32_SFLOAT` preserves full FP32 exponent range down to `~1e-38` — 100% compatible with infinite Reverse-Z.
- **Fix:** Adopt relative Hi-Z bias `nearest < farthest * (1.0 - relEps)` (e.g., `relEps = 1e-4`; when `farthest == 0.0` sky, `nearest < 0.0` is automatically `false`) and add `clip.z > clip.w` in `cull.comp`.

### 1.4 All `inverse(VP)` World-Space Unprojection & `clipToPrevClip` Cancellation Sites
All 4 GPU sites below compute `nearWorld = inverse(VP) * vec4(ndc, 1, 1); dir = nearWorld.xyz / nearWorld.w - cameraPosition.xyz`, losing $\log_2(\|\text{camPos}\| / n)$ mantissa bits out of 24 (**13.3 bits lost at `100 m`**, **16.6 bits lost at `1 km`** with `n = 0.01 m`):
1. `shaders/temporal_frame.glsl:42-56` (`temporalSkyMotion`, called by `deferred.comp`, `pt_initial.comp:133`, `pt_wf_gbuffer.comp:106`).
2. `shaders/candle_flame_composite.comp:78, 279-286, 296-297` (`s_invVP = inverse(frame.viewProjection)`).
3. `shaders/deferred.comp:293-295` (`foliageVisibilityAudit`).
4. `shaders/deferred.comp:713-715` (Task 1 primary RT audit).
5. **Existing CPU Bug — `src/renderer/reconstruction_settings.hpp:67-69`:**
   `clip_to_previous` computes `sdk_projection(previousVP) * glm::inverse(sdk_projection(currentVP))` in world space — contradicting NVIDIA's own `sl_matrix_helpers.h:135-170` (`calcCameraToPrevCamera`), which warns against inverting world-space `VP` due to FP32 translation cancellation!

**Exact Translation-Free Replacement (zero `inverse(mat4)`, zero `cameraPosition` subtraction):**
```glsl
// Column-major P (unjittered or jittered, Vulkan Y-flipped, P[2][3] == -1):
vec3 dirView = vec3((ndc.x + P[2][0]) / P[0][0], (ndc.y + P[2][1]) / P[1][1], -1.0);
vec3 rayDir  = normalize(transpose(mat3(frame.view)) * dirView);
float tNear  = nearPlane * length(dirView);
```
For `temporalSkyMotion`, precompute CPU `mat3 curViewToPrevView = (view == prevView) ? mat3(1.0) : mat3(prevView) * transpose(mat3(view))` → **bit-exact `vec2(0.0)`** when static and zero world-translation cancellation. For Streamline `clipToPrevClip`, compute camera-centered `prevSdkProj * camToPrevCam * invCurSdkProj` with `camDelta = mat3(prevView) * (curCamPos - prevCamPos)`.

### 1.5 Hardcoded `1000.0` Ray `tMax` Sites (31) vs. NRD Sun-Miss Sentinels (5)
- **31 hardcoded `1000.0` ray-query `tMax` literals across 13 shaders** (replace with unified dynamic `frame.cameraParams.y` = `rayTMax`, computed from scene AABB diagonal + camera distance, e.g., `clamp(max(1000.0f, sceneDiag * 4.0f + distToCenter * 2.0f), 1000.0f, 1e6f)`):
  - `candle_flame_composite.comp:126, 203`
  - `deferred.comp:193, 297, 632, 719, 754`
  - `mc_pathtrace.comp:227, 644`
  - `pt_common.glsl:941, 945, 948, 960, 964, 967, 1246`
  - `pt_initial.comp:644, 646, 1009, 1079`
  - `pt_shift.glsl:293, 415, 497, 911, 1101`
  - `pt_temporal_vis_resolve.comp:131`
  - `pt_wf_b1_nee.comp:374` · `pt_wf_b1_trace.comp:104`
  - `pt_wf_b2_nee.comp:41, 179` · `pt_wf_b2_pure_trace.comp:36` · `pt_wf_b2_trace.comp:51`
  - `pt_wf_pure_trace.comp:31` · `pt_wf_slow_replay.comp:140, 154, 300, 364, 634`
- **5 NRD sun-miss `hitDist = 100.0` sentinels (`deferred.comp:201, 576`, `pt_common.glsl:972`, `pt_initial.comp:520`, `pt_wf_sun.comp:74, 85`):** Keep **decoupled** from `rayTMax` (parameterize as `sunMissHitDist`), because feeding `1e5` into NRD REBLUR/SIGMA hit-distance normalization distorts penumbra/specular hit-distance scaling.
- **ReSTIR-PG spatial hash cell ceiling (`src/renderer/restir_pt_pg.hpp:149`):** `level` is clamped to `[-4, 3]` (max cell `8 m`), which will heavily hash-collide at `1–10 km` in large-world vistas — lift max level to `8–10` (`256–1024 m`).

---

## 2. Local SDK Verification: NVIDIA NRD `v4.18.0` & Streamline `2.14.16`

### 2.1 NVIDIA NRD `v4.18.0` (MathLib `v11`) — **Natively Supported (Zero NaN)**
Verified directly in `.cache/nrd/src-nrd-v4.18.0/NRD-4.18.0/` and `.cache/nrd/src-mathlib-v11/MathLib-11/`:
- `Include/NRDSettings.h:97`: Explicitly documents `INF far plane is supported`.
- `MathLib-11/Guts/f32.h:1831-1836` (`IsProjectionValid`): Comments `// Do not check a22 to allow reverse infinite projections`.
- `MathLib-11/ml.h:735-779` (`MvpToPlanes`) & `:1029-1133` (`DecomposeProjection`): Guards zero-length far normal via `max(0, 1e-7)`, correctly detects `bReversed = true` for all $n > 0$, recovers exact `fNearZ = +n`, and replaces the zero-normal far plane without NaN.
- `InstanceImpl.cpp:386-433`: Strips camera translation internally (`camera relative`) and inverts `m_ViewToClip` cleanly ($\det(P) = f_x f_y n \ne 0$).
- `ml.hlsli:649` & `RELAX_Common.hlsli:66-96`: Reconstruct view/world positions purely from `gFrustum` + `IN_VIEWZ` — never unproject hardware depth.
- **Range Invariant:** `Common.hlsli:254` defines `IsInDenoisingRange(z) = (z < gDenoisingRange)`. Enforce `rayTMax <= denoisingRange < NRD_SKY_VIEWZ` (`nrd_denoiser.cpp:776` `denoisingRange = max(50000.0f, rayTMax * 1.1f)`, `nrd_common.glsl:5` `NRD_SKY_VIEWZ = max(1e6f, denoisingRange * 10.0f)`).

### 2.2 Streamline `2.14.16` (DLSS SR `preset K` & DLSS 4.5 RR `preset F`) — **Compatible With 3 Rules**
Verified directly in `.cache/streamline/2.14.16/sdk/include/{sl_consts.h,sl_matrix_helpers.h}` and PDF guides:
1. **Exact Finite Matrix Inverse:** For infinite Reverse-Z $P$ (`P[2][2] = 0, P[3][2] = n, P[2][3] = -1, P[3][3] = 0`), $\det(P) = -f_x f_y n \ne 0$, so `clipToCameraView`, `clipToPrevClip`, and `prevClipToClip` are exact and finite. Fix `reconstruction_settings.hpp:67-69` to compute `clipToPrevClip` camera-centered per `sl_matrix_helpers.h:135-170`.
2. **Finite `cameraFar` Sentinel (`sl_consts.h:219`, `reconstruction.cpp:767`):** Never pass `INFINITY` or `FLT_MAX`; pass a finite scene-scaled sentinel (`farSentinel = max(1e5f, rayTMax)`). Hardware depth (`D32_SFLOAT`, `depthInverted = eTrue`, sky = `0.0f`) is explicitly endorsed by `DLSS-RR Integration Guide.pdf` §3.4.7.
3. **Why We DROP `1 mm` (`0.001 m`) Default Near Plane (`sl_consts.h:245-255`):**
   - Under inverted infinite Reverse-Z, Streamline computes `lin_depth = 1 / depth = viewZ / near` and compares `|lin_depth_1 - lin_depth_2| >= minRelativeLinearDepthObjectSeparation` (default `40.0f`), equivalent to `|viewZ_1 - viewZ_2| >= 40 * near`:
     - At `near = 0.01 m`: **`0.40 m`** separation threshold (clean for indoor + outdoor scenes).
     - At `near = 0.001 m`: **`0.04 m` (4 cm)** — **10× more sensitive**, risking false disocclusion resets on shallow overlapping geometry!
   - Furthermore, FP32 Reverse-Z relative precision is **constant across decades** ($\sim 1.5 \times 10^{-7}\text{ m}$ at `1 m`, `0.015 mm` at `100 m` at `near = 0.01 m`); shrinking `near` 10× yields **zero** extra depth precision while increasing near-plane straddling. **Keep `near = 0.01 m` default** (optionally allowing down to `0.005 m` with scaled separation threshold only if explicitly needed).

---

## 3. Shared `shaders/vis_barycentrics.glsl`: Fixing `clip.w <= 0` & Sky-Hole Bugs

All 4 duplicated VisBuffer decoders (`deferred.comp:377-467`, `pt_wf_gbuffer.comp:183-256`, `mc_pathtrace.comp:350-424`, `pt_initial.comp:202-277`) divide `clip.xy / clip.w` *before* evaluating barycentrics. When a hardware-clipped triangle has 1–2 vertices behind the eye plane (`clip.w <= 0`), `clip.xy / clip.w` produces `±Inf`/`NaN` or `±10^7` NDC, blowing up `dUVdx/dUVdy` and triggering **sky/black-hole cutouts** in `mc_pathtrace.comp:361, 377` (`storeBackground`) and `pt_initial.comp:213, 229` (`storeEmptyPtPixel`)!

### Exact Replacement: Scale-Normalized Shifted 2D Homogeneous Edge Equations (Olano & Greer 1997)
Unify all 4 shaders onto `shaders/vis_barycentrics.glsl` (**zero divisions by `clip.w`**, **5 fewer divisions total**, algebraically exact for `clip.w > 0`, `clip.w == 0`, AND `clip.w < 0`):

```glsl
// 1. Scale-normalize homogeneous coords so max(|clip.w|) == 1.0
//    Prevents w^2 * det underflow (~3.4e-11 at 1 cm) and overflow at 100 km.
float invScale = 1.0 / max(max(abs(clip0.w), abs(clip1.w)), max(abs(clip2.w), 1e-20));
vec4 c0 = clip0 * invScale, c1 = clip1 * invScale, c2 = clip2 * invScale;

// 2. Shift relative to pixel NDC p: Q_i = c_i.xy - p * c_i.w
vec2 q0 = c0.xy - p * c0.w;
vec2 q1 = c1.xy - p * c1.w;
vec2 q2 = c2.xy - p * c2.w;

// 3. Unnormalized perspective-correct barycentrics
float w0 = q1.x * q2.y - q1.y * q2.x;
float w1 = q2.x * q0.y - q2.y * q0.x;
float w2 = q0.x * q1.y - q0.y * q1.x;
float wSum = w0 + w1 + w2;

if (abs(wSum) > 1e-20 && isfinite(wSum)) {
    float invWSum = 1.0 / wSum;
    vec3 bary = vec3(w0, w1, w2) * invWSum;

    // 4. Exact analytical screen-space UV derivatives (feeds Phase 6.2 VT feedback!)
    vec2 dw0 = vec2(c2.w * q1.y - c1.w * q2.y, c1.w * q2.x - c2.w * q1.x);
    vec2 dw1 = vec2(c0.w * q2.y - c2.w * q0.y, c2.w * q0.x - c0.w * q2.x);
    vec2 dw2 = vec2(c1.w * q0.y - c0.w * q1.y, c0.w * q1.x - c1.w * q1.x);
    vec2 dwSum = dw0 + dw1 + dw2;

    vec2 invViewport = 2.0 / vp.zw;
    vec3 dbdx = (vec3(dw0.x, dw1.x, dw2.x) - bary * dwSum.x) * (invViewport.x * invWSum);
    vec3 dbdy = (vec3(dw0.y, dw1.y, dw2.y) - bary * dwSum.y) * (invViewport.y * invWSum);
    dUVdx = dbdx.x * uv0 + dbdx.y * uv1 + dbdx.z * uv2;
    dUVdy = dbdy.x * uv0 + dbdy.y * uv1 + dbdy.z * uv2;
} // else: fallback to centroid (1/3) — NEVER storeBackground / storeEmptyPtPixel!
```

---

## 4. Honest FP32 Envelope: Phase 6.1 vs. Phase 7 Floating Origin

IEEE-754 FP32 ULP is $\approx 1.19 \times 10^{-7} |X|$, and Wächter–Binder's `offsetRayOrigin` (`shaders/rt_vis_common.glsl:5-23`) uses `intScale = 256` ($\approx 256\text{ ULP}$):

| Coordinate Distance from Origin (`|X|`) | FP32 ULP | Wächter–Binder 256-ULP Ray Offset | Practical Precision Behavior |
| :--- | ---: | ---: | :--- |
| **`10 m`** *(Intel New Sponza)* | `0.95 µm` | `0.24 mm` | Rock-solid sub-mm precision |
| **`100 m`** | `7.6 µm` | `1.95 mm` | Clean architectural scale |
| **`1 km`** (`1,000 m`) | `61 µm` | **`1.56 cm`** | Upper bound for near-camera thin geometry / foliage without floating origin |
| **`10 km`** (`10,000 m`) | `0.98 mm` | **`25 cm`** | Visible ray-offset & vertex jitter if the **camera** sits at `10 km`; **sub-pixel (`0.0002 px`) if viewed as a distant vista from near origin!** |

- **Phase 6.1 Boundary (Camera-Relative Matrix Math + `10 km` Vistas):** Pulls **camera-relative projection/reprojection math** (`clipToPrevClip`, view-space ray/sky unprojection, NRD internal camera-relative matrices) into Phase 6.1. Supports **`0.01 m` foreground to `10+ km` distant vistas** viewed from within `<= 1 km` of world origin with zero far clipping, zero Hi-Z dropout, and zero unprojection jitter.
- **Phase 7 Boundary (Full FP64 CPU / Camera-Relative FP32 Floating Origin):** Keeps world-coordinate rebasing (`double` CPU transforms → camera-relative FP32 `instance.model`, TLAS `VkTransformMatrixKHR`, `LightGpu`, `PtPackedSurface`, ReSTIR-PT reservoir `rcPos` origin-delta shifts, and ReSTIR-PG world hash cells) cleanly in Phase 7 for true **`10–100 km+` full camera traversal**.

---

## 5. Dedicated Large-World LOD & Precision Stress Scene (`0.05 m → 10 km`)

Because MaksimEngine's largest existing scene is `30 m` Intel New Sponza, Phase 6.1 adds a **procedural Large-World Stress Scene** (zero massive asset bloat — reusing procedural terraced terrain/monoliths + instanced high-poly boulders, architectural arches, and foliage spanning `0.05 m` foreground to `10 km` distant peaks, up to `50K+` instances) with a deterministic scripted flythrough testing:
1. `0.05 m` near-plane close-up + triangle straddling `clip.w <= 0` (verifying `vis_barycentrics.glsl`).
2. Active Hi-Z occlusion culling and relative depth bias beyond `5 km`.
3. Sky motion vector `0.0` exactness and zero ray unprojection jitter at `10 km` visibility.
4. Continuous multi-kilometer Cluster LOD traversal across all DAG levels with `0` temporal resets.
5. `ctest` unit gates in `temporal_math_tests.cpp` & `reconstruction_tests.cpp` verifying infinite Reverse-Z `P * inv(P) == I`, camera-centered `clipToPrevClip` at `camPos = (50000, 0, 50000)`, NRD `DecomposeProjection` parity, and `clip.w <= 0` shifted homogeneous barycentrics.
