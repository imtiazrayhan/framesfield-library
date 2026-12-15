---
name: wan-ltx-video-lora
description: Prepare clean 4n+1 (Wan 16fps) and 8n+1 (LTX-2 24fps divisible-by-32) video LoRA datasets with FFmpeg, run asynchronous cloud training on queue.fal.run/fal-ai/wan-trainer ($0.005/step = $5/1k) or LTX-2.3 trainers ($2.20-$4.80/1k), and configure local 24GB VRAM Wan 2.2 High-Noise vs Low-Noise training in kohya-ss/musubi-tuner with T5/VAE pre-caching, --fp8_base, and --blocks_to_swap.
---

# Wan & LTX Video LoRA Training + musubi-tuner Skill

## 1. Mandatory Pre-Flight Cost, License & Async Guardrails
- **Verified Rates (2026-12-05):**
  - `fal-ai/wan-trainer`: **`$0.005` / step** (`$5.00` per 1,000 steps; `$10.00` per 2,000 steps) — **Apache-2.0 commercial unrestricted**.
  - `LTX-2 / LTX-2.3 Trainers`: **`$0.0022` / step** T2V (`$2.20/1k`), **`$0.0048` / step** 22B (`$4.80/1k`), **`$0.0059–$0.0068` / step** AV/V2V IC-LoRA (verify Lightricks commercial revenue thresholds for self-hosting).
  - Local `kohya-ss/musubi-tuner` (Wan 2.2 14B): **`$0.00` API** on 24GB RTX 3090/4090 + **64GB+ System RAM** (Apache-2.0).
- **NEVER call `fal.run` synchronously for video LoRA training** (15–45 min runtime). Always queue via `https://queue.fal.run/<endpoint>`, log `request_id`, poll `status_url` every 20s, and immediately download the `.safetensors` file locally.

## 2. Exact Tensor Slicing Rules (Locally Verified FFmpeg 7–9)
- Reject clips containing mid-clip jump cuts before slicing.
- **Wan 2.1 / 2.2 (`4n+1` frames at 16fps CFR, e.g., 49 or 81 frames):**
```bash
ffmpeg -v warning -y -i raw.mp4 -r 16 -fps_mode cfr -frames:v 81 \
  -vf "scale=832:480:force_original_aspect_ratio=increase,crop=832:480" \
  -pix_fmt yuv420p -c:v libx264 -crf 16 -an clip_wan_81f.mp4
```
- **LTX-2 / 2.3 (`8n+1` frames at 24fps CFR, e.g., 49/73/97/121 frames, W & H divisible by 32):**
```bash
ffmpeg -v warning -y -i raw.mp4 -r 24 -fps_mode cfr -frames:v 97 \
  -vf "scale=768:512:force_original_aspect_ratio=increase,crop=768:512" \
  -pix_fmt yuv420p -c:v libx264 -crf 16 -an clip_ltx_97f.mp4
```

## 3. Wan 2.2 High-Noise vs. Low-Noise & 24GB musubi-tuner Survival Rules
- **Expert Matching:** Train **High-Noise** for motion/camera choreography (`_high.safetensors`) and **Low-Noise** for sharp character/product detail (`_low.safetensors`). Never load a Low-Noise LoRA onto the High-Noise ComfyUI pass.
- **24GB VRAM Mandatory Order:**
  1. Run `wan_cache_latents.py` and `wan_cache_text_encoder_outputs.py` FIRST so UMT5-XXL (~10GB) never resides in VRAM during training.
  2. Launch `wan_train_network.py` with `--fp8_base --optimizer_type adamw8bit --blocks_to_swap 32 --network_dim 32 --network_alpha 16 --learning_rate 2e-4`.
  3. If host System RAM is only 32GB, cap `resolution = [480, 832]` and `target_frames = [49]`—or dispatch to `$5.00` cloud `fal-ai/wan-trainer`.
