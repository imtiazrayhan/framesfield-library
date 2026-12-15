# Video-to-Audio (V2A) Foley Cue Sheet & 4-Bus Sound Framework

Use this framework in ChatGPT or Claude before running Mirelo SFX 2.0 (~$0.0215/s commercial), ElevenLabs SFX v2, or MMAudio V2 (temp spotting only).

## Dry Acoustic Prompt Formula
[Contact Object A + Material] + [Physical Action Verb] + [Surface Object B] + [Secondary Micro-Texture] + [Mic Perspective & Room Acoustics] + "zero speech, zero music"

## Mandatory Phantom-Speech Negative Prompt
"speech, dialogue, talking, human voice, whispering, crowd chatter, singing, background music, synth pad, drums"

## Prompt Template
Act as a supervising foley sound designer.
- Commercial Engine: [Mirelo SFX 2.0 Commercial OR MMAudio V2 Temp Only]
- Visual Physical Actions & Materials: [Exact objects & surfaces colliding]
- Room Acoustics: [Dry close-mic studio / tiled bath / rain-soaked street]
- Dialogue Overlap: [Yes/No — strip baked audio (-an) vs. Preserve Speech]

Output:
1. Single-paragraph Bus 2 V2A Foley Prompt (dry physical transients only).
2. Negative prompt guard against phantom voices and music.
3. Single-paragraph Bus 3 Continuous Room Tone prompt (for ElevenLabs SFX v2).
4. 4-bus dB mix targets (-14 LUFS Web or -24 LKFS Broadcast).
