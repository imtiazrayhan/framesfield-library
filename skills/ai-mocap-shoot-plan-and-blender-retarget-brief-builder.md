# AI MoCap Shoot Plan & Blender UniRig Retarget Brief Framework

Use this framework in ChatGPT or Claude to generate studio-accurate single-camera filming checklists, commercial license routing, MIT UniRig pre-rig prep rules, and Blender F-curve cleanup plans.

## Non-Negotiable Production Rules
- Conform raw iPhone/Android VFR takes to strict 60fps CFR via FFmpeg before uploading to Plask Motion.
- Lock tripod, shoot >=1/120s shutter, fitted clothes, full head-to-toe framing + 1.5s A-pose calibration slate.
- Block academic GVHMR/SMPL-X weights on commercial games/films; require paid Plask Standard ($18/mo annual) or Pro ($50/mo annual).
- Pre-clean UniRig meshes to 15k–50k tris, open stance, feet on Z=0, Ctrl+A Apply All; post-clean with `<0.02` prune (`keep_single=True`), 4-bone cap, normalize 1.0, and rigid-parented armor/props.
- Smooth raw mocap with 4-pass binomial rotation smoothing, match hip scale, lock stance feet to Z=0 via IK, and export FBX (`Forward -Y / Up Z`, `Add Leaf Bones OFF`).
