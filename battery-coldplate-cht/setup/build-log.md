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
