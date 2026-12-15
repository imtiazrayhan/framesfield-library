---
name: v2a-foley-4bus-mix
description: Replace muddy baked-in AI video audio with synced video-to-audio foley and broadcast-clean 4-bus FFmpeg mixing: enforce Mirelo SFX 2.0 (~$0.0215/s) + ElevenLabs SFX v2 commercial routing over CC-BY-NC-4.0 MMAudio V2 weights, add phantom-speech negative prompts, micro-sync transients via FFmpeg adelay, glue hard cuts with continuous Room Tone, and export -14 LUFS / -24 LKFS masters plus speech-free M&E stems.
---

# V2A Synced Foley & 4-Bus FFmpeg Post-Mix Skill

## 1. Mandatory Commercial License & Cost Guardrails
- **Commercial License Split (2026-12-05):**
  - **Paid Commercial Deliverables:** Use **Mirelo SFX 2.0** (`~$0.0215/s`, `10 cr/s`; `+8 cr/s` Preserve Speech; paid Creator `$17–$20/mo` or API) + **ElevenLabs SFX v2** (`~$0.02–$0.08/clip` for continuous Room Tone & hero hits).
  - **Temp Tracks / R&D ONLY:** **MMAudio V2** (`fal-ai/mmaudio-v2`, `~$0.001–$0.002/s`). Upstream Hugging Face checkpoints carry **CC-BY-NC-4.0 (Non-Commercial Only)**—NEVER deliver MMAudio stems on paid client commercials.
- **Phantom-Speech Guard:** Always include `negative_prompt: "speech, dialogue, talking, human voice, whispering, singing, music"` whenever faces appear on screen (MMAudio defaults: `cfg_strength: 4.5`, `num_steps: 25`).

## 2. Strip Baked Audio & Micro-Sync Foley Onsets (Verified FFmpeg 7–9)
- Strip muddy baked AI sound first and lock 24fps CFR:
  ```bash
  ffmpeg -v warning -y -i raw.mp4 -r 24 -fps_mode cfr -pix_fmt yuv420p -c:v libx264 -crf 16 -an silent_cfr24.mp4
  ```
- If foley lands early by `35ms`, delay both stereo channels: `-af "aresample=48000,adelay=35|35"`. If foley lands late by `35ms`, trim start with `-ss 0.035`.

## 3. Locally Verified 4-Bus FFmpeg Master & M&E Export
- **NEVER omit `apad` on Bus 1 (Dialogue) or `normalize=0` on `amix`:** shorter voiceovers will truncate visual end cards and `normalize=1` pumps bus gain unpredictably.
- **Web Master (`-14 LUFS`, `-1.5 TP`)** or **US Broadcast (`-24 LKFS`, `-2.0 TP`, `LRA=7`)**:
```bash
ffmpeg -v warning -y -i picture.mp4 -i dialogue.wav -i foley.wav -i roomtone.wav -i music.wav \
  -filter_complex "\
    [1:a]aresample=48000,highpass=f=80,acompressor=threshold=-18dB:ratio=3:attack=5:release=80,apad,asplit=2[dlg][dlg_sc]; \
    [2:a]aresample=48000,adelay=0|0,volume=-4dB[fol_raw]; \
    [fol_raw][dlg_sc]sidechaincompress=threshold=0.04:ratio=3:attack=15:release=220[fol_duck]; \
    [3:a]aresample=48000,volume=-26dB[rt]; \
    [4:a]aresample=48000,equalizer=f=2000:t=q:w=1.2:g=-3,volume=-19dB[mus]; \
    [dlg][fol_duck][rt][mus]amix=inputs=4:duration=longest:normalize=0,loudnorm=I=-14:TP=-1.5:LRA=11[aout]" \
  -map 0:v:0 -map "[aout]" -c:v copy -c:a aac -b:a 256k -ar 48000 -shortest master_web_14lufs.mp4
```
- Always also export a 3-bus speech-free **M&E (Music & Effects) 48 kHz PCM WAV** (`[fol][rt][mus]`) for instant international localization.
