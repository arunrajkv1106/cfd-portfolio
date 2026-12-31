# Battery Cold-Plate Conjugate Heat Transfer (CHT)

Liquid-cooled thermal management of a prismatic lithium-ion cell in ANSYS Fluent — from geometry and meshing through a transient CHT solve to a parametric study of coolant type and flow rate, benchmarked against published trends.

**Status:** 🟡 Case 1 (water, 1e-4 kg/s) solved to steady state and fully validated; mesh independence confirmed (1 mm baseline). Cases 2-4 (coolant & flow-rate sweep) pending.

## Summary

A conjugate heat transfer (CHT) simulation of a liquid-cooled cold plate for a prismatic Li-ion cell, built end to end in ANSYS Fluent — geometry, hex meshing, coupled solid-fluid solve, and a parametric sweep of coolant type and flow rate. Simplified straight-channel reproduction of a published mini-channel study (Riyandwita et al., 2022).

- **Headline result (Case 1, water, 1e-4 kg/s):** at steady state the cell reaches **53 degC** — above the 35 degC target; **100% of the cell volume exceeds the limit**, reproducing the reference finding that even the higher flow does not adequately cool the cell.
- **Validated four ways:** iterative convergence, mesh independence (T_max within 0.12 K on a finer mesh), an analytical Hagen-Poiseuille pressure drop matching CFD to ~2%, and a closed steady-state energy balance.
- **Skills shown:** CHT with coupled walls, boundary-condition reasoning (why pressure-outlet over outflow), first-principles prediction of the hotspot location and peak temperature before trusting the solver, and honest validation scoping (reference used for trends, not exact-match — geometry simplified).

---

---

## 1. Objective

Predict how a liquid cold plate controls the temperature of a discharging prismatic Li-ion cell, and how the result depends on:

- **coolant type** — water vs 50% ethylene-glycol/water
- **coolant mass flow rate** — 1e-5 vs 1e-4 kg/s

The emphasis, as across this portfolio, is not just running the case but showing the result is trustworthy: iterative convergence, a mesh-independence check, and validation against the reference study's reported trends.

Reported quantities: maximum cell temperature, temperature uniformity (ΔT across the cell), coolant outlet temperature rise, and channel pressure drop (ΔP).

## 2. Reference

Simplified reproduction of:
B. W. Riyandwita, S. A. Pradanawati, M. Nazri, *Variations in Mass Flow Rate and Number of Channels in the Prismatic Form Lithium-Ion Battery Cell Cooling System Using Water Cooling and Ethylene Glycol by CFD Method*, ICO-SEID 2022. DOI 10.4108/eai.23-11-2022.2341544.

Cold-plate CFD methodology basis: S. Panchal et al., *Thermal design and simulation of mini-channel cold plate for water-cooled large-sized prismatic Li-ion battery* (University of Waterloo).

## 3. Scope choices (deliberate simplifications)

| Reference | This case | Reason |
|---|---|---|
| Serpentine channels | Straight parallel channels | Buildable/meshable in the time budget; identical governing physics |
| Two cold plates (both faces) | One cold plate (one face) | Demonstrates CHT with half the geometry effort |
| ~1.1M cells | Coarser mesh, refined via independence study | Learning-scale; refine only where it changes the answer |
| Cell tabs modelled | Tabs omitted | Heat source is the cell body; tabs add geometry, not insight |

Each simplification is a stated engineering choice, not an oversight — the physics demonstrated (coupled solid–fluid heat transfer) is unchanged.

## 4. Geometry

| Part | Dimensions | Material |
|---|---|---|
| Battery cell | 118 × 63 × 10 mm | Li-ion (solid, heat source) |
| Cold plate | 118 × 63 × 7 mm | Aluminium |
| Channels (×5) | 5 × 5 mm, straight, along the 118 mm length | Fluid (water / glycol) |

Cooling is **face-type**: the plate contacts the large 118 × 63 face, maximising contact area. Heat path: cell → plate → coolant → outlet.

| | |
|---|---|
| ![Isometric assembly](geometry/assembly-iso.png) | ![Channels in plate](geometry/cross-section.png) |
| *Isometric (transparent): 5 channels embedded in the plate* | *End cross-section: 5×5 mm channels, 1 mm plate walls separating coolant from the cell* |

