---
name: splat-transform-3dgs
description: Execute commercial-safe 3D Gaussian Splatting (3DGS) capture prep, coordinate normalization, and 10x-20x web compression via FFmpeg and MIT @playcanvas/splat-transform CLI. Fixes upside-down OpenCV (+Y down) axes (-r 180,0,0), prunes NaN and low-opacity floaters, strips degree-3 SH bands into mobile .SOG and archival .SPZ bundles, migrates shutting-down World Labs Marble exports (Jan 8, 2027), and blocks non-commercial Apple ml-sharp or Postshot Free in paid work.
---

# PlayCanvas splat-transform & 3DGS Delivery Skill

## 1. Commercial License & Vendor Sunset Gate (ALWAYS Audit First)
- **Commercial-Safe Local Trainers (NVIDIA CUDA 7.5+):**
  - **LichtFeld Studio (`GPLv3`, `$0` built from source):** Requires NVIDIA CUDA Compute Capability 7.5+, Driver 570+, CUDA 12.8+. Commercial asset export (`.PLY`/`.SPZ`/`.SOG`/`.USDZ`/HTML) is permitted; copyleft applies only to redistributing modified app binaries.
  - **Jawset Postshot:** Require **Indie (`€17/mo`)** for commercial `.PLY`/`.SPZ` + UE5/AE plugins, or **Studio (`€39/mo`)** for 16/32-bit HDR EXR, RAW/DNG, AprilTags, and `postshot-cli`. **BLOCK Postshot Free** on paid client work (non-commercial, watermarked, locks `.PSHT` files).
- **STRICT NON-COMMERCIAL BLOCK:** **Apple `ml-sharp` (`apple/ml-sharp`)** carries the *Apple Machine Learning Research Model License* (Research Purposes ONLY — never deploy in paid deliverables or commercial SaaS).
- **SUNSET MIGRATION ALERT:** **World Labs Marble** halts credits Dec 8, 2026, shuts down API/generation Jan 8, 2027, and deletes hosted download links Feb 28, 2027. Always archive `.PLY`/`.SPZ` locally and normalize OpenCV axes immediately.

## 2. Extract Sharp Training Frames From Walkthrough Video ($0 FFmpeg)
Verify capture used locked manual ISO, fixed Kelvin WB, and shutter >= 1/120s. Sample ~150–300 sharp frames:
```bash
mkdir -p ./capture_frames
ffmpeg -v warning -y -i walkthrough.mov \
  -vf "fps=2,scale=1920:-2:flags=lanczos" -q:v 2 ./capture_frames/frame_%04d.jpg
```

## 3. Normalize Axes, Prune Floaters & Compress 10x–20x via @playcanvas/splat-transform (MIT)
Install once: `npm install -g @playcanvas/splat-transform` (flags execute **sequentially left-to-right**).
- Include `-r 180,0,0` whenever fixing OpenCV/COLMAP/Marble `+Y` down exports for OpenGL/WebGL/Three.js (`+Y` up).
- Relax `-V opacity,gt,0.2` down to `0.08` on scenes containing sheer fabric or frosted glass.
```bash
# 1. Mobile-ready PlayCanvas .SOG (~15x-20x smaller; target <30 MB for mobile Safari 60fps)
splat-transform raw_scene.ply -r 180,0,0 \
  --filter-nan -V opacity,gt,0.2 --filter-harmonics 2 -d 25% \
  scene_web.sog

# 2. Un-decimated Niantic .SPZ master archive (~10x smaller; UE5 / Blender / Three.js Spark)
splat-transform raw_scene.ply -r 180,0,0 \
  --filter-nan -V opacity,gt,0.2 --filter-harmonics 2 \
  scene_master.spz
```

## 4. Conform 3DGS Virtual Camera Plates for AI Video (24fps CFR 5s + Frame 0 PNG)
```bash
ffmpeg -v warning -y -i raw_virtual_cam.mov -t 5 \
  -vf "fps=24,scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,format=yuv420p" \
  -c:v libx264 -crf 15 -pix_fmt yuv420p -movflags +faststart -an plate_24fps_5s.mp4
ffmpeg -v warning -y -i plate_24fps_5s.mp4 -frames:v 1 -update 1 plate_frame0.png
```
