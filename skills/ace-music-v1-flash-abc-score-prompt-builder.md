# ACE Music v1 Flash — Local 48 kHz Prompt & ABC Notation Framework

Use this structure inside the local ACE Music v1 Flash web UI (http://127.0.0.1:23765),
CLI, or ComfyUI INT8 workflow (Comfy-Org/ACE-Music-V1-Flash).

## Core Style Prompt Template

Style & Instruments: [GENRE, MOOD, 3-4 SPECIFIC INSTRUMENTS].
Tempo & Key: [EXACT BPM], [KEY SIGNATURE].
Mix Role: [STRICTLY INSTRUMENTAL / VOCAL LANGUAGE + VOICEOVER SPACE RULE].
Arrangement: [DURATION + INTRO / BODY / OUTRO ENERGY CURVE].
Production Constraint: clean dry studio mix, crisp stereo imaging, zero harsh cymbal smear, natural decay tail at the end.

## Editable ABC Notation Skeleton (4-Bar Commercial Loop)

X:1
T:Commercial Underscore Seed
M:4/4
L:1/4
Q:1/4=108
K:Dm
"Dm" D F A d | "Bb" B, D F B | "F" F A c f | "C" C E G c |

## Studio Compliance & Finishing Gate

1. License check: ACE Music v1 Flash weights are free commercially under $500,000 annual gross
   revenue (Section 4 exempts client revenue when delivering finished audio files). Agencies
   above $500K should run MIT-licensed ACE-Step 1.5 instead.
2. Stem cleanup: If any vocal bleed or heavy lead synth competes with dialogue, run BS-Roformer
   instrumental separation before sidechain ducking in FFmpeg (-14 LUFS / -1.0 dBTP @ 48 kHz).