## 4a. Mesh

Structured hexahedral mesh built in Ansys Meshing.

| Setting | Value | Reason |
|---|---|---|
| Method | MultiZone (Hexa) | all bodies prismatic -> clean aligned hex, low numerical diffusion |
| Element size | 1 mm | matched to the smallest feature (the 1 mm wall); the default (~13 mm) collapsed the thin walls into zero-quality slivers |
| Inflation | Program Controlled, 5 layers, growth 1.2 | resolves the thermal boundary layer in the water (Pr = 7) on all channel walls |
| Elements | 187,384 (all Hex8) | within the Ansys Student ~512k cap |
| Orthogonal quality | min 0.707, avg 0.94 | well above the 0.2 bar |
| Skewness | max 0.50, avg 0.13 | well below the 0.9 bar |

The 1 mm element size is what creates proper cells across the thin 1 mm plate wall between each channel and the cell. Inflation adds thin near-wall layers inside the channels where the water's temperature gradient is steepest. The entrance-length check (section 8) confirms the flow is fully developed, so the mesh need not resolve a long developing region.

| | |
|---|---|
| ![Full mesh](mesh/mesh-full.png) | ![Inflation](mesh/mesh-inflation.png) |
| *Full hexahedral mesh (187k cells)* | *Channel cross-section: inflation layers resolving the near-wall boundary layer* |

## 5. Material & source properties

**Solids** (battery heat applied as a volumetric source):

| Material | ρ (kg/m³) | cp (J/kg·K) | k (W/m·K) | Role |
|---|---|---|---|---|
| Battery (Li-ion) | 2500 | 1000 | 3 | heat source; low k builds the internal hotspot |
| Aluminium plate | 2719 | 871 | 202.4 | spreads heat, near-isothermal |

**Coolants:**

| Property | Water | 50% Ethylene-glycol |
|---|---|---|
| ρ (kg/m³) | 998.2 | 1087 |
| cp (J/kg·K) | 4184 | 3285 |
| k (W/m·K) | 0.598 | 0.37 |

## 6. Boundary conditions & solver

| Setting | Value |
|---|---|
| Analysis | Transient, marched to steady state |
| Solver | Pressure-based |
| Energy | On |
| Flow | Laminar (Re < 2300) |
| Inlet | Mass-flow, T = 26.85 °C; 1e-5 and 1e-4 kg/s |
| Outlet | Pressure-outlet, 0 Pa gauge |
| Cooled outer walls | Convection, h = 5 W/m²·K, T∞ = 300 K |

Governing balance in every solid cell: ρ·cp·∂T/∂t = ∇·(k∇T) + q_gen. Heat crosses the cell–plate and plate–fluid contacts through coupled interfaces.

> **Outlet note:** Case 1 was first run with an `outflow` outlet, which leaves the absolute pressure floating, so inlet and outlet read the same huge offset and the real ΔP (~0.1 Pa) was lost. Switching to a `pressure-outlet` at 0 Pa gauge anchors the datum and makes ΔP readable. This is physically valid here because the hydrodynamic entrance length (~1 mm) is far shorter than the channel, so the flow is fully developed well before the exit (see §8).

## 7. Planned runs

Each case is run to **steady state** — the transient is marched until the T_max monitor flattens and the energy balance closes — giving the design-limiting peak temperature. The same criterion is applied to all four cases for a consistent comparison.

| Case | Coolant | Mass flow (kg/s) |
|---|---|---|
| 1 | Water | 1e-4 |
| 2 | Water | 1e-5 |
| 3 | 50% glycol | 1e-4 |
| 4 | 50% glycol | 1e-5 |

## 7a. Physical sanity checks (first principles, no reference needed)

- **Outlet temperature bracketed:** inlet 300 K < outlet 323.65 K < T_max 326.21 K. The coolant leaves warmer than it entered but below the solid's peak — it cannot exceed what it is cooling. ✅
- **Temperature gradient direction:** coolest near the inlet (fresh water), hottest downstream (warmed water) — the expected conjugate-heat-transfer behaviour, visible in the contour. ✅
- **Steady-state energy balance** — at true steady state, generation = removal and the storage term vanishes. Worked term by term:

<details>
<summary>Worked energy balance (click to expand)</summary>

**Heat generated** (volumetric source × cell volume):

