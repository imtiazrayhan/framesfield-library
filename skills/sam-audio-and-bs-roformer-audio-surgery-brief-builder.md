# SAM Audio & BS-Roformer Audio Surgery Brief Framework

Use this framework in ChatGPT or Claude to plan surgical location dialogue rescue (Meta SAM Audio + BS-Roformer de-reverb) and SOTA vocal/instrumental stem extraction.

## Non-Negotiable Audio Hygiene Rules
- Stay 48 kHz 24-bit WAV end-to-end (zero MP3 phase inversion).
- Bound Meta SAM Audio prompts with exact timeline spans (4–8GB Small/Base · 16–24GB Large; SAM License).
- Run BS-Roformer via MIT python-audio-separator with --use_native_fp16 --output_format WAV + 60s chunking on 6–8GB GPUs.
- Blend BS-Roformer deverb 85% wet + 15% dry via FFmpeg amix=normalize=0 + steady -38 LUFS room tone.
