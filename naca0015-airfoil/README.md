
# CFD Analysis and Validation of the NACA 0015 Airfoil

A 2D RANS study of the NACA 0015 airfoil in ANSYS Fluent — from geometry and
meshing through verification to validation against published experimental data.

**Status:** 🟡 In progress — α = 0° verified & validated on both the compact and the enlarged domain; AoA sweep underway on the enlarged domain.

---

## 1. Objective

Simulate the flow over a NACA 0015 airfoil and produce a **verified and
validated** prediction of its aerodynamic coefficients (Cl, Cd) and surface
pressure distribution (Cp), benchmarked against published data.

The emphasis is not only on *running* the simulation but on **demonstrating that
the result is trustworthy** — convergence, boundary-layer resolution (y⁺), mesh
independence, and validation against experiment.

## 2. Flow Conditions

| Parameter | Value |
|---|---|
| Airfoil | NACA 0015 (symmetric) |
| Chord, c | 1.0 m |
| Freestream velocity, U∞ | 17 m/s |
| Density, ρ | 1.225 kg/m³ |
| Dynamic viscosity, μ | 1.79 × 10⁻⁵ Pa·s |
| Reynolds number, Re | ≈ 1.16 × 10⁶ |
| Angle of attack, α | 0° (done) → sweep 0–16° (planned) |
| Flow regime | Incompressible, turbulent |

## 3. Geometry and Domain

- Airfoil generated from NACA 0015 coordinates; trailing edge closed to a single
  sharp vertex .
- Rectangular (box) computational domain surrounding the airfoil, meshed with a
  structured block decomposition — diagonal blocks connecting the domain corners
  to the airfoil give six mapped quad blocks.

<img width="480" alt="Rectangular domain with six-block decomposition" src="https://github.com/user-attachments/assets/9081d3aa-4055-4008-9f60-f929962c9f25" />

*Figure 1: Rectangular computational domain with the six-block structured decomposition; NACA 0015 airfoil at centre.*

## 4. Mesh

> **Baseline mesh** — the first rung of the mesh-independence study (§6).
> Described here as *used*; its adequacy is confirmed by the independence
> study in §6.

- **Type:** block-decomposed domain; inflation layers near the wall,
  quad-dominant mesh in the outer field.
- **Streamwise resolution:** 150 divisions along the airfoil surface.

### Near-wall strategy (y⁺)
- **Target:** y⁺ ≈ 1 (wall-resolved, for k-ω SST). First-cell height
  ~2 × 10⁻⁵ m (from Cf → τ_w → u_τ).
- **Design finding:** a single biased radial edge cannot reach y⁺ ≈ 1 here.
  The far-field edge is L ≈ 2.5 m, so a 2 × 10⁻⁵ m first cell demands a span
  ratio L/h ≈ 125,000, forcing bias factor ~22,600 — beyond what the mapped
  mesher builds cleanly (mapping failed).
- **Resolution:** inflation layers set the radial (wall-normal) spacing:
  - First layer height **2 × 10⁻⁵ m** (fixes y⁺ ≈ 1), growth rate **1.2**,
    **20 layers** (covers the near-wall boundary layer).
  - Streamwise direction: **150 divisions** along the surface (Edge Sizing 2).
- **Cell count:** ≈ **14,375** cells (14,687 nodes).

### Mesh quality
| Metric | Min | Max | Avg |
|---|---|---|---|
| Orthogonal Quality | 0.011 | 1.00 | 0.95 |
| Skewness | ~0 | 0.9999 | 0.17 |
| Aspect Ratio | 1 | 371 | 37 |

Average quality is excellent. The low OQ-min / high skew-max come from a few
cells at the sharp trailing-edge cusp (see TE treatment below). Negligible area;
did not corrupt the solution (Cp is smooth to the TE).


### Key meshing decisions (base case)
| Decision | Choice | Reason |
|---|---|---|
| Near-wall method | Inflation layers | One biased radial edge can't reach y⁺ ≈ 1 on a 2.5 m domain (L/h ≈ 125 000 → bias ~22 600 → mapper fails) |
| First layer / growth / layers | 2 × 10⁻⁵ m / 1.2 / 20 | y⁺ ≈ 1 with gentle growth; 20 eases TE collision |
| TE collision | Stair stepping | Avoids crushed cells in the sharp-TE wedge |
| Streamwise | 150 (Edge Sizing 2) | Surface resolution, unchanged |
| Outer field | Quad-dominant, body size ~0.08 m | Coarse where gradients are small |

