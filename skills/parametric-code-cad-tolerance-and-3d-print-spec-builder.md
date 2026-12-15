# Parametric Code-CAD Tolerance & 3D Print Spec Framework

Use this framework in ChatGPT, Claude, or Zoo Design Studio to produce exact millimeter B-rep Code-CAD scripts that print cleanly on Print #1 and export CNC-ready `.STEP` files.

## Non-Negotiable Code-CAD & Fabrication Rules
- Never use organic mesh AI (TRELLIS/Meshy/Tripo) for dimension-critical brackets or enclosures.
- NDA Privacy Gate: Local Apache-2.0 `build123d` ($0 air-gapped) or Zoo Plus ($20/mo with manual opt-out ON) / Zoo Pro ($99/mo excluded by default) — NEVER Zoo Free on proprietary IP!
- Named mm constants at top of file: walls >=1.6 mm, bolts nominal +0.35 mm, mating gaps +0.25 mm, print-bed chamfer 0.6–0.8 mm, overhangs <=45 deg.
- Apply fillets/chamfers LAST after booleans; assert `len(part.solids()) == 1`, `part.is_valid()`, exact mm bbox, and `part.volume > 0`.
- Export both `.step` (CNC) and binary `.stl` (`tolerance=0.01`) in millimeters.
