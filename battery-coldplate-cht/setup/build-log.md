# Build Log — Battery Cold-Plate CHT

A step-by-step record of geometry, mesh, and setup decisions. Each entry: what was done and why.

## Geometry (DesignModeler)

Tool choice: **DesignModeler** over SpaceClaim — sketch-based and precise, best for exact rectangular dimensions and straightforward fluid/solid tagging and Named Selections.

### Step 1 — Units
Set working units to **mm**. Dimensions are 5–118 mm; avoids the units-mismatch error that silently makes the model 1000× wrong. Fluent reads true size at import.

### Step 2–4 — Battery solid
Sketched a rectangle on XYPlane, dimensioned **118 (X) × 63 (Y)** with a corner at the origin, extruded **10 mm** in Z (Add Material). Body renamed `battery`. Model kept axis-aligned so channels later run cleanly along X.

### Step 5 — Cold plate
Sketched 118 × 63 on the battery's large face, extruded **7 mm** with **Add Frozen**. Frozen (not Add Material) keeps the plate a **separate body** so it can take its own material (aluminium) with a coupled interface to the cell.

### Step 6 — Five cooling channels
- Drew one channel rectangle **118 (X) × 5 (Y)**, bottom edge at **Y = 4 mm**, extruded **5 mm** (Add Frozen).
- **Linear Pattern** ×5 at **12.5 mm** pitch (5 mm channel + 7.5 mm gap) → channels at Y = 4, 16.5, 29, 41.5, 54. Fits 63 mm width with 4 mm margins.
- **Design decision (Option B):** translated all 5 channels **1 mm into the plate** so a 1 mm aluminium wall separates water from the cell — a true cold plate (coolant never touches the cell), matching the reference. (Option A, direct contact, was rejected.)
- **Boolean Subtract** from the plate with **Preserve Tool Bodies = Yes** → plate gains 5 tunnels; the 5 water bodies survive. Full-length channels, so their end faces become inlet/outlet.

### Step 7 — Fluid tag
Tagged the 5 channel bodies **Fluid**; battery and plate stay Solid. Fluent solves flow+energy only in Fluid zones.

### Step 8 — Form New Part
All 7 bodies → Form New Part → **1 Part, 7 Bodies**. Touching faces share nodes so heat crosses cell–plate–water interfaces (conformal mesh).

### Step 9 — Named Selections
Named `inlet` and `outlet` (5 channel end-faces each). Cooled outer walls applied later in Fluent (external faces auto-become wall zones). **Geometry complete.**

## Mesh (Ansys Meshing)

- **Method:** MultiZone (Hexa) on all 7 bodies → structured hex. (Tip: select bodies first, then Insert → Method, or the Method dropdown stays hidden.)
- **Sizing:** Element Size = 1 mm. Default (~13 mm) collapsed the 1 mm walls into zero-quality slivers; matching the cell size to the smallest feature fixed quality (min orthogonal quality 0 → 0.76).
- **1 mm aluminium wall = 1 cell, deliberately:** k = 202 → negligible ΔT across it (gentle gradient). The steep gradient is in the water, so resolution goes there, not the metal.
- **Inflation:** Program Controlled, 5 layers, growth 1.2, on all fluid walls. Captures the thermal boundary layer (Pr = 7, δ_t/δ ≈ 0.52). High-k aluminium → near-isothermal plate → all four channel walls heat the water → inflate all.
- **Final mesh:** 187,384 all-hex cells, orthogonal quality min 0.707 / avg 0.94. Within the Ansys Student ~512 k cap. **Mesh complete.**
- Boundary-layer check: D_h = 5 mm, u ≈ 0.8 mm/s, Re ≈ 4, L_h ≈ 1 mm (velocity developed), Pr ≈ 7, L_t ≈ 7 mm.

## Setup (Fluent)