<img width="521" height="300" alt="naca0015_yplus" src="https://github.com/user-attachments/assets/83072628-4795-435c-9e3d-38271f17c904" />

*Fig: Wall y⁺ along the chord — below 1 everywhere (≈0.88 at LE, ≈0.14 at TE). Wall-resolved.*

## 5. Solver Setup

| Setting | Choice | Rationale |
|---|---|---|
| Solver | Pressure-based, steady | Incompressible, steady flow |
| Turbulence model | k-ω SST | Resolves boundary layer; handles adverse gradients and separation |
| Boundary conditions | Velocity inlet, pressure outlet, symmetry far-field, no-slip wall | — |
| Reference values | Computed from inlet (ρ, U, A = c × 1 m) | Correct non-dimensionalization of Cl, Cd, Cp |
| Schemes | Second-order upwind | Accuracy |
| Initialization | Hybrid + external-aero favorable settings | Smooth, geometry-aware start; robust with fragile TE cells |

## 6. Verification ("are we solving the equations right?")

### 6.1 Iterative convergence — ✅ PASSED
Reported for the **selected (fine) mesh**; all three meshes converged the same way.
- Cl and Cd monitors flat (converged).
- Residuals: momentum/turbulence fall steadily; continuity plateaus at ~10⁻³
  with a small oscillation — the finer mesh resolves a slight trailing-edge wake
  unsteadiness that a steady solver can't fully damp. With the force monitors
  flat, this is converged for engineering purposes (residual magnitude is not
  the convergence criterion; the force monitors are).
- **Cd = 0.01159**, **Cl = −0.0004** (≈ 0, as expected for a symmetric airfoil at 0°).

*(figure: convergence history — screenshot to add)*

### 6.2 y⁺ check — ✅ PASSED
- Wall y⁺ **< 1 everywhere** (≈ 0.88 at LE, ≈ 0.14 at TE) → wall-resolved.
- Achieved via inflation layers (first cell 2 × 10⁻⁵ m); see §4 for the
  near-wall strategy and the y⁺ plot.

### 6.3 Mesh independence — ✅ done
- 3 meshes, refined uniformly by factor 1.5 (streamwise count × 1.5, bulk size
  ÷ 1.5); first-cell height held fixed at 2×10⁻⁵ (y⁺ ≈ 1) so only grid density
  varies. y⁺ < 1 confirmed on all three.

| Mesh | Cells | Cl | Cd | ΔCd vs previous |
|---|---|---|---|---|
| Coarse (baseline) | 14,375 | 0.0062 | 0.01183 | — |
| Medium | 25,316 | 0.0022 | 0.01145 | −3.2% |
| Fine | 42,644 | −0.0004 | 0.01159 | +1.2% |

**Convergence behaviour — oscillatory (not monotonic).** Cd decreased then
increased, so the convergence ratio R = (f₃−f₂)/(f₂−f₁) = −0.37: negative
(oscillatory) but |R| < 1 (converging — the oscillation is shrinking).

- Because R < 0, a clean observed order *p* and formal GCI cannot be computed
  (ln of a negative ratio). Instead, mesh uncertainty is taken from the
  oscillation band: **Cd ≈ 0.0116 ± ~1.5%.**
- Likely cause of the oscillation: the sharp-TE singularity plus a shifting
  tri/quad fraction between meshes (16.6% → 19.4%), so refinement is not
  perfectly uniform.
- **Cl → 0 monotonically** (0.0062 → 0.0022 → −0.0004) — the finer mesh is more
  symmetric, as expected for a symmetric airfoil at 0°.

**Selected mesh: Fine (42,644 cells).** The ~1.5% mesh uncertainty is well below
the modeling error (~8% vs experiment, §8), so the mesh is independent to the
level that matters; further refinement would not improve the answer. Fine is used
for all results in §9.

## 7. Physical Sanity Checks — ✅ PASSED

Independent of external data, from first principles:
- Cp = +1 at the leading-edge stagnation point.
- Cp ≤ 1 everywhere.
- Suction peak near the leading edge, pressure recovery toward the trailing edge.
- Upper and lower Cp nearly identical at 0° → Cl ≈ 0 (−0.0004 on the fine mesh;
  the residual shrank with refinement as the mesh became more symmetric:
  0.0062 → 0.0022 → −0.0004).
