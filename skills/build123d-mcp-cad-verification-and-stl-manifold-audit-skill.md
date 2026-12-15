---
name: build123d-mcp-cad-audit
description: Author and verify watertight mechanical B-rep parts in local Apache-2.0 build123d / build123d-mcp or Zoo.dev KCL with 4 mandatory solid assertions (len==1, is_valid, mm bbox, volume>0), a zero-dependency Python binary STL manifold & scale auditor, PrusaSlicer CLI handoff, and strict NDA privacy rules blocking Zoo Free training exposure.
---

# build123d-mcp CAD Verification & Binary STL Manifold Audit Skill

## 1. Mandatory Kernel & NDA Privacy Gate
- **Air-Gapped / Proprietary IP (`$0`):** Default to local Apache-2.0 **`build123d`** (`pip install build123d`) + **`build123d-mcp`** running on CPU. Zero geometry leaves the workstation.
- **Visual Hybrid CAD + Git KCL:** Use **Zoo.dev Design Studio / KCL (`Apache 2.0`)** ONLY on **Zoo Pro** (`$99/mo`, 2,500m, excluded from training by default) or **Zoo Plus** (`$20/mo`, 400m) AFTER confirming the account's manual training opt-out toggle is ON. **HARD BLOCK:** NEVER send proprietary designs to **Zoo Free** (`$0`, 20m/mo — NO data training opt-out!). Failed Zoo API calls cost `$0`.
- **Never Use Sculptural Mesh AI** (TRELLIS/Meshy/Tripo) for bolt-critical enclosures, brackets, gears, or CNC `.STEP` blueprints.

## 2. Mandatory build123d Closed-Loop Authoring & 4-Assertion Gate
Rules for every `build123d` Python script executed directly or via `build123d-mcp`:
1. Declare ALL dimensions at the top as named millimeter constants (`>=1.6 mm` walls, `+0.35 mm` bolt holes, `+0.25 mm` sliding gaps, `0.6–0.8 mm` bottom bed chamfer).
2. Perform ALL base extrusions and boolean subtractions FIRST; run edge `fillet()` and bottom `chamfer()` LAST (avoids `BRep_API` crashes).
3. **NEVER finish a CAD task without running and passing all 4 assertions below:**

```python
from build123d import export_step, export_stl

def verify_and_export(part, expected_xyz_mm, stem_name, tol_mm=0.05):
    bb = part.bounding_box()
    assert len(part.solids()) == 1, f"Disconnected solids: {len(part.solids())} (fix floating boss/rib!)"
    assert part.is_valid(), "Invalid OpenCASCADE B-rep topology!"
    assert part.volume > 0, "Zero/negative solid volume!"
    actual = (bb.size.X, bb.size.Y, bb.size.Z)
    for axis, got, want in zip(("X", "Y", "Z"), actual, expected_xyz_mm):
        assert abs(got - want) <= tol_mm, f"{axis}-axis mismatch: got {got:.3f}mm, expected {want:.3f}mm"
    export_step(part, f"{stem_name}.step")
    export_stl(part, f"{stem_name}.stl", tolerance=0.01, angular_tolerance=0.1, ascii_format=False)
    print(f"CAD VERIFIED -> {stem_name}.step & {stem_name}.stl ({actual[0]:.2f}x{actual[1]:.2f}x{actual[2]:.2f} mm)")
```

## 3. Zero-Dependency Binary STL Manifold, Scale & PLA Audit Gate (`audit_stl_manifold.py`)
Run on EVERY exported `.stl` (from `build123d`, `Zoo.dev`, Blender, or OpenSCAD) before slicing. Catches open edges (`non_manifold > 0`), degenerate triangles, and 1000× meter-export bugs (`max_dim < 2.0 mm`):
```python
#!/usr/bin/env python3
import struct, sys
from collections import Counter

def audit_binary_stl(path: str):
    with open(path, "rb") as f:
        f.read(80)
        count = struct.unpack("<I", f.read(4))[0]
        edges = Counter()
        min_v, max_v = [float("inf")] * 3, [float("-inf")] * 3
        vol_mm3, degen = 0.0, 0
        for _ in range(count):
            d = struct.unpack("<12fH", f.read(50))
            pts = [tuple(round(x, 4) for x in d[i : i + 3]) for i in (3, 6, 9)]
            for p in pts:
                for k in range(3):
                    min_v[k], max_v[k] = min(min_v[k], p[k]), max(max_v[k], p[k])
            if len(set(pts)) < 3:
                degen += 1
            for k in range(3):
                edges[tuple(sorted((pts[k], pts[(k + 1) % 3])))] += 1
            a, b, c = pts
            vol_mm3 += (
                a[0] * (b[1] * c[2] - b[2] * c[1])
                - a[1] * (b[0] * c[2] - b[2] * c[0])
                + a[2] * (b[0] * c[1] - b[1] * c[0])
            ) / 6.0
    bad = sum(1 for v in edges.values() if v != 2)
    dims = [round(max_v[k] - min_v[k], 3) for k in range(3)]
    cm3 = round(abs(vol_mm3) / 1000.0, 3)
    print(f"STL AUDIT: {path} | {dims[0]}x{dims[1]}x{dims[2]} mm | {cm3} cm^3 (~{cm3*1.24:.1f}g PLA) | non_manifold={bad} | degen={degen}")
    if max(dims) < 2.0:
        raise SystemExit("FAIL: max dimension < 2.0 mm (1000x meter-vs-mm scale bug!)")
    if bad > 0 or degen > 0:
        raise SystemExit(f"FAIL: leaky/degenerate STL (non_manifold={bad}, degen={degen})")

if __name__ == "__main__":
    audit_binary_stl(sys.argv[1])
```

## 4. Headless Slicer Handoff (Optional PrusaSlicer CLI)
```bash
prusa-slicer --export-gcode --load ./profiles/petg_04mm.ini \
  --output ./out/part.gcode ./out/part.stl
```
