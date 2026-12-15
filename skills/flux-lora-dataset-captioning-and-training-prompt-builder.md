# FLUX LoRA Difference Captioning & Calibration Prompt Framework

Use this framework in ChatGPT or Claude before zipping 12-25 stills for fal-ai/flux-lora-fast-training ($2.00).

## Golden Difference-Caption Rule
- OMIT permanent traits of your subject or house aesthetic so gradient descent packs them tightly into your rare synthetic trigger token (e.g., ff_serum_v1 or ff_riso_v1).
- EXPLICITLY NAME every temporary background, studio sweep, outfit, prop, camera distance, and light direction so FLUX never welds your studio wall into the trigger word.

## Prompt Template
Act as a senior FLUX LoRA dataset architect.
- Training Mode: [Subject/SKU (is_style: false) OR House Art Style (is_style: true)]
- Synthetic Trigger Token: [ff_concept_v1]
- Permanent Core Traits to OMIT from captions: [Core subject or brushwork traits]
- Temporary Context to EXPLICITLY NAME in captions: [Backdrops, walls, lighting, framing]

Deliver:
1. A concise per-image .txt captioning rubric + 5 single-line example .txt files.
2. Three clean single-paragraph inference test prompts for new scenes at guidance_scale 3.5 and scale 0.78-0.88.
