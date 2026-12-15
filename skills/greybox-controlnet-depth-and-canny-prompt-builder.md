# Greybox-to-Final ControlNet Depth & Canny Prompt Framework

Use this framework in ChatGPT or Claude before sending Blender Mist Depth or Canny passes to fal-ai/flux-control-lora-depth ($0.04/MP) or fal-ai/flux-pro/v1/depth ($0.05/MP).

## Non-Negotiable Material-Only Rule
- Your 3D depth or Canny map owns 100% of perspective, wall layout, and camera framing.
- NEVER write "wide-angle shot", "top-down view", "sofa on the left", or "dramatic low angle"—conflicting spatial adjectives create double edges and melted furniture.
- Spend 100% of prompt words on materials, surface patina, reflectance, color temperature, and natural bounce light so ONE prompt renders identically across 6 locked camera angles.

## Prompt Template
Act as a senior arch-viz and FLUX ControlNet specialist.
- Control Mode: [FLUX Control-LoRA Depth/Canny ($0.04/MP) OR FLUX.1 Pro Depth/Canny ($0.05/MP)]
- Project Scope: [Interior room, retail store, tabletop product, or video frame-0 keyframe]
- Primary Materials: [Floor, walls, millwork, metal hardware finishes]
- Soft Finishes & Accents: [Textiles, ceramics, natural grain]
- Lighting & Color Temp: [Daylight mood, Kelvin warmth, soft contact shadows]

Output:
1. Single-paragraph reusable Master Multi-Angle Prompt (zero spatial/camera words).
2. Matching Dusk/Evening Lighting Alternate Prompt.
3. Recommended guidance_scale, Mist polarity check (White=Near), and upscale routing.
