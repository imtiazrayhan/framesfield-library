---
name: pbr-orm-and-sprite-atlas
description: Generate commercially safe seamless 5-map PBR materials via fal-ai/patina/material ($0.08/set) and pixel-grid 2D game sprites via Retro Diffusion ($0.03-$0.10), audit 50% tiling seams, convert OpenGL (+Y) vs DirectX (-Y) normal green channels, pack linear ORM textures (R=AO, G=Roughness, B=Metallic), and compile binary-alpha nearest-neighbor PNG + JSON sprite atlases for Godot, Unity, Unreal, Blender, and Phaser.
---

# PATINA PBR ORM Packer & 2D Sprite Atlas Skill

## 1. Mandatory Commercial License & Cost Guardrails (Print Estimate First)
- **BLOCK Non-Commercial Ubisoft CHORD on Paid Projects:** Ubisoft La Forge CHORD (`ubisoft-laforge-chord` / `ComfyUI-Chord`) uses the Ubisoft Machine Learning License (Research-Only). Never wire CHORD outputs into a commercial game repo.
- **Verified Commercial Rates (2026-12-04):**
  - `fal-ai/patina/material`: **`$0.08` per seamless 5-map PBR pack** (Albedo, Normal, Roughness, Metalness, Height).
  - `fal-ai/patina/material/extract`: **`$0.17` per real-world surface photo extraction**.
  - `Retro Diffusion` (`api.retrodiffusion.ai` / MCP): **`$0.03–$0.05` RD Fast**, **`$0.06–$0.10` RD Plus / Animations** ($5 min non-expiring credits, commercial rights included).
- Always print total expected dollar cost before triggering batch loops over >5 assets.

## 2. 3D Seamless PBR Generation, Seam Audit & ORM Packing
1. Write **flat orthographic overcast prompts**—explicitly ban directional sunlight, cast shadows, perspective tilt, and lens vignette so Albedo stays delighted.
2. Submit to `https://fal.run/fal-ai/patina/material` (or `queue.fal.run` for high-res 4K/8K batches) and save maps locally.
3. Run a **50% diagonal offset seam verification** (`ImageChops.offset(albedo, w // 2, h // 2)`) and emit `QA_SeamAudit_50pctOffset.png`.
4. Match **Normal Map Y-Axis** to target engine:
   - **OpenGL (`+Y` up):** Blender, Godot 4, Unity, Three.js, glTF 2.0.
   - **DirectX (`-Y` down):** Unreal Engine 5, 3ds Max.
   - Convert cleanly by inverting ONLY the Green channel (`r, g, b = normal.split(); Image.merge("RGB", (r, ImageOps.invert(g), b))`).
5. Pack linear **ORM texture** (`R = AO [default 255 if absent]`, `G = Roughness`, `B = Metallic`) to cut GPU VRAM by 66%, and remind the developer: **Albedo = sRGB ON; Normal, Height, and ORM = Linear / Non-Color (sRGB OFF)**.

## 3. 2D Pixel-Perfect Sprite Sheet & JSON Atlas Compilation
1. Generate pixel art directly on target integer grids (`16x16`, `32x32`, `64x64`, `128x128`) via Retro Diffusion (`remove_bg: true`)—never downscale blurry `1024x1024` diffusion stills into pixel art.
2. Enforce **strict binary alpha** (`a.point(lambda v: 255 if v >= 128 else 0)`) to strip semi-transparent white outline halos.
3. Trim tight bounding box per frame, scale ONLY with **`Image.Resampling.NEAREST`** if oversized, and anchor the **bottom-most opaque pixel row** on an identical `y = cell_h - bottom_pad` foot baseline across every walk/idle frame (eliminates vertical bounce jitter).
4. Export `spritesheet.png` + TexturePacker/Phaser/Godot JSON Hash `spritesheet.json`, and log mandatory engine import settings: **Filter = Point / Nearest, Mipmaps = OFF, Compression = None / Lossless**.
