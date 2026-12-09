# Unified ReSTIR PT Enhanced (`v0.4.0`)

Architecture guide for MaksimEngine's **100% full-resolution Unified ReSTIR PT Enhanced** real-time path tracer and its companion **4096-spp N-bounce Monte Carlo ground-truth reference**.

- **Related:** [Phase 6 Benchmarks & Verification](../6/task8-optimization-and-verification-report.md) · [Phase 6 Photo Collection](../6/6-images.md) · [ReSTIR DI (`Direct Only`)](restir_di.md)

---

## 1. Design Policy & Bounce Presets

1. **Full Internal Resolution:** Unified ReSTIR PT Enhanced runs strictly at **100% internal resolution** — no half-resolution GI/PT, no required spatial upscaling (`Off (100%)`), and no biased radiance-cache shortcuts (NRC/SHaRC are planned for Phase 7).
2. **Real-Time Bounce Presets:**
   - **`2` Bounces (`Real-Time PT`, default):** Matches the 2-bounce real-time path-tracing budget and captures `96.2%–96.4%` of 4-bounce indirect energy.
   - **`1` Bounce (`Real-Time GI`):** Single-bounce diffuse/glossy GI (`90.6%–90.7%` energy) for higher frame rates on heavy scenes.
   - **`4` Bounces (`Accuracy / Reference`):** Deep multi-bounce validation preset.
3. **Zero-Overlap Pool Switching:** `Direct Only (ReSTIR DI)` and `ReSTIR PT Enhanced` share the 48-byte packed primary surface cache and O(1) light alias tables while releasing each other's reservoir/wavefront buffers completely (`0 MiB` overlap; `0.00 MiB` drift across a 3-cycle VRAM soak).

---

## 2. Secondary Ray-Hit Shading & Ground-Truth Reference

- **Material-Sorted Secondary Hit Tables (`RtGeometryRecord` / `RtMaterialRun`):** During GLB load, opaque and alpha-masked triangles are sorted by material into contiguous `8 B` material runs accessible via Buffer Device Address from any `VK_KHR_ray_query` intersection, reconstructing `vec4`-packed vertices, normal maps, albedo, roughness/metallic, emission, and alpha-masked foliage (`hitT`-adaptive foliage LOD). Static world-identity instances set TLAS bit 21 to skip world-to-object matrix multiplies.
- **Physically Consistent BSDF & Ray-Cone LOD:** Exact **Smith height-correlated GGX ($G_2$)** paired with **Bounded GGX VNDF** sampling guarantees bounded specular weights ($F \cdot G_2 / G_1 \le 1$). **Wächter & Binder (2019)** integer-ULP ray-origin offsetting avoids self-intersection across 0.55 m Cornell Box to 30 m Sponza scales, and **Ray-Cone Texture LOD** (*JCGT 2021*) filters secondary textures cleanly.
- **Sponza Candle Proxies & Output-Res SSAA Composite:** Sponza's 10,000 candles are grouped on an `8×4×4` spatial grid into `115` LOD-5 wax+wick BLASes (`13.85 MiB`) and `115` LOD-2 `mask = 0x02` emissive flame proxy BLASes (`68 tris/candle`, `14.99 MiB`). Smooth mirrors and dark glass skip local-grid point-light RIS in both PT and DI so adjacent windows stay uniform, `shader.task` culls `Flame_MAT` from the low-res G-buffer, and `candle_flame_composite.comp` traces adaptive `4×→16×` SSAA primary flames plus tile-detected exact-mirror Fresnel reflections after reconstruction across all 30 Sponza windows.
- **Independent 4096-spp MC Path Tracer (`mc_pathtrace.comp`):** Unjittered progressive RGBA32f reference (`1..16` bounces, Russian Roulette, Global + `32×12×16` Local Alias Table NEE + `0.53°` solar disk + Power-Heuristic MIS, component isolation) verified within `< 0.1%` on analytical white-furnace tests and accessible one-click in `F5`.

---

## 3. Unified 64-Byte Reservoir & VRAM Footprint

