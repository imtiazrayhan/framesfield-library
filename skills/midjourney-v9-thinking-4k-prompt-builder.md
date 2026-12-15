# Midjourney V9 Thinking Mode, Directional Tile & 4K Prompt Framework

Midjourney V9 (default Dec 9, 2026) supports 4x longer natural-language prompts (~1,024 tokens),
real-time web prompt-bar previews, `--thinking` spatial reasoning, directional `--tile x` / `--tile y`
seamless tiling, and a native 2x 4K (4096px) upscaler.

## 5-Block Natural-Language Architecture
1. **Core Scene & Action:** Establish the medium, setting, and human/object action in plain English.
2. **Foreground -> Midground -> Background Blocking:** Anchor exact left/center/right relationships.
3. **Optics & Motivated Light:** Specify lens focal length, perspective control (e.g., tilt-shift), and light temperature (2900K vs 6500K).
4. **Tactile Materials & Color Restraint:** Name real physical surfaces and explicitly reject plastic HDR gloss.
5. **Typography / Negative Space + V9 Flags:** Put exact sign text in double quotes or declare clean negative space, then append `--v 9` parameters.

## V9 Flag Cheat Sheet
- `--thinking`: Enables reasoning mode for complex multi-character blocking, reflections, and spatial logic.
- `--tile`: Full 2D seamless repeating pattern (wallpaper, fabrics, PBR textures).
- `--tile x`: Horizontal-only seamless panoramic strip (side-scroller backdrops, wrap banners, frieze strips).
- `--tile y`: Vertical-only seamless scroll texture (columns, tower facades, vertical fabric runs).
- `--relax`: Zero Fast-GPU burn drafting on Standard ($30), Pro ($60), and Mega ($120) plans—essential because V9 uses ~50% more GPU time per job than V8.
- `--stealth`: Keeps renders off the public Midjourney gallery (Pro $60/mo and Mega $120/mo only).

## Production GPU & Licensing Discipline
- Draft 8–12 grids in `--relax` on midjourney.com while watching live previews react as you edit each block.
- Trigger V9's native 2x 4K (4096px) upscaler strictly on client-approved hero stills.
- Companies exceeding $1M annual gross revenue MUST subscribe to Pro ($60/mo) or Mega ($120/mo).
- Need programmatic batch API calls or editable Figma SVG layers? Route those steps to Gemini Nano Banana 3 or Ideogram 4.6—Midjourney has no official public REST API.