- Lift dominated by pressure; viscous contribution negligible.

<img width="521" height="300" alt="naca0015_cp" src="https://github.com/user-attachments/assets/5e0a0d3b-500a-4a34-a08d-fe5d35682eff" />

*Fig: Surface Cp at α = 0° — stagnation Cp ≈ 1 at LE, suction peak ≈ −0.55 at x/c ≈ 0.13, smooth recovery to TE, no trailing-edge artefact.*

## 8. Validation ("are we solving the right equations?") — 🟡 α = 0° done; sweep pending

**Transition must be matched.** The CFD is run *fully turbulent* (no transition
model), so it is compared against *turbulent-boundary-layer* reference data — not
smooth free-transition data, which gives a lower Cd (laminar run near the LE) and
would overstate the error.

### 8.1 Cd at α = 0° — ✅

| Source | Cd (α = 0°) | Condition |
|---|---|---|
| This CFD (fine mesh) | 0.0116 ± 1.5% | k-ω SST, fully turbulent |
| **NACA Report 586, Fig 4** | **≈ 0.0107** | test Re 1.27×10⁶, variable-density tunnel (turbulent, early transition) |

**Modeling error ≈ +8%** (CFD over-predicts). The agreement is good because the
VDT's turbulent boundary layer is the correct comparison for a fully-turbulent
model (turbulent-to-turbulent); the ~8% residual is consistent with the compact
domain and the fully-turbulent assumption. The reference Re (1.27×10⁶) ≈ the
simulation Re (1.16×10⁶); the ~9% Re gap shifts Cd by < 2% (Cf ∝ Re⁻⁰·²),
negligible.

*Reference:* Jacobs, E.N. & Sherman, A. (1937), *Airfoil Section Characteristics
as Affected by Variations of the Reynolds Number*, NACA Report 586, Fig 4
(NACA 0015), test Re = 1,270,000.

### 8.2 Domain extension for the angle-of-attack study

**Finding:** the compact domain (~2 chords to the far-field) used for the 0°
verification and validation is adequate for a *non-lifting* case but **inadequate
once the airfoil lifts.** The first AoA attempt (2°) gave a non-physical result:

- Cl ≈ 0 (expected ≈ 0.22 from dCl/dα ≈ 0.11/deg),
- form (pressure) drag jumped ~6×,
- the velocity field showed a non-physical shear layer pinned to the top/bottom
  far-field boundaries, and the solver spiked (continuity → ~10) with outlet
  backflow.

**Cause (physics):** a lifting airfoil's induced velocity comes from its
circulation (a bound vortex), which decays only as **1/r** — slowly. So the
downwash is still significant at a *close* far-field boundary. At 0° there is no
lift (no circulation) and the thickness-only disturbance decays as 1/r², so the
compact domain was fine. With lift, forcing the freestream velocity on the close
top/bottom boundaries (velocity-inlet) **over-constrains** the flow and suppresses
the circulation → the lift collapses.

**Resolution:** the domain is enlarged to **~15–20 chords** for the AoA sweep so
the induced flow has decayed before reaching the boundaries.
- **Near-wall mesh is unchanged** (same first cell, inflation, surface and
  near-field resolution) → the grid-independence result (§6.3) carries over; only
  far-field bulk cells are added, coarsening outward via the growth rate.
- **Domain independence** is verified by comparing 0° on the compact vs the
  enlarged domain (result below).

**Enlarged mesh — as built.** Domain extended to x ∈ [−12, 20], y ∈ [−12, 12]
(≈ 12 chords upstream/above/below, 20 downstream). Two meshing lessons applied:

- **Conformal connection (shared topology).** The six blocks are separate bodies.
  By default Fluent treats the shared block boundaries as *non-conformal mesh
  interfaces* — they cut through the near-field flow and leave mismatch slivers
  (`wall-12`, `wall-13`) that behave like internal walls. Enabling **shared
  topology** on the part fuses the coincident edges into one conformal mesh: a
  single fluid zone, no interface artefacts.