Each internal pixel stores one **64-byte (`4 × uvec4`) cache-line-aligned `PtPackedReservoir`** unifying direct ($k = 1$) and multi-bounce indirect ($k \ge 2$, or $k = 7$ pure specular replay) paths. The `0.53°` directional sun is evaluated additively outside the reservoir (`WF 2a`) so bright sunlight never starves indoor emitters.

| Word (Bytes) | Fields | Purpose |
| :--- | :--- | :--- |
| `posW` (`0..15`) | `rcPos.xyz` (FP32), `W` (FP32) | Reconnection vertex $x_k$ world position + unbiased GRIS weight $W$ |
| `statsSeeds` (`16..31`) | `targetPdf`, `rcPartialJacobian`, `replaySeed`, `sampleId` | Target $\hat{p}(X)$, cached prefix/geometric Jacobian, deterministic replay seed, Duplication Map lineage ID |
| `radDir` (`32..47`) | `rcInRadianceRGB9E5`, `hitDist` (FP32), `rcNormalPacked`, `rcOutDirPacked` | Full-HDR `RGB9E5` incoming suffix radiance, virtual `hitDist`, 15+15b oct normal, 15+15b suffix direction |
| `matMeta` (`48..63`) | `rcMaterialLo`, `rcMaterialHi`, `metadata`, `rcAuxFlags` | Packed `rcMaterial` for zero-texture glossy BRDF shift re-eval (or moving-light `(lightIndex, bary)` for $k=1$), confidence $M$, age, `rcBounceK`, `pathLength`, and aux flags |

### Total PT Pool VRAM (`3440×1440` Output)

