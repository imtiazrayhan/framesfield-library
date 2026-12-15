---
name: blender-mocap-unirig-prep
description: Clean single-camera AI motion capture and MIT VAST AI UniRig characters with verified FFmpeg 60fps CFR video prep, Blender Python 4-pass binomial F-curve de-jittering and Z=0 floor clamping, pre/post-UniRig 4-bone weight normalization for Unreal/Unity/glTF, and commercial Plask Motion vs. non-commercial SMPL-X license guardrails.
---

# Blender MoCap De-Jitter, IK Floor Lock & UniRig Prep Skill

## 1. Mandatory Commercial License Gate
- **Commercial Single-Camera MoCap:** Route paid games, client films, and ads through **Plask Motion Standard** (`$18/mo` annual, `10m/mo`) or **Pro** (`$50/mo` annual, `1hr/mo`). **NEVER** use Plask Free (`15s/day`, personal evaluation only) or academic **GVHMR / SMPL / SMPL-X** weights in commercial products without explicit MPI/Meshcapade commercial licensing.
- **Universal Non-Human / Creature Rigging:** Use **MIT VAST AI UniRig** (`github.com/VAST-AI-Research/UniRig`, `12–16GB+` CUDA locally or Replicate/ComfyUI burst) for quadrupeds, dragons, tails, wings, mechs, and stylized characters where Adobe Mixamo fails.

## 2. Step 0: Conform Smartphone VFR Footage to Strict 60fps CFR (Before MoCap Upload)
```bash
ffmpeg -v warning -y -i raw_phone_take.mov \
  -vf "fps=60,scale=1920:-2" -c:v libx264 -crf 16 -pix_fmt yuv420p -an \
  mocap_60fps_cfr.mp4
```

## 3. Blender Python: 4-Pass Binomial F-Curve De-Jitter & Floor Clamp (`blender_smooth_mocap_fcurves.py`)
Run in Blender Scripting tab (or `blender -b scene.blend --python blender_smooth_mocap_fcurves.py`) with the imported Plask Armature selected:
```python
import bpy

ITERATIONS = 4   # 3-6 passes erases high-frequency wrist/ankle vibration while keeping crisp attacks
FLOOR_Z = 0.0

arm = bpy.context.active_object
assert arm and arm.type == "ARMATURE", "Select the imported MoCap Armature object first!"
assert arm.animation_data and arm.animation_data.action, "Armature has no active Animation Action!"

raw_action = arm.animation_data.action
backup = raw_action.copy()
backup.name = f"{raw_action.name}_RAW_BACKUP"

smoothed = 0
for fc in raw_action.fcurves:
    if "rotation_euler" in fc.data_path or "rotation_quaternion" in fc.data_path:
        pts = fc.keyframe_points
        n = len(pts)
        if n < 5:
            continue
        vals = [p.co[1] for p in pts]
        for _ in range(ITERATIONS):
            nxt = vals[:]
            for i in range(1, n - 1):
                nxt[i] = 0.25 * vals[i - 1] + 0.50 * vals[i] + 0.25 * vals[i + 1]
            vals = nxt
        for p, v in zip(pts, vals):
            p.co[1] = v
        fc.update()
        smoothed += 1
    elif fc.data_path.endswith("location") and fc.array_index == 2:
        if any(k in fc.data_path.lower() for k in ("foot", "toe", "ankle")):
            for p in fc.keyframe_points:
                if p.co[1] < FLOOR_Z:
                    p.co[1] = FLOOR_Z
            fc.update()

print(f"OK: backed up '{backup.name}', smoothed {smoothed} rotation F-curves ({ITERATIONS} passes), clamped Z>={FLOOR_Z}.")
```

## 4. Blender Python: Pre-UniRig Grounding & Post-UniRig 4-Bone Normalizer (`blender_unirig_prep_and_normalize.py`)
- Run `MODE = "PRE_RIG"` BEFORE sending an AI 3D mesh to UniRig (verifies `<65k` tris, ideal `15k–50k`, seats soles on `Z=0`, applies all transforms).
- Run `MODE = "POST_RIG"` AFTER importing the UniRig-skinned mesh back into Blender (prunes stray `<0.02` weights with `keep_single=True` to prevent world-origin spikes, enforces UE5/Unity/glTF 4-bone GPU limit, normalizes to `1.0`).
```python
import bpy
from mathutils import Vector

MODE = "POST_RIG"  # Switch to "PRE_RIG" before UniRig; "POST_RIG" after UniRig
WEIGHT_CUTOFF = 0.02
MAX_BONES = 4

obj = bpy.context.active_object
assert obj and obj.type == "MESH", "Select your character/creature Mesh object first!"

if MODE == "PRE_RIG":
    bpy.ops.object.transform_apply(location=False, rotation=True, scale=True)
    bbox_world = [obj.matrix_world @ Vector(corner) for corner in obj.bound_box]
    min_z = min(v.z for v in bbox_world)
    mid_x = 0.5 * (min(v.x for v in bbox_world) + max(v.x for v in bbox_world))
    mid_y = 0.5 * (min(v.y for v in bbox_world) + max(v.y for v in bbox_world))
    obj.location.x -= mid_x
    obj.location.y -= mid_y
    obj.location.z -= min_z
    bpy.ops.object.transform_apply(location=True, rotation=False, scale=False)
    tri_count = sum(len(p.vertices) - 2 for p in obj.data.polygons)
    print(f"PRE_RIG OK on '{obj.name}': centered, feet on Z=0, {tri_count} tris (ideal: 15,000-50,000).")
    if tri_count > 65000:
        print("WARNING: Mesh exceeds 65k tris - add Decimate modifier before running UniRig!")

elif MODE == "POST_RIG":
    assert len(obj.vertex_groups) > 0, "Mesh has no UniRig vertex groups yet!"
    bpy.ops.object.mode_set(mode="WEIGHT_PAINT")
    bpy.ops.object.vertex_group_clean(group_select_mode="ALL", limit=WEIGHT_CUTOFF, keep_single=True)
    bpy.ops.object.vertex_group_limit_total(group_select_mode="ALL", limit=MAX_BONES)
    bpy.ops.object.vertex_group_normalize_all(group_select_mode="ALL", lock_active=False)
    bpy.ops.object.mode_set(mode="OBJECT")
    print(f"POST_RIG OK on '{obj.name}': cleaned <{WEIGHT_CUTOFF}, capped {MAX_BONES} bones/vert, normalized 1.0.")
```

## 5. Rigid Props & Game-Engine FBX Export Gate
1. **Rigid Armor/Weapons:** Never leave solid metal helmets, shoulder pads, or backpacks soft-skinned by UniRig. Separate (`Edit Mode -> P -> By Loose Parts`), remove all vertex groups on the prop, and rigid-parent (`Ctrl+P -> Bone`).
2. **Foot-Slide Lock:** Scale imported mocap hip translation to match your target character's leg ratio, then pin planted stance feet to `Z=0` via IK target + Floor constraint before baking (`Pose -> Animation -> Bake Action -> Visual Keying + Clear Constraints`).
3. **Export Settings:** Export FBX with `Scale 1.0`, `Forward -Y / Up Z` (Unreal/Blender standard; verify Unity `Apply Transform`), `Bake Animation ON`, `Add Leaf Bones OFF`.
