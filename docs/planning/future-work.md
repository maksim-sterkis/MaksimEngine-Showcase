# Future Work & Known Limits

Phase 6 (**Unified ReSTIR PT Enhanced**) shipped in `v0.4.0`. The items below track the next architectural milestones (Phase 6.1 and Phase 7) and known verification limits.

---

## Force LOD 0 Default & Dynamic LOD Temporal Stability (Phase 6.1)

**Status:** Active default (`Force LOD 0`); dynamic LOD temporal stability is scheduled for **Phase 6.1**.

- **Current behavior:** The engine starts with `Force LOD 0` active rather than automatic screen-space LOD (`0` key for Auto LOD and `1`–`6` for manual LOD inspection remain available at runtime).
- **Why:** Moving through complex multi-instance scenes such as Intel New Sponza triggers frequent per-instance LOD switches. Because discrete LOD changes alter meshlet topology, swap RT BLAS levels, and change surface geometry keys, they invalidate temporal identities and reset DLSS Ray Reconstruction, NRD, and ReSTIR history — causing visible popping and re-convergence flashes.
- **Planned resolution:** Evaluate a **Cluster LOD DAG**, optional **`VK_NV_cluster_acceleration_structure` (RTX Mega Geometry)**, and LOD-aware surface mapping (*Real-Time Level-of-Detail Rendering with ReSTIR*, SIGGRAPH 2026) so raster meshlets, RT acceleration structures, and temporal ReSTIR/denoiser history transition smoothly without resets.

---

## Infinite Reverse-Z, Sub-cm Near Planes & Large-World Precision (Phase 6.1 / Phase 7)

**Status:** Finite `0.01–1000` Reverse-Z (`D32_SFLOAT`) is the `v0.4.0` baseline; infinite Reverse-Z is scheduled for **Phase 6.1**, and camera-relative floating-origin rendering for open worlds (`10 km`–`100 km+`) is scheduled for **Phase 7**.

- **Current baseline (`0.01–1000` Reverse-Z):** `near = 0.01 m` (`1 cm`) and `far = 1000 m` (`1 km`), matching the renderer's current unbounded RT `tMax = 1000.0` while keeping sub-micron depth precision at `1 m` and `~0.1 mm` precision at `1 km`.
- **Phase 6.1 upgrades (infinite Reverse-Z & `> 1 km` visibility):**
  1. **Infinite Reverse-Z projection:** Switch to $P_{22} = 0,\; P_{32} = n$ while supplying a finite `cameraFar` sentinel (e.g. `1e5f`) to Streamline.
  2. **5-plane frustum culling:** Skip normalizing the degenerate infinite far plane in `cull.comp` and `shader.task`.
  3. **Relative Hi-Z depth bias:** Replace the fixed absolute `-1e-6` Reverse-Z bias with a relative tolerance so Hi-Z culling remains effective beyond `10 km`.
  4. **View-space ray & sky unprojection:** Unproject primary and sky rays via `inverse(projection)` + `mat3(inverse(view))` instead of world-space `inverse(VP) - cameraPosition` to avoid FP32 cancellation at tiny near planes or large coordinates.
  5. **Unified dynamic ray `tMax`:** Replace hardcoded `1000.0` ray limits with a scene-scaled `rayTMax` aligned with NRD `denoisingRange` and sky `viewZ`.
  6. **Sub-cm (`1 mm`) hardening (optional):** Scale Streamline's depth separation threshold when `near < 0.01` and harden visibility-buffer barycentrics for triangles straddling `clip.w ≈ 0`.
- **Phase 7 upgrade (camera-relative floating origin):** Keep authoritative world transforms in `double` (FP64) on CPU and upload camera-relative FP32 transforms, TLAS matrices, lights, and shading coordinates to the GPU so vertex precision, Wächter–Binder ray-origin offsets, ReSTIR-PG spatial cells, and radiance caches stay sub-millimeter at `10 km`–`100 km+`.

---

## Phase 7: Radiance Caching (NRC & SHaRC) & Advanced Path Transport

**Status:** Planned after Phase 6.1.

- **NRC (`VK_NV_cooperative_vector`) vs. SHaRC:** Layer optional deep-bounce termination caches ($k \ge 3$) onto `v0.4.0`'s unbiased ReSTIR PT Enhanced baseline and benchmark **RTX Neural Radiance Cache (NRC)** against non-neural **SHaRC (Spatial Hash Radiance Cache)** directly against the 4096-spp MC-PT reference.
- **ReSTCV (*SIGGRAPH 2026*):** Evaluate Spatio-Temporal Control Variates to reduce residual chromatic variance from scalar luminance targets.
- **Forward & Multi-Layer Reservoir Splatting (*SIGGRAPH 2025 / 2026*):** Potential extension if motion blur, depth of field, or multi-layer visibility targets are added.
- **Transmissive Glass, Volumetrics & Caustics:** Extend transport beyond opaque, glossy/mirror, and alpha-masked PBR surfaces to refractive dielectrics, participating media, and bidirectional caustics (ReSTIR BDPT).

---

## Win32 Mailbox 200 FPS Cap

**Status:** Open (low priority).

Win32 NVIDIA Mailbox presentation (`VK_FULL_SCREEN_EXCLUSIVE_DISALLOWED_EXT` + pre-present fence sync) runs with zero tearing and zero VBlank stalls in `VK_EXT_present_timing` audits, while a separate ~200 FPS ceiling observed under some Win32 Mailbox configurations remains deferred for future investigation. See [DLSS & Presentation](../rendering/dlss_integration.md#presentation-and-reflex).

---

## Clean-Machine & Multi-GPU/Driver Verification

**Status:** Open.

Automated benchmarks and validation suites run on a Windows 11 **NVIDIA GeForce RTX 3090** (`3440×1440`, driver `621.14`), complemented by a manual **RTX 5060** 4K check on `v0.3.1`. Planned coverage includes:
- Clean Windows 10/11 installations verifying self-contained runtime deployment, Native fallback messaging, and Native + NRD operation on non-RTX hardware.
- Broader GPU/driver testing across NVIDIA Turing/Ada/Blackwell, AMD RDNA, and Intel Arc, including native 4K (`3840×2160`) benchmarks.
