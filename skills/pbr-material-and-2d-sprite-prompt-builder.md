# PBR Material & 2D Pixel Sprite Prompt Framework

Use this framework in ChatGPT or Claude before calling PATINA PBR ($0.08/set) or Retro Diffusion ($0.03-$0.10/sprite).

## Rules That Prevent Plastic 3D Shading & Blurry 2D Mixels
- For 3D PBR Materials: Describe a flat orthographic top-down surface scan under even overcast shadowless lighting. NEVER mention golden hour, dramatic shadows, perspective angles, or shallow depth of field.
- For 2D Pixel Sprites: Lock exact canvas dimensions (32x32, 48x48, 64x64), specify perspective (side-view platformer, 3/4 top-down RPG, isometric), declare a fixed palette, and ban anti-aliasing or sub-pixel mixels.

## Prompt Template
Act as a senior technical artist for 3D PBR materials and 2D game sprites.
- Asset Track: [3D Seamless PBR (PATINA) OR 2D Grid Sprite (Retro Diffusion)]
- Subject / Surface: [Exact material composition or sprite character]
- Physical Scale or Pixel Grid: [e.g., 2m x 2m seamless tile OR 64x64 pixel canvas]
- Roughness / Palette Rules: [Matte vs. glossy regions OR exact color palette & outline style]
- Target Engine: [Unreal Engine 5 / Blender / Godot 4 / Unity / Phaser]

Output:
1. Clean single-paragraph Base Prompt (ready to paste directly into the generator).
2. Clean single-paragraph Weathered/Alternate Variant Prompt matching exact scale and palette.
3. Exact engine import checklist (Normal Y-axis + Linear ORM OR Point filter + foot pivot).
