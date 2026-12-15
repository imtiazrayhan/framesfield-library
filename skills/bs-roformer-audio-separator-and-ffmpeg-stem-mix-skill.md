---
name: bs-roformer-stem-mix
description: Run studio-grade local audio separation and dialogue rescue via MIT python-audio-separator (BS-Roformer ep_317 SDR 12.9755 & deverb_8_384dim in --use_native_fp16 WAV mode), FFmpeg 60s lossless chunking, 85/15 wet/dry de-reverb blending (amix=normalize=0), and Meta SAM Audio span-prompted noise removal with SAM License compliance checks.
---

# BS-Roformer audio-separator & FFmpeg Stem Mix Skill

## 1. Signal Routing & Compliance Gate
- **Vocal/Instrumental music stems:** BS-Roformer `model_bs_roformer_ep_317_sdr_12.9755.ckpt` (fallback `ep_368_sdr_12.9628.ckpt`) via MIT `python-audio-separator` CLI (credit UVR model authors on distribution).
- **Room echo removal:** BS-Roformer `deverb_bs_roformer_8_384dim_10depth.ckpt`.
- **Arbitrary non-musical sound surgery ("siren", "dog barking", video speaker `-tv`):** **Meta SAM Audio** (`4–8GB` Small/Base; `16–24GB` `sam-audio-large`). ALWAYS supply exact timeline span bounds so clean speech stays untouched. Governed by **Meta SAM License** (commercial film/post/SaaS OK; prohibits military/warfare/espionage/surveillance & reverse-engineering).
- **Codec Hygiene:** NEVER pass MP3s into phase-inversion subtraction—stay uncompressed `48 kHz 24-bit WAV` end-to-end.

## 2. OOM-Safe 60s Lossless Chunking (Mandatory on 6–8GB GPUs for Files >5 min)
```bash
mkdir -p ./chunks
ffmpeg -v warning -y -i long_input.wav -ar 48000 -f segment -segment_time 60 -c:a pcm_s24le ./chunks/part_%03d.wav
```

## 3. Verified MIT BS-Roformer FP16 CLI Commands
Install once: `pip install "audio-separator[gpu]"`
```bash
# Flagship Vocal / Instrumental split (native FP16 cuts VRAM ~50%)
audio-separator input_song.wav \
  -m model_bs_roformer_ep_317_sdr_12.9755.ckpt \
  --output_dir ./stems --output_format WAV \
  --use_native_fp16 --use_torch_compile

# Room De-Reverb (always follow with 85/15 wet/dry blend!)
audio-separator interview_48k.wav \
  -m deverb_bs_roformer_8_384dim_10depth.ckpt \
  --output_dir ./deverb --output_format WAV --use_native_fp16
```

## 4. Anti-Robot 85/15 Wet/Dry De-Reverb Blend (Locally Verified FFmpeg 7–9, 0 Warnings)
CRITICAL: Pass `normalize=0` inside `amix` so FFmpeg does NOT silently slash gain by `-6 dB`!
```bash
ffmpeg -v warning -y -i dry_dereverbed.wav -i original_48k.wav \
  -filter_complex "[0:a]aresample=48000,highpass=f=75,volume=0.85[wet];[1:a]aresample=48000,highpass=f=75,volume=0.15[dry];[wet][dry]amix=inputs=2:duration=first:normalize=0,loudnorm=I=-16:TP=-1.5:LRA=7,alimiter=limit=0.95[out]" \
  -map "[out]" -ar 48000 -c:a pcm_s24le natural_dialogue_16lufs.wav
```

## 5. Clean Instrumental Bed Prep for Voiceover Ducking (-14 LUFS)
```bash
ffmpeg -v warning -y -i song_Instrumental.wav \
  -af "highpass=f=30,aresample=48000,loudnorm=I=-14:TP=-1.0:LRA=9" \
  -ar 48000 -ac 2 -c:a pcm_s24le ad_bed_48k_14lufs.wav
```
