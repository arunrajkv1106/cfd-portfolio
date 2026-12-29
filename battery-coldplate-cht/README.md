# Battery Cold-Plate Conjugate Heat Transfer (CHT)

Liquid-cooled thermal management of a prismatic lithium-ion cell in ANSYS Fluent — from geometry and meshing through a transient CHT solve to a parametric study of coolant type and flow rate, benchmarked against published trends.

**Status:** 🟡 In progress — geometry & meshing stage. A simplified straight-channel reproduction of a published mini-channel cold-plate study, chosen so the full workflow (geometry → mesh → coupled solve → validation) can be completed and defended end to end.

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

**Battery:** ρ = 2500 kg/m³, cp = 1000 J/kg·K, k = 3 W/m·K. Discharge heat applied as a volumetric source.

**Aluminium plate:** ρ = 2719 kg/m³, cp = 871 J/kg·K, k = 202.4 W/m·K.

**Coolants:**

| Property | Water | 50% Ethylene-glycol |
|---|---|---|
| ρ (kg/m³) | 998.2 | 1087 |
| cp (J/kg·K) | 4184 | 3285 |
| k (W/m·K) | 0.598 | 0.37 |

## 6. Boundary conditions & solver

| Setting | Value |
|---|---|
| Analysis | Transient |
| Solver | Pressure-based |
| Energy | On |
| Flow | Laminar (Re < 2300) |
| Inlet | Mass-flow, T = 26.85 °C; 1e-5 and 1e-4 kg/s |
| Outlet | Outflow |
| Cooled outer walls | Convection, h = 5 W/m²·K, T∞ = 300 K |

Governing balance in every solid cell: ρ·cp·∂T/∂t = ∇·(k∇T) + q_gen. Heat crosses the cell–plate and plate–fluid contacts through coupled interfaces.

## 7. Planned runs

| Case | Coolant | Mass flow (kg/s) |
|---|---|---|
| 1 | Water | 1e-4 |
| 2 | Water | 1e-5 |
| 3 | 50% glycol | 1e-4 |
| 4 | 50% glycol | 1e-5 |

## 8. Verification & validation

- **Convergence:** monitor residuals and a surface quantity (outlet T) per time step.
- **Mesh independence:** compare outlet temperature across mesh densities.
- **Validation:** check the max-temperature-vs-time trend against the reference — higher mass flow should give a lower peak; glycol should trend like water.
- **Fully-developed exit (BC justification):** hydrodynamic entrance length L_h = 0.05*Re*D_h = 1 mm and thermal L_t = 0.05*Re*Pr*D_h = 7 mm are both far smaller than the 118 mm channel, so the flow is fully developed well before the exit. This justifies the outlet BC and makes the inlet pressure (with a 0-Pa-gauge outlet) a valid pressure drop.

## 8a. Design targets (from the reference)

Li-ion cells operate best in a limited temperature window. The reference states:

| Target | Value | Source |
|---|---|---|
| Acceptable operating range | 20-60 degC (preferable 15-35 degC) | reference, Fig. 1 |
| Design target (max cell temperature) | <= 35 degC (308 K) | reference |
| Temperature uniformity, dT | <= ~5 K | common BTMS practice |

The reference also notes that **even the higher mass flow (1e-4 kg/s) does not fully bring the cell below 35 degC** — a benchmark our result should reproduce.

**Pass/fail used in this study (both, at every instant):** T_max < ~308 K (35 degC) AND dT < ~5 K.

## 9. Results

### Case 1 — water, 1e-4 kg/s (transient, 800 s)

| Quantity | Value | Note |
|---|---|---|
| Max cell temperature, T_max | 320.6 K (47.5 degC) | hotspot at the downstream end |
| Min cell temperature, T_min | 313.9 K (40.8 degC) | near the inlet |
| Temperature uniformity, dT = T_max - T_min | 6.7 K | slightly above the ~5 K target |
| Outlet coolant temperature | 318.4 K | rise of 18.4 K above the 300 K inlet |
| Pressure drop, dP | ~0.1 Pa (negligible) | see note below |

