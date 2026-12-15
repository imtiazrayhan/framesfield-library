# Archival Restoration & DaVinci ACES Color Prep Framework

Use this framework in ChatGPT or Claude to generate verified finishing sheets for legacy VHS/photo restoration or 8-bit AI-to-ACEScct color round-tripping.

## Non-Negotiable Finishing Rules
- Archival VHS: ALWAYS probe with idet and run bwdif BEFORE Topaz/GFPGAN—never upscale interlaced comb teeth.
- Face Restoration: CodeFormer (NTU S-Lab 1.0) is NON-COMMERCIAL ONLY even via hosted APIs; use BSD-3 GFPGAN v1.4 commercially, blended 60–75% + subtle film grain.
- AI Mezzanine: Put format=yuv422p10le BEFORE deband, encode 10-bit ProRes 422 HQ, stamp setparams BT.709 + -movflags +write_colr (NCLC 1-1-1).
- Resolve CST: Input Rec.709 / Gamma 2.4 -> ACEScct/DWG with Tone Mapping = None; lift crushed AI blacks + add 35mm grain to match live A-roll.