- **Physics:** Transient, Energy on, Laminar (Re ≈ 0.4–4). Double precision.
- **Heat source, not MSMD:** cell modelled as a fixed volumetric heat source (~1.8×10⁵ W/m³, from Q = I(E−V) + TΔS·I/nF). Full MSMD would need the electrical network (tabs/busbars) = new geometry → documented future extension.
- **Materials:** battery = Li-ion (k=3, builds the hotspot), plate = aluminium (k=202), fluid = water. Material matters even with a fixed source — using Al for the battery would erase the hotspot.
- **Coupled wall:** battery↔plate interface converted interior→coupled wall (`/mesh/modify-zones/slit-interior-between-diff-materials`) so each side keeps its own k and the gradient can kink while T and flux stay continuous.
- **Boundary conditions:** inlet = mass-flow 1e-4 kg/s @ 300 K (BC type matches the data); outlet = outflow (fully developed, L_h≈1mm≪118mm); outer walls (battery, plate) = convection h=5, T∞=300 K; internal interfaces = coupled walls.
- **Initialization:** standard, 300 K everywhere (initial condition vs ongoing boundary condition). Velocity solved only in fluid.
- **Methods:** SIMPLE, second-order upwind, first-order implicit transient.
- **Monitors (4):** T_max (safety), ΔT=T_max−T_min (uniformity), outlet T (heat absorbed), ΔP (pump power). Pass/fail: T_max < ~308 K AND ΔT < ~5 K, at every instant.

## Results — Case 1 (water, 1e-4 kg/s)

- T_max = 320.6 K (47.5 degC), T_min = 313.9 K (40.8 degC) → dT = 6.7 K.
- Outlet T = 318.4 K → 18.4 K rise above the 300 K inlet.
- dP: inlet = outlet = 5.43e8 Pa (floating offset from the outflow BC); real dP ~0.1 Pa (Hagen-Poiseuille, Re~4) — negligible, below display precision. Temperatures unaffected (incompressible). Fix: switch outlet to pressure-outlet (0 Pa gauge) for a clean dP; apply to all 4 cases.
- Physics check: temperature gradient along the flow (cool inlet → hot downstream) = expected CHT behaviour. Peak ~47.5 degC > 35 degC target, matching the reference trend.

## Entrance-length check (outlet BC justification)

- Hydrodynamic L_h = 0.05*Re*D_h = 0.05*4*5mm = 1 mm.
- Thermal L_t = 0.05*Re*Pr*D_h = 0.05*4*7*5mm = 7 mm.
- Channel = 118 mm → both entrance lengths ≪ channel → flow fully developed at the exit (velocity ~99%, thermal ~94% of the length).
- Conclusion: the fully-developed assumption behind outflow / pressure-outlet is valid, so the inlet pressure (with a 0-Pa-gauge outlet) is a legitimate ΔP. (Per-channel Re≈20 → L_h≈5mm, L_t≈35mm — still ≪ 118mm.)

## Case 1 extended to steady state (2026-12-29)
- Reported Case 1 as steady state, not the 800 s transient snapshot (stronger engineering version — the design-limiting peak).
- Method: continued the transient from 800 s (no re-initialize), increased Delta t from 1 s to 10-20 s (implicit is unconditionally stable; the fast transient was over), marched until the T_max monitor flattened at ~2100 s flow time.
- Stop criteria: T_max change < ~0.05 K per 100 s AND energy balance closing (storage -> 0).
- Steady results: T_max = 326.21 K (53.1 degC), T_min = 317.71 K, outlet T (mass-weighted) = 323.65 K (+23.65 K), dP = 0.105 Pa (unchanged — pressure is set by flow, not thermal state).
- vs 800 s snapshot (320.6 K): +5.6 K; the snapshot was ~91% to steady with ~3.7 W still stored.
- Observed warm-up time constant ~400 s (lumped hand estimate ~330 s predicted the ballpark).

## Mesh independence study (2026-12-31)
- Re-ran Case 1 (steady) on a finer mesh to validate the baseline.
- Finer mesh: element size 1.0 -> 0.7 mm (grid refinement ratio r = 1.43, above the 1.3 minimum), MultiZone Hexa + inflation unchanged (only element size changed). 523,900 cells (Hex8), min orthogonal quality 0.707, max skewness 0.50 — quality held despite the 0.7 mm not dividing the 1 mm wall evenly.
- Result vs baseline (1 mm, 187,384 cells): T_max 326.09 vs 326.21 K (-0.12 K), T_min 317.39 vs 317.71 K, outlet T 323.56 vs 323.65 K, dP 0.1073 vs 0.1051 Pa (+2.1%, toward the analytical 0.107 Pa).
- Verdict: mesh independent (T_max change 0.12 K << 1-2 K bar). Baseline 1 mm mesh validated. Cases 2-4 run on the baseline mesh.
- Cell count 523,900 was accepted by Fluent (near the Student ~512k cap but loaded/solved fine).