- **Graded radial sizing.** On a *free* (not mapped) mesh the bulk is graded by a
  size field, not by an edge bias on a mapped block. The radial spokes carry a
  biased edge sizing derived as a geometric series: fix the growth ratio r = 1.2
  (same smoothness criterion as the inflation and global growth) and the first
  bulk cell h₁ ≈ 0.015 m (the fine-mesh near-field size), then solve
  N = ln[1 + (L/h₁)(r−1)] / ln r ≈ **31 divisions** over the ~17–22 m spokes,
  **bias factor ≈ 235**, fine end inward. Inflation still owns the wall (first
  cell 2 × 10⁻⁵ m — **y⁺ re-confirmed 0.3–0.9, peak < 1**); the bias owns the
  bulk, fine near the airfoil → coarse far-field. Mesh quality: OQ avg ≈ 0.92,
  min ≈ 0.003 (the TE sliver, unchanged).

**Domain-independence result (α = 0°).**

| Domain | Cd | Cl |
|---|---|---|
| Compact (~2 chords) | 0.0116 | ≈ 0 |
| Enlarged (~12–20 chords) | **0.0087** | ≈ 0 (−0.003) |

The ~25% drop is **blockage removal** — the compact domain squeezed the flow and
inflated Cd. At 0° an airfoil's drag is **friction-dominated** (attached,
symmetric flow → almost no form drag), and the turbulent flat-plate estimate is
2·Cf ≈ 2·(0.074 / Re⁰·²) ≈ 0.0089. The enlarged-domain Cd sits right on that
friction floor, so it is the physically correct value; the compact 0.0116 was
blockage-inflated.

**Honest validation note.** Against NACA TR 586 (≈ 0.0107), the *enlarged* Cd is
~19% low, whereas the *compact* Cd was +8%. The compact domain agreed **better**
with experiment — but only because **two errors partly cancelled**: blockage
inflation offset the clean fully-turbulent model's under-prediction of form drag
(and the experiment's own surface-roughness drag). Closer agreement from the
smaller domain is a warning sign, not a success — "better agreement ≠ better
physics." The small residual Cl (−0.003, expected 0) is a minor asymmetry from
the mesh and does not affect the Cl–α *slope*.

### 8.3 Still pending
- Angle-of-attack sweep (0–16°) on the enlarged domain → Cl–α curve and drag polar.
- Optional cross-check: XFOIL at Re 1.16×10⁶ (free + forced transition).
- RANS accuracy degrades near stall (separation) — the high-α end of the sweep
  needs its own verification and is reported with lower confidence.

## 9. Results (summary so far)

Values at α = 0° on the two domains:

| Quantity | Compact (~2 c) | Enlarged (~12–20 c) | Note |
|---|---|---|---|
| Cl | ≈ 0 (−0.0004) | ≈ 0 (−0.003) | ✅ consistent with symmetry |
| Cd | 0.0116 ± 1.5% | **0.0087** | enlarged is blockage-free; see §8.2 |
| y⁺ | < 1 | < 1 (0.3–0.9) | ✅ wall-resolved both cases |

- The **enlarged-domain Cd (0.0087)** is the physically correct 0° value: it sits
  on the turbulent friction floor (2·Cf ≈ 0.0089), with the compact-domain 0.0116
  inflated by blockage. Versus NACA TR 586 (≈ 0.0107) the enlarged value is ~19%
  low — the clean fully-turbulent model under-predicts form drag; the compact
  value's apparent +8% agreement was error cancellation, not better physics (§8.2).
- The **enlarged domain is used for the AoA sweep** (lifting cases need it — §8.2).
  Sweep in progress.

## 10. Key Learnings

- Verification (convergence + mesh independence + y⁺) must precede validation,
  so that any disagreement with experiment is physics, not numerical error.
- y⁺ sets boundary-layer resolution (fixed once); mesh independence varies overall
  density — two different requirements.
- A fully-turbulent model (k-ω SST without transition) over-predicts drag by
  ignoring the laminar run near the leading edge.

---

## Tools
ANSYS Fluent 2025 R2 (Student) · structured meshing · k-ω SST RANS.

## References
- Jacobs, E.N. & Sherman, A. (1937), *Airfoil Section Characteristics as Affected
  by Variations of the Reynolds Number*, NACA Report 586. — primary validation
  source (NACA 0015, Fig 4, test Re 1.27×10⁶).
- Sheldahl, R.E. & Klimas, P.C. (1981), *Aerodynamic Characteristics of Seven
  Symmetrical Airfoil Sections*, SAND80-2114, Sandia National Laboratories.
- Abbott, I.H. & von Doenhoff, A.E., *Theory of Wing Sections*.