Includes 64B ping-pong reservoirs, 16B/px initial cache, wavefront queues, 80B/px split-temporal ray buffer, duplication/stagnancy maps, `32 B` `PtFastLightAlias` table, and the fixed `22.0 MiB` ReSTIR-PG grid (while freeing Phase 5 DI's reservoir pool):

| Mode | Internal Resolution | Total PT Pool VRAM |
| :--- | ---: | ---: |
| **Native / DLAA** | `3440×1440` | `1,963.6 MiB` |
| **DLSS / RR Quality** | `2293×960` | `903.2 MiB` |
| **DLSS / RR Balanced** | `1995×835` | `696.9 MiB` |
| **DLSS / RR Performance** | `1720×720` | `532.2 MiB` |

---

## 4. Wavefront & Spatiotemporal Pipeline

```mermaid
flowchart LR
    WF1["WF 1: G-Buffer + Guides + Sky MV"] --> WF2["WF 2a Sun (0.53 deg) || WF 2b-RIS (8 / 32-cand RR) -> 1D Shadow"]
    WF1 --> WF3["WF 3: Bounce-1 Trace + STBN QMC + PG vMF"]
    WF3 --> WF4["WF 4: B1 NEE || WF 7 Slow Replay (32t)"]
    WF3 --> WF5["WF 5: 4m Cell+Octant Radix Sort + B2 Trace"]
    WF5 --> WF6["WF 6: B2 NEE"]
    WF2 --> RR{"DLSS 4.5 RR Active?"}
    WF4 --> RR
    WF6 --> RR
    RR -->|"No (Native / NRD)"| TP["Temporal Prep (0-RQ, 80B/px FP32)"]
    TP --> TV["Temporal Slow (32t) || 1D Compact Temporal Vis+Resolve"]
    TV --> SP1["Spatial Wave 1: Disocc Fast || Spatial Fast (Recip CGNS, <=96 VGPR)"]
    SP1 --> SP2["Spatial Wave 2: Disocc Slow || Spatial Slow"]
    SP2 --> FS["Fused 16x16 Final Shade + Duplication + PG Splat -> PG Resolve || Final Slow"]
    RR -->|"Yes (Uncorrelated 1-spp)"| FS
```

1. **Wavefront Initial Paths (`WF 1..7`):**
   - `WF 1` (`pt_wf_gbuffer`) reconstructs primary surfaces, RR/NRD guides, and analytic sky rotation motion (`temporalSkyMotion`) so redundant guide clears are skipped.
   - `WF 2a` evaluates additive `0.53°` sunlight via independent 2D PCG + toroidal `16×16` STBN QMC (eliminating shadow-edge crawl and RR wiggle) alongside `WF 2b` Alias RIS (`8` candidates on Native/NRD, `32` under RR) and 1D compacted shadow rays with Bitterli initial visibility reuse.
   - `WF 3` traces Bounce-1 hits guided by non-neural **ReSTIR-PG** (4-lobe vMF + BSDF defensive MIS with multi-LOD hash fallback) and splits fast ($k = 1, 2$) from slow ($k \ge 3$ specular prefix) paths.
   - `WF 4` evaluates Bounce-1 NEE concurrently with 32-thread `WF 7` slow replay. `WF 5` sorts Bounce-2 rays by **4 m world cell + direction octant** for coherent ray traversal, followed by `WF 6` Bounce-2 NEE.
2. **DLSS 4.5 RR Uncorrelated Path:** Because DLSS 4.5 RR (`preset F`) performs deep multi-frame neural accumulation internally, bypassing PT temporal/spatial reservoir reuse under RR while boosting initial DI RIS to `32` candidates (keeping ReSTIR-PG and Bitterli visibility active) eliminates boiling (`0.01%–0.04%` at `3440×1440`) and saves `~2.3–3.0 ms` on Sponza.
3. **0-ULP FP32 Split Temporal Reuse (Native & NRD):** `pt_temporal_prep` uses unjittered deterministic reprojection, Footprint-Based Hybrid Shift Jacobians (*I3D 2026*), and Duplication-Map history reduction, emitting exact `80 B/px` FP32 visibility rays to a 1D compacted resolver (`pt_temporal_vis_resolve` + `pt_temporal_slow`).
4. **2-Wave Concurrent Spatial Reuse (Native & NRD):** Stable pixels run **Reciprocal Neighbor Selection** (*I3D 2026*) guided by symmetric **CGNS** (*HPG 2026*, `<= 96` VGPR, `58%` occupancy), halving spatial shift rays. Disoccluded pixels run large-kernel CGNS + **Stochastic Pairwise MIS** (*Eurographics 2026*). Slow-tail specular paths run in a separate concurrent wave.
5. **Fused Final Shade, Duplication Maps & ReSTIR-PG:** `pt_final_shade` computes `16×16` shared-memory `sampleId` **Duplication Maps** + EMA **Stagnancy Maps**, applies unbiased linear decorrelation, splats accepted indirect directions into the fixed `22.0 MiB` (`131,072`-cell) **ReSTIR-PG** 4-lobe vMF hash grid (*SIGGRAPH Asia 2025*), and writes demodulated diffuse/specular channels + hit distances for NRD.

---

## 5. Interactive Controls & Research Diagnostics

- **Persistent Settings (`Settings → Lighting & Upscaling`):** Saves **Path Tracing / GI** mode (`Direct Only (ReSTIR DI)` / `ReSTIR PT Enhanced`) and **Bounce preset** (`1B`, `2B`, `4B`) to `settings.ini`, paired with live PT calibration in the **Recommend... Settings Advisor**.
- **F4 / F5 Diagnostics:** Exposes the integrator selector (including one-click `4096-spp` reference with progress bar), algorithm toggles (`maxBounces`, Russian Roulette, Hybrid Replay, Spatial Reuse, Reciprocal Selection, CGNS, Duplication Maps, Stagnancy Decorrelation, ReSTIR-PG), `Direct / Indirect / Combined` isolation, live per-pass PT GPU/VRAM telemetry, and **11 PT debug views**:
  1. Reconnection Bounce `k` · 2. Effective `M` · 3. Log `W` · 4. Shift Type · 5. Temporal Accept/Disocc · 6. Duplication & Stagnancy · 7. ReSTIR-PG vMF Direction · 8. Indirect Diffuse · 9. Indirect Specular · 10. CGNS Compatibility Map · 11. PT Ray Count.

Full benchmark tables, unbiasedness numbers, and stability audits are documented in the [Phase 6 Benchmarks & Verification Report](../6/task8-optimization-and-verification-report.md).
