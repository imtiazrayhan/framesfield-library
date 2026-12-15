# Faceless Explainer & Documentary Script-to-Shotlist Builder

Paste into ChatGPT, Claude, or Gemini after swapping the bracketed fields.
Produces a TTS-ready spoken script, timed 10-beat B-roll table, and locked
image/video prompts engineered for low-cost high-retention explainers.

## Prompt Template

Act as a documentary producer and visual director. Build a complete production
packet for a [LENGTH AND ASPECT RATIO] explainer on: "[TOPIC AND CORE THESIS]".

Output exactly three sections:
1. TIMED VOICEOVER SCRIPT: Strict spoken prose (~150 words per 60 seconds).
   Tone: [NARRATOR TONE]. Open with an immediate concrete fact—never "In today's
   video" or "Have you ever wondered". Spell numbers/acronyms cleanly for TTS.
2. 10-BEAT VISUAL SHOT SHEET TABLE: Beat, Timecode (6s each), Spoken Line,
   Render Type ([BUDGET SPLIT: e.g. 3 animated hero beats + 7 still plates]),
   and 3-Word Caption Anchor.
3. COPY-PASTE PROMPTS: For each beat, write one clean STILL prompt locked to
   "[VISUAL STYLE]" (no buzzwords). Add a single-move MOTION prompt for the
   animated hero beats only.
