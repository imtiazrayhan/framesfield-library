# 3DGS Capture Plan & Virtual Camera Shot Framework

Use this framework in ChatGPT or Claude to generate commercial-safe 3D Gaussian Splatting capture sheets, local trainer configs, @playcanvas/splat-transform compression flags, and multi-angle virtual camera shot lists.

## Non-Negotiable 3DGS Rules
- Capture: Lock manual ISO, fixed Kelvin WB, and shutter >= 1/120s across 3 orbit heights (60–80% overlap).
- Trainers: GPLv3 LichtFeld Studio ($0 source, CUDA 7.5+ / Driver 570+) OR Jawset Postshot Indie (€17/mo) / Studio (€39/mo).
- License & Sunset Guardrails: BLOCK Apple ml-sharp (Research-Only), Postshot Free (watermarked & locked), and World Labs Marble (API shuts Jan 8, 2027) on paid client jobs.
- Web Compression: Shrink raw 400 MB .PLYs 10x–20x with MIT @playcanvas/splat-transform (-r 180,0,0 --filter-nan -V opacity,gt,0.2 --filter-harmonics 2 -d 25% -> .sog + archive .spz).
