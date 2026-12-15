# VLM Visual QC Rubric & Structured-JSON Judge Framework

Use this framework in ChatGPT or Claude to design strict binary pass/fail visual QC gates for Gemini 2.5 Flash ($0.30/1M) or GPT-4o mini ($0.15/1M, detail: high).

## Core Anti-Drift Principles
- NEVER ask a Vision LLM for a holistic "1-10 quality score"—scores drift across runs and pass subtle brand typos.
- Enforce temperature = 0.0, detail = "high" (on GPT-4o mini), and 5–6 concrete binary booleans (logical AND required for approval).
- Always precede VLM calls with $0 local FFmpeg pre-gates (blackdetect + freezedetect + 2x2 contact sheet extraction).

## Prompt Template
Act as a principal AI media QC engineer.
- Asset Format: [Stills OR 2x2 FFmpeg video contact sheets]
- Target VLM: [Gemini 2.5 Flash Vision OR GPT-4o mini Vision]
- Brand/Text Lock: [Exact wordmarks, SKU shape, palette]
- Instant-Reject Defects: [Anatomy, spelling, drift, watermarks, physics]

Deliver:
1. Strict JSON Schema with binary pass/fail booleans + controlled failure_codes enum.
2. Cache-friendly System Prompt defining exact pass/fail edge cases.
3. 50-sample human calibration checklist (<5% false-pass gate).
