# Build Log — Battery Cold-Plate CHT

A step-by-step record of geometry, mesh, and setup decisions. Each entry: what was done and why.

## Geometry (DesignModeler)

Tool choice: **DesignModeler** over SpaceClaim — sketch-based and precise, best suited to exact rectangular dimensions and straightforward fluid/solid tagging and Named Selections.

### Step 1 — Units
- **Action:** Opened DesignModeler, set working units to **Millimeter**.
- **Decision:** Geometry built in mm (dimensions are 5–118 mm). Avoids decimal-point errors of working in metres. Fluent reads true size at mesh import; a units mismatch is the most common silent beginner error, so units are locked before any sketch.
