# Video LoRA Motion & Character Difference-Caption Framework

Use this framework in ChatGPT or Claude before slicing clips for fal-ai/wan-trainer ($5.00/1k steps), LTX-2.3 ($2.20-$4.80/1k), or local 24GB musubi-tuner.

## Inverted Caption Rule for Video LoRAs
- For MOTION / CAMERA LoRAs (Wan 2.2 High-Noise): EXPLICITLY NAME every person, product, room, and light source while OMITTING the camera movement words so your trigger absorbs pure camera choreography.
- For CHARACTER / PRODUCT LoRAs (Wan 2.2 Low-Noise): OMIT permanent character/SKU features while naming temporary backgrounds, poses, and camera actions.

## Prompt Template
Act as a senior Wan 2.2 / LTX-2 video LoRA architect.
- Goal & Expert: [Motion High-Noise OR Character/Product Low-Noise OR Temporal Style]
- Rare Trigger Word: [ff_concept_v1]
- Concept to OMIT from captions: [Target camera move OR core character traits]
- Temporary Context to EXPLICITLY NAME: [Subjects, rooms, backdrops, lighting]

Deliver:
1. Per-clip .txt difference caption rubric + 5 single-line example .txt captions.
2. Three unseen inference test prompts for calibration across strengths 0.65 / 0.78 / 0.90.