$$\dot{Q}_{gen} = q''' \cdot V_{batt} = (1.8\times10^{5})(7.43\times10^{-5}) = 13.4\ \mathrm{W}$$

where $V_{batt} = 0.118\times0.063\times0.010 = 7.43\times10^{-5}\ \mathrm{m^3}$.

**Heat carried off by the coolant** (mass flow absorbing energy as its temperature rises):

$$\dot{Q}_{cool} = \dot{m}\,c_p\,\Delta T_{cool} = (1\times10^{-4})(4184)(23.65) = 9.9\ \mathrm{W}$$

with $\Delta T_{cool} = T_{out}-T_{in} = 323.65-300 = 23.65\ \mathrm{K}$.

**Heat leaking through outer walls** (natural convection, $\dot{Q}_{wall}=h\,A\,\Delta T$):

$$\dot{Q}_{wall} = (5)(0.023)(22) \approx 2.5\ \mathrm{W}$$

Inputs:

$$h \approx 5\ \mathrm{W/m^2K}\ \text{(still air)}, \qquad \Delta T = \bar{T}_\mathrm{solid}-T_\mathrm{amb} = 322-300 = 22\ \mathrm{K}, \qquad A \approx 0.023\ \mathrm{m^2}$$

The mean solid temperature sits midway between $T_\mathrm{min}=317.71\ \mathrm{K}$ and $T_\mathrm{max}=326.21\ \mathrm{K}$; the area is two large faces $2(0.118\times0.063)=0.0149$ plus edge strips $\approx0.008$.

**Balance:**

$$\dot{Q}_{gen} \approx \dot{Q}_{cool} + \dot{Q}_{wall} \;\Rightarrow\; 13.4 \approx 9.9 + 2.5 = 12.4\ \mathrm{W}$$

The removal terms close on the 13.4 W source to within ~1 W (≈7%), the residual being hand-estimate error in the wall $h$ and area. Crucially the storage term has gone to zero — at the earlier 800 s snapshot ~3.7 W was still being absorbed by the solid; at steady state that term vanishes, which is exactly what "steady" means and what the flat T_max curve confirms. ✅

</details>

## 8. Verification & Validation

**Verification — are we solving the equations right?** (convergence, mesh independence)
- **Iterative convergence:** residuals fall and each time step converges within the inner-iteration cap; T_max and outlet-T monitors tracked over the run. ✅

![Scaled residuals](results/residuals.png)

*Scaled residuals. Continuity falls to ~1e-12, the momentum components to ~1e-16, and energy is well converged — each quantity flat over the final iterations, confirming the solution is iteratively converged.*
- **Mesh independence:** ✅ confirmed. Case 1 (steady) was re-run on a finer mesh (element size 0.7 mm, refinement ratio r = 1.43, ~2.8x the cells) and compared to the baseline:

| Quantity | Baseline (1.0 mm, 187,384 cells) | Fine (0.7 mm, 523,900 cells) | Change |
|---|---|---|---|
| T_max | 326.21 K | 326.09 K | -0.12 K (0.5% of the 26 K rise) |
| T_min | 317.71 K | 317.39 K | -0.32 K |
| Outlet T (mass-weighted) | 323.65 K | 323.56 K | -0.10 K |
| dP (inlet, area-weighted) | 0.1051 Pa | 0.1073 Pa | +0.0022 Pa (+2.1%) |

T_max — the design-limiting quantity — changes by only 0.12 K, far below the ~1-2 K (≈1-2%) bar, so the solution is mesh-independent and the baseline 1 mm mesh is validated for the full case sweep. The quantity that moves most (dP, +2.1%) moves *toward* the independent analytical Hagen-Poiseuille value (0.107 Pa), confirming the result is in the asymptotic convergence range (refinement improves agreement rather than wandering). Temperatures are judged by absolute change, not percent-of-Kelvin (the Kelvin offset would make a trivial change look large); dP is judged by percent-of-value since its datum is 0 Pa. Cases 2-4 are run on the cheaper validated 1 mm mesh.

**Validation — are we solving the right equations?** (vs the reference)

- **Convergence:** monitor residuals and a surface quantity (outlet T) per time step.
- **Mesh independence:** compare outlet temperature across mesh densities.
- **Validation:** check the max-temperature-vs-time trend against the reference — higher mass flow should give a lower peak; glycol should trend like water.
- **Fully-developed exit (BC justification):** hydrodynamic entrance length L_h = 0.05*Re*D_h = 1 mm and thermal L_t = 0.05*Re*Pr*D_h = 7 mm are both far smaller than the 118 mm channel, so the flow is fully developed well before the exit. This justifies the outlet BC and makes the inlet pressure (with a 0-Pa-gauge outlet) a valid pressure drop.
- **Inlet mass-flow interpretation (total, split across channels):** the reference specifies 1e-5 / 1e-4 kg/s and varies the number of channels (4 vs 5) to compare pressure drop. A fair channel-count comparison only holds if the **total** system flow is fixed and distributed among the channels (same pump duty), so the stated value is the total, not per-channel. In Fluent the single `inlet` zone spans all 5 channel mouths, so entering 1e-4 kg/s is the total and the solver splits it by area (~2e-5 kg/s each) — do **not** multiply by the channel count. This matches the Hagen-Poiseuille hand check (per-channel 2e-5 kg/s, u = 8e-4 m/s) which reproduced the CFD ΔP (0.105 Pa) to ~2%, confirming the case is internally self-consistent.
- **Velocity caveat (honest note):** the reference's reported channel velocity (0.04 m/s at 1e-4 kg/s) is far higher than the split value computed here (~8e-4 m/s), and even a single channel carrying the full flow gives only 0.004 m/s. This factor could not be reconciled from the paper — it is likely a manifold-throat velocity or a reporting inconsistency. The mass-flow interpretation is therefore held **consistent across all four cases**, and the reproduced **trends** (higher flow → lower peak; glycol tracks water; ΔP scales with flow) are treated as the validation target, with absolute velocity comparison taken with caution.

## 8a. Design targets (from the reference)

Li-ion cells operate best in a limited temperature window. The reference states:

| Target | Value | Source |
|---|---|---|
| Acceptable operating range | 20-60 degC (preferable 15-35 degC) | reference, Fig. 1 |
| Design target (max cell temperature) | <= 35 degC (308 K) | reference |
| Temperature uniformity, dT | <= ~5 K | common BTMS practice |

The reference also notes that **even the higher mass flow (1e-4 kg/s) does not fully bring the cell below 35 degC** — a benchmark our result should reproduce.

**Pass/fail used in this study (both, at every instant):** T_max < ~308 K (35 degC) AND dT < ~5 K.

**Case 1 compliance (steady state): 100% of the cell volume exceeds 35 degC.** Because the coldest point (T_min = 44.6 degC) is already above the 35 degC target, the entire cell — not just a hotspot — is non-compliant. This reproduces and sharpens the reference conclusion that the higher flow alone does not adequately cool the cell.

## 9. Results

### Case 1 — water, 1e-4 kg/s (steady state, pressure-outlet)

Run to **steady state** by marching the transient until the T_max monitor flattened (~2100 s of flow time; storage term → 0). Steady state is the design-limiting condition — the worst-case temperature the cell reaches under continuous discharge. Values read as: T_max/T_min = Max/Min on the battery volume; outlet T = mass-weighted average; ΔP = area-weighted average of static pressure on the inlet (outlet = 0, so the inlet reading is ΔP).

| Quantity | Value | Note |
|---|---|---|
| Max cell temperature, T_max | 326.21 K (53.1 degC) | hotspot at the downstream-top edge |
| Min cell temperature, T_min | 317.71 K (44.6 degC) | near the inlet |
| Temperature uniformity, dT = T_max - T_min | 8.50 K | above the ~5 K target |
| Outlet coolant temperature (mass-weighted) | 323.65 K | rise of 23.7 K above the 300 K inlet |
| Pressure drop, dP | 0.105 Pa | unchanged from the transient — pressure is set by the flow, not the thermal state |

**Reading of Case 1:** at steady state the cell reaches **53 degC** — well above the 35 degC ideal target, reproducing (and sharpening) the reference finding that even the higher flow does not adequately cool the cell. A clear temperature gradient develops along the flow direction (cooler at the fresh-water inlet, hotter downstream where the coolant has already warmed) — the expected conjugate-heat-transfer behaviour. The coolant leaves 23.7 K warmer, confirming real heat removal. The small gap T_max - T_outlet = 2.6 K shows the solid-to-coolant resistance is **not** the bottleneck; the cell is hot mainly because the coolant itself warmed 23.7 K (limited by mass-flow heat capacity) — which is exactly why higher flow helps, and what Cases 2-4 test.

![Battery temperature contour, steady state](results/temperature-battery-iso.png)

*Steady-state temperature on the battery (water, 1e-4 kg/s). Flow runs left to right: the inlet (upstream) end stays coolest where fresh water enters, and the peak sits at the downstream end — matching the first-principles prediction that the hotspot forms where the coolant has already warmed. Scale maxes at T_max = 326 K (53 degC).*

![Cross-section near the inlet](results/temperature-crosssection-inlet.png)

*Cross-section (YZ plane, 10 mm from the inlet). The five square channels carry cold fresh water (blue/green cores, ~300 K) surrounded by the warm solid (~320 K). The steep gradient from each cold core out to the solid is the coupled-wall heat extraction — the mechanism by which the coolant pulls heat from the cell. Near the outlet the same slice is almost uniformly hot, because the water has warmed to ~323 K by then; that contrast along the flow is why the hotspot sits downstream.*

**Transient vs steady:** at the earlier 800 s snapshot T_max was only 320.6 K (47.5 degC) — about 91% of the way to steady, with ~3.7 W still being stored. The warm-up time constant (~400 s observed; lumped estimate ~330 s) predicted settling around 1000-1500 s; the monitor confirmed it flat by ~2100 s. Reporting the steady value, not the mid-transient snapshot, gives the honest worst-case peak.

![Max temperature vs time](results/tmax-vs-time.png)

*T_max monitor vs flow time. The cell warms from 300 K and the curve flattens to the steady value (~326 K) by ~2100 s — the visual proof that steady state is reached (storage term -> 0). The exponential approach matches the estimated warm-up time constant. T_min follows the same shape, flattening at 317.7 K.*

**Pressure-drop validation (analytical ΔP by hand).** The pressure drop is the one quantity that can be checked fully from first principles, so it is the strongest validation here. 

<details>
<summary>Worked analytical pressure drop (click to expand)</summary>

Per channel the flow is $\dot{m}_{ch} = \dot{m}/5 = 2\times10^{-5}$ kg/s through a 5 mm square duct, L = 118 mm:

$$u = \frac{\dot{m}_{ch}}{\rho A_{ch}} = \frac{2\times10^{-5}}{(998.2)(2.5\times10^{-5})} = 8.0\times10^{-4}\ \text{m/s}, \qquad Re = \frac{\rho u D_h}{\mu} = \frac{(998.2)(8.0\times10^{-4})(5\times10^{-3})}{1.0\times10^{-3}} \approx 4$$

For fully-developed laminar flow in a **square** duct the friction factor is $f = C/Re$ with $C = 56.9$ (Darcy; a circular pipe would use 64):

$$\Delta P = f\,\frac{L}{D_h}\,\frac{\rho u^2}{2} = \frac{56.9}{4}\cdot\frac{0.118}{0.005}\cdot\frac{(998.2)(8.0\times10^{-4})^2}{2} = (14.2)(23.6)(3.19\times10^{-4}) \approx 0.107\ \text{Pa}$$

| Source | ΔP |
|---|---|
| Analytical (square-duct Hagen-Poiseuille) | 0.107 Pa |
| CFD (pressure-outlet run) | 0.105 Pa |
| **Agreement** | **within ~2 %** |

The two agree to ~2 %, an independent confirmation that the solver resolves the channel flow correctly. (The simpler circular form $\Delta P = 32\mu L u / D_h^2$ gives 0.121 Pa; the square-duct factor 56.9 is the correct one and lands closer.)

</details>

 Pumping cost is negligible at this Re ~ 4 crawl. Temperatures are essentially unchanged from the earlier `outflow` run, confirming the outlet-BC switch only fixes the pressure reference, not the thermal field.

_To add: temperature contours (cell + plate), the T_max-vs-time curve, and the Cases 2-4 comparison (water vs glycol, flow rate)._

## 10. What this case demonstrates

- Conjugate heat transfer (solid conduction coupled to channel flow)
- Transient thermal response of a discharging cell
- Effect of coolant choice and flow rate on cooling performance
- The pumping-power vs cooling trade-off (pressure drop vs temperature)

---

*Tools: ANSYS Fluent (student) · SpaceClaim · Ansys Meshing · Python (post-processing)*

## 10a. Key learnings

- **Material properties matter even with a fixed heat source.** The cell's low conductivity (k = 3) is what builds the internal hotspot; modelling it as aluminium would erase it. The source sets *how much* heat; the material sets *where it goes*.
- **Different materials at an interface need a coupled wall, not an interior face** — so each side keeps its own conductivity and the temperature gradient can kink while flux stays continuous.
- **Mesh cell size must match the smallest feature.** A default size far larger than the 1 mm wall collapsed cells to zero quality; matching it fixed the mesh.
- **Low-conductivity (fluid) walls, not high-conductivity (metal) walls, need near-wall refinement.** Aluminium is near-isothermal (gentle gradient); the steep gradient is in the water, so inflation goes there.
- **A floating pressure reference hides ΔP.** `outflow` leaves absolute pressure undefined; a `pressure-outlet` datum makes ΔP readable — and only pressure *differences* are physical anyway.
- **Peak temperature and uniformity (ΔT) are independent targets** — a uniformly hot cell still fails on safety; both must pass.

## 11. Engineering Log — Problems Encountered & How They Were Resolved

A record of the real obstacles in this study and the reasoning used to resolve them — the debugging, not just the final numbers.

| # | Problem | Diagnosis | Resolution |
|---|---|---|---|
| 1 | Mesh **Method dropdown / New Sketch unavailable** | The method was inserted before any bodies were selected, so the Details panel kept showing body properties instead of the method | Select all bodies in the graphics window first, then Insert → Method → **MultiZone (Hexa)** |
| 2 | Sketch reported **over-constrained** | The rectangle was snapped corner-to-corner *and* dimensioned — its size was defined twice | Delete the redundant dimension; the corner coincidences already fix the size |
| 3 | Fluent **froze on save / initialize** | Working directory was on a OneDrive-synced path, so file writes stalled | Moved the project to a **local, non-synced folder**; saves then complete instantly |
| 4 | Mesh **min orthogonal quality = 0** (error cells) | The default element size (~13 mm) was far larger than the 1 mm plate walls, so cells collapsed into zero-quality slivers | Set **Element Size = 1 mm** (matched to the smallest feature); min quality jumped 0 → 0.76 |
| 5 | Warning: **interior face between different materials** (battery ↔ plate) | A plain interior face cannot give each side its own conductivity (k = 3 vs 202), so the interface flux is mis-computed | `/mesh/modify-zones/slit-interior-between-diff-materials` converts it to a **coupled wall** pair — each side keeps its own k and the solver balances the flux for the interface temperature |
| 6 | Coolant was **touching the cell directly** | Channels were initially placed at the battery interface (Option A) | Body-translate the 5 channels 1 mm into the plate (**Option B**) → a 1 mm aluminium wall separates coolant from the cell: a true cold plate |
| 7 | **Pressure drop unreadable** (inlet = outlet = 5.43×10⁸ Pa) | The `outflow` BC leaves absolute pressure floating, so ΔP is lost below display precision | Switch the outlet to **pressure-outlet at 0 Pa gauge** to anchor the datum; the entrance-length check (L_h = 1 mm, L_t = 7 mm ≪ 118 mm) confirms fully-developed flow, so inlet pressure = a valid ΔP |

---

## Tools
ANSYS Fluent 2025 R2 (Student) - SpaceClaim/DesignModeler - Ansys Meshing - transient laminar CHT.

## References
- B. W. Riyandwita, S. A. Pradanawati, M. Nazri (2022), *Variations in Mass Flow Rate and Number of Channels in the Prismatic Form Lithium-Ion Battery Cell Cooling System Using Water Cooling and Ethylene Glycol by CFD Method*, ICO-SEID 2022. DOI 10.4108/eai.23-11-2022.2341544. - primary reproduction source.
- S. Panchal, R. Khasow, I. Dincer, M. Agelin-Chaab, R. Fraser, M. Fowler, *Thermal design and simulation of mini-channel cold plate for water-cooled large-sized prismatic lithium-ion battery*, University of Waterloo. - cold-plate CFD methodology basis.
