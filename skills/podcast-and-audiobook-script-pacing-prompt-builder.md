# Podcast & Audiobook Ear-Ready Script Adaptation Prompt

Paste into Claude, ChatGPT, or Gemini before sending any written book chapter or blog essay
into Kokoro 82M, Chatterbox TTS, or ElevenLabs TTS.

## Core Transformation Rules
1. Write for the ear, not the eye: cap spoken sentences around 10-18 words; dissolve nested parentheticals.
2. Expand symbols & shorthand: "$0.10/min" -> "ten cents per minute"; ">80%" -> "over eighty percent"; "Fig. IV" -> "Figure four".
3. Strip visual-only artifacts: remove raw URLs, markdown brackets, footnote numbers, and table pipes.
4. Chunk strictly into numbered 250-450 character blocks ([P001], [P002]...) for surgical TTS retries.
5. Stitch resulting numbered WAVs with 1.0s head, 0.85s paragraph gaps, and 2.5s chapter tail before FFmpeg mastering.
