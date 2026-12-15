---
name: local-audio-spot-master
description: Automate $0/spot offline commercial audio production with MIT ACE-Step 1.5, Apache-2.0 Alibaba Qwen3-TTS (1.7B VoiceDesign / Base), and locally verified FFmpeg mastering: clean 24 kHz dry clone references, guard talent consent and 1.7B VoiceDesign requirements, pad shorter voiceovers via apad=whole_dur to protect music end-cards, apply 6:1 sidechain ducking, and export -14 LUFS / -24 LKFS 48 kHz 24-bit WAVs.
---

# Local ACE-Step, Qwen3-TTS & Sidechain Master Skill

## 1. Local Model & Legal Consent Guardrails
- **ACE-Step 1.5 (`MIT License`, `<4GB` VRAM CUDA / Apple MLX / AMD / Intel):** Always prompt video-locked BPM (`120 BPM` = 12f@24fps / 15f@30fps), explicit key, `3–4` sparse dry instruments, and `[Intro]/[Verse]/[Outro]` cues. Patch single bad bars via **Repainting**—never train brand LoRAs on copyrighted third-party songs.
- **Alibaba Qwen3-TTS (`Apache 2.0`, 10 languages: EN/ZH/JA/KO/DE/FR/RU/PT/ES/IT):**
  - Use **`Qwen3-TTS-1.7B-VoiceDesign`** (`~3.9 GB` BF16; `8GB` VRAM + FlashAttention-2) for zero-risk synthetic voices (`0.6B` omits VoiceDesign!).
  - **Consent Red Line:** NEVER clone a real human voice on `Base` without written commercial consent. When consented, clean a dry 5–8s reference WAV AND supply its **100% verbatim transcript**.
  - Low-VRAM / CPU fallbacks: `Qwen3-TTS` GGUF (`qwentts.cpp`) or Apache-2.0 **Kokoro-82M**.

## 2. Qwen3-TTS Dry 24 kHz Mono Voice-Clone Reference Prep (Verified FFmpeg 7–9, 0 Warnings)
Run BS-Roformer `deverb_bs_roformer_8_384dim_10depth.ckpt` first if the raw recording has room echo!
```bash
ffmpeg -v warning -y -ss 0 -t 7 -i consented_speaker_dry.wav \
  -af "highpass=f=80,lowpass=f=11500,loudnorm=I=-16:TP=-1.5:LRA=7" \
  -ar 24000 -ac 1 -c:a pcm_s16le qwen3_ref_24k.wav
```

## 3. Standalone ACE-Step 1.5 Sub-30 Hz Cleanup & Broadcast Master (-14 LUFS / -24 LKFS)
```bash
# Web / Social (-14 LUFS / -1.0 dBTP) — change to I=-24:TP=-2.0:LRA=7 for US TV broadcast
ffmpeg -v warning -y -i raw_acestep.wav \
  -af "highpass=f=30,aresample=48000,loudnorm=I=-14:TP=-1.0:LRA=9" \
  -ar 48000 -ac 2 -c:a pcm_s24le acestep_master_48k_14lufs.wav
```

## 4. Automated Commercial Spot Mix: apad Tail Guard + 6:1 Sidechain Duck + -14 LUFS (Verified)
- **CRITICAL:** Pad shorter voiceovers via `apad=whole_dur=${SPOT_SEC}` BEFORE `asplit` + `sidechaincompress` so music end-card stingers never truncate early!
- **CRITICAL:** Set `amix=normalize=0` to prevent FFmpeg’s `-6 dB` loudness drop!
```bash
SPOT_SEC=30
ffmpeg -v warning -y -i acestep_inst_48k.wav -i qwen3_vo_24k.wav \
  -filter_complex "[1:a]aresample=48000,aformat=channel_layouts=stereo,highpass=f=80,apad=whole_dur=${SPOT_SEC},asplit=2[vo_sc][vo_mix];[0:a]aresample=48000,aformat=channel_layouts=stereo,highpass=f=30,volume=-4dB[bed];[bed][vo_sc]sidechaincompress=threshold=0.02:ratio=6:attack=15:release=250:makeup=1[ducked];[ducked][vo_mix]amix=inputs=2:duration=first:normalize=0,loudnorm=I=-14:TP=-1.0:LRA=9[out]" \
  -map "[out]" -t "${SPOT_SEC}" -ar 48000 -c:a pcm_s24le spot_master_30s_14lufs.wav
```
Verify output via `ffprobe`: exact `duration=30.000000`, `sample_rate=48000`, `channels=2`, `codec_name=pcm_s24le`.