**Reading of Case 1:** the cell heats from 300 K to ~47.5 degC — above the 35 degC ideal target, consistent with the reference finding that even the higher flow does not fully reach 35 degC. A clear temperature gradient develops along the flow direction (cooler at the fresh-water inlet, hotter downstream where the coolant has already warmed) — the expected conjugate-heat-transfer behaviour. The coolant leaves 18 K warmer, confirming real heat removal.

**Pressure-drop note:** with the `outflow` outlet the absolute pressure field floats, so inlet and outlet both read ~5.43e8 Pa (an arbitrary offset) and their difference is lost below display precision. The physical dP is tiny — a Hagen-Poiseuille estimate gives ~0.1 Pa, because the flow is a crawl (Re ~ 4) — so pumping cost is negligible at this flow. Temperatures are unaffected (incompressible flow: T is independent of the absolute pressure level). Remaining cases use a `pressure-outlet` at 0 Pa gauge to anchor the field and read dP directly.

_To add: temperature contours (cell + plate), the T_max-vs-time curve, and the Cases 2-4 comparison (water vs glycol, flow rate)._

## 10. What this case demonstrates

- Conjugate heat transfer (solid conduction coupled to channel flow)
- Transient thermal response of a discharging cell
- Effect of coolant choice and flow rate on cooling performance
- The pumping-power vs cooling trade-off (pressure drop vs temperature)

---

*Tools: ANSYS Fluent (student) · SpaceClaim · Ansys Meshing · Python (post-processing)*

## 11. Engineering log — problems encountered & how they were resolved

Real issues hit during the build and how each was diagnosed and fixed.

| # | Problem | Cause | Resolution |
|---|---|---|---|
| 1 | Mesh **Method dropdown / New Sketch unavailable** | The method was inserted before any bodies were selected, so the Details panel kept showing body properties instead of the method | Select all bodies in the graphics window first, then right-click → Insert → Method → MultiZone (Hexa) |
| 2 | Sketch reported **over-constrained** | The rectangle was snapped corner-to-corner *and* dimensioned — its size was defined twice | Delete the redundant dimension; the corner coincidences already fix the size |
| 3 | Fluent **froze on save / initialize** | The working directory was on a OneDrive-synced path, so file writes stalled | Moved the project to a local, non-synced folder; Ctrl+S then saves instantly |
| 4 | Mesh **min orthogonal quality = 0** (error cells) | The default element size (~13 mm) was far larger than the 1 mm plate walls, so cells collapsed into zero-quality slivers | Set Element Size = 1 mm (matched to the smallest feature); min quality jumped 0 → 0.76 |
| 5 | Warning: **interior face between different materials** (battery ↔ plate) | A plain interior face cannot give each side its own conductivity (k = 3 vs 202), so it mis-computes the interface | `/mesh/modify-zones/slit-interior-between-diff-materials` converts the interior face into a **coupled wall** pair (each side keeps its own k; the solver balances the flux for the interface temperature) |
| 6 | Coolant was **touching the cell directly** | Channels were initially placed at the battery interface (Option A) | Body-translate the 5 channels 1 mm into the plate (Option B) → a 1 mm aluminium wall separates coolant from the cell — a true cold plate |
| 7 | **Pressure drop unreadable** (inlet = outlet = 5.43×10⁸ Pa) | The `outflow` BC leaves the absolute pressure floating, so ΔP is lost below display precision | Switch the outlet to `pressure-outlet` at 0 Pa gauge to anchor the datum; the entrance-length check (L_h = 1 mm, L_t = 7 mm ≪ 118 mm channel) confirms fully-developed flow, so inlet pressure = a valid ΔP |

**What this log demonstrates:** each fix came from understanding the *cause* — a units/feature-size mismatch, a material-interface treatment, a floating pressure reference — not from trial and error. That diagnostic habit is the transferable skill.
