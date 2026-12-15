# Commercial Music Brief & Instrumental Stem Prompt Template

Paste directly into ElevenLabs Music API (set force_instrumental: true and
music_length_ms: 58000) or Suno v6 Pro (Instrumental toggle ON). Never prompt
copyrighted artist names or famous movie scores.

## Single-Line Prompt Template

[GENRE & MOOD], [EXACT BPM & KEY]. Instrumentation: [3 CONCRETE INSTRUMENTS].
Structure: [SPARSE INTRO -> STEADY GROOVE -> CLEAN CHORD RESOLVE AT 0:55].
Mix feel: [DRY STUDIO TEXTURE, UNCLUTTERED MIDRANGE FOR SPOKEN VOICEOVER].
Strictly instrumental, zero vocals, zero choir pads, zero humming.

## Recommended API Settings (ElevenLabs Music on fal.ai — $0.60/min)
- music_length_ms: 58000 (gets full value of the 1-minute billing increment)
- force_instrumental: true
- Post-export: resample 44.1 kHz MP3 -> 48 kHz WAV, dip -3 dB @ 2 kHz, mix at -24 LUFS under -14 LUFS voiceover.
