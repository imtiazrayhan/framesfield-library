# ACE-Step 1.5 Song Structure & Qwen3-TTS VoiceDesign Framework

Use this framework in ChatGPT or Claude to design cohesive $0/spot local commercial soundtracks (MIT ACE-Step 1.5) and copyright-free synthetic narration (Apache-2.0 Qwen3-TTS-1.7B VoiceDesign).

## Non-Negotiable Local Studio Rules
- ACE-Step 1.5: Lock 120 BPM (or 90 BPM), explicit key, 3–4 sparse dry instruments, and [Intro]/[Verse]/[Outro] structure; repair bad bars via Repainting.
- Qwen3-TTS: Use 1.7B-VoiceDesign for original text-described voices (0.6B lacks VoiceDesign); only clone real humans with signed consent + dry 24 kHz WAV + exact transcript.
- Final Spot Mix: Resample VO 24k -> 48k stereo, pad via apad=whole_dur, duck music 6:1 via sidechaincompress, sum with normalize=0, and master to -14 LUFS.
