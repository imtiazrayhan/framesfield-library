---
name: flux-control-depth-fal
description: Run deterministic greybox-to-final rendering and camera-locked video pre-vis via fal.ai: verify and invert 16-bit Blender Mist depth maps (White=Near), call FLUX Control-LoRA Depth/Canny ($0.04/MP) or FLUX.1 Pro Depth/Canny ($0.05/MP) with material-only prompts, conform footage with FFmpeg -fps_mode cfr and -update 1, queue fal-ai/depth-anything-video ($0.04/s) asynchronously, and enforce the Depth Anything V2 Apache-2.0 (ViT-S) vs CC-BY-NC-4.0 (ViT-B/L) commercial license split.
---

# FLUX Control-LoRA & Depth Anything Video fal.ai Skill

## 1. Mandatory Pre-Flight Cost & License Guardrails
- **Verified Rates (2026-12-04):**
  - `fal-ai/flux-control-lora-depth` & `canny`: **`$0.04` / output megapixel** (T2I) · **`~$0.00125/compute sec`** (I2I).
  - `fal-ai/flux-pro/v1/depth` & `canny`: **`$0.05` / output megapixel** (`$0.06/MP` finetuned).
  - `fal-ai/depth-anything-video`: **`$0.04` / sec** of processed video (`$0.20` per 5s clip).
  - `fal-ai/wan-vace-14b`: **`$0.08` / sec** (`$0.40` per 5s conditioned video).
- **CRITICAL Commercial Licensing Split:**
  - `Depth Anything V2 Small (ViT-S)` is **Apache-2.0 (Commercial Safe)**.
  - `Depth Anything V2 Base (ViT-B)`, `Large (ViT-L)`, and `Giant (ViT-G)` are **CC-BY-NC-4.0 (NON-COMMERCIAL ONLY)**. On paid client projects, ALWAYS pin `model_size: "small"` or export native 3D Mist depth directly from Blender (`$0`, 100% owned geometry).
  - Local self-hosted BFL FLUX.1 `[dev]` Control-LoRA weights carry BFL's non-commercial dev license—route commercial jobs through hosted fal.ai commercial APIs unless the client holds a BFL self-hosting license.
- **Async Queue Rule:** Always submit `fal-ai/depth-anything-video` and `fal-ai/wan-vace-14b` via `https://queue.fal.run/<endpoint>` (never synchronous `fal.run`) and poll `status_url` every 6–10s.

## 2. Greybox-to-Final Still Control (`FLUX Depth` vs. `FLUX Canny`)
1. **Reject Raw Blender Z-Depth:** If a user passes a solid-white PNG, instruct them to switch to Blender's **Mist Pass** clamped tightly to room `Start`→`Depth` in **16-bit PNG**.
2. **Fix Polarity (`White = Near, Black = Far`):** Blender Mist defaults to `0 = Near`. Invert 16-bit PNGs cleanly via Pillow: `Image.eval(im, lambda v: 65535 - v)`.
3. **Routing Rule:** Use `Depth` for rough 5-minute clay boxes and natural light wrap; use `Canny` for exact window mullions, cabinet seams, CAD wireframes, or packaging die-lines.
4. **Prompt Hygiene:** Strip all camera-angle, focal-length, and left/right spatial words before calling `fal-ai/flux-control-lora-depth` or `fal-ai/flux-pro/v1/depth`. Describe strictly materials, finishes, color temperature, and light direction so one prompt works identically across all camera angles.

## 3. Camera-Locked Video Pre-Vis (`Depth Anything Video` + `Wan VACE 14B`)
1. Conform raw phone/playblast video to constant 24fps CFR and extract frame 0 cleanly (modern FFmpeg 7–9 flags—NEVER deprecated `-vsync`, ALWAYS pass `-update 1` for single-frame PNGs):
```bash
ffmpeg -v warning -y -i raw.mov -r 24 -fps_mode cfr -vf "scale=1280:-2" -pix_fmt yuv420p -c:v libx264 -crf 16 -an playblast_cfr24.mp4
ffmpeg -v warning -y -i playblast_cfr24.mp4 -frames:v 1 -update 1 frame_0000.png
```
2. Queue `queue.fal.run/fal-ai/depth-anything-video` with `{"video_url": "$URL", "model_size": "small", "colormap": "grayscale"}` (NEVER `inferno` or `viridis` for neural ControlNet inputs).
3. Style frame 0 depth via `fal-ai/flux-control-lora-depth` (`$0.04`) and pass the grayscale depth video + frame-0 reference into `queue.fal.run/fal-ai/wan-vace-14b` (`$0.40` / 5s).
