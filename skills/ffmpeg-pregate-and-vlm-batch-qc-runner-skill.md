---
name: visual-qc-vlm-batch
description: Build 3-tier automated visual QC pipelines for batch AI image and video generation: run $0 local FFmpeg blackdetect, freezedetect, and 2x2 contact sheet extraction (-update 1) first, score surviving takes using temperature-0.0 binary Structured-JSON rubrics on Gemini 2.5 Flash ($0.30/1M) or GPT-4o mini ($0.15/1M, detail: high), cap auto-retries strictly at 3 seeds -> dead_letter.jsonl, and enforce Apache-2.0 OpenCV YuNet+SFace instead of non-commercial InsightFace buffalo_l weights.
---

# FFmpeg Pre-Gate & VLM Structured-JSON Batch QC Skill

## 1. Mandatory 3-Tier Funnel Architecture (Never Upscale Unchecked Takes!)
- **Tier 1 (`$0.00` Local Deterministic FFmpeg Gate — ALWAYS Run First):**
  - Detect blank safety-filter outputs and frozen static AI video stalls:
    ```bash
    ffmpeg -i take.mp4 -vf "blackdetect=d=0.1:pix_th=0.10,freezedetect=n=0.003:d=0.8" -f null - 2>&1
    ```
  - Extract warning-free 4-panel `2×2` contact sheet (`-update 1` required on FFmpeg 7–9):
    ```bash
    ffmpeg -v warning -y -i take.mp4 -vf "fps=1,scale=512:-2,tile=2x2" -frames:v 1 -update 1 contact_2x2.jpg
    ```
- **Tier 2 (`~$0.15–$0.35 / 1,000` Assets — Vision-LLM Structured-JSON Judge):**
  - **Gemini 2.5 Flash Vision:** `$0.30/1M` input tokens (`~258` tokens/tile ≈ `$0.00008–$0.0003/asset`).
  - **GPT-4o mini Vision:** `$0.15/1M` input (`$0.075/1M` cached rubric; `detail: "high"` = `765` tokens/1024px ≈ `$0.000115`).
  - **STRICT RUBRIC RULES:**
    1. NEVER request `1–10` holistic scores. Enforce 5–6 factual binary booleans (`anatomy_and_physics_clean`, `brand_text_exact`, `subject_consistent_across_panels`, `watermark_and_artifacts_free`, `brief_requirements_met`) plus `failure_codes[]` with `strict: true` at `temperature: 0`.
    2. Always use `detail: "high"` on GPT-4o mini whenever auditing text labels, fingers, or 4-panel grids.
    3. Require logical AND across all booleans (`all(...)`) before routing to `approved.jsonl` and downstream Topaz 4K (`$0.08`/`$0.40`).
- **Tier 3 (Identity Cosine Similarity — Commercial License Red Line):**
  - **BLOCK InsightFace `buffalo_l` / `antelopev2` weights on commercial pipelines:** Python code is MIT, but pretrained weight packs are **NON-COMMERCIAL RESEARCH ONLY**.
  - Use **OpenCV `YuNet + SFace` (Apache-2.0)** for commercially cleared local face cosine matching.

## 2. Bounded Retry & Calibration Guardrails
- Cap seed auto-retries strictly at **`max_attempts = 3`** per asset ID + enforce a batch USD circuit-breaker. Route persistent fails to `dead_letter.jsonl` with exact VLM `failure_codes`.
- Always calibrate any new JSON rubric on **30–50 human-labeled samples** (`<5%` false-pass rate) before unattended 1,000-asset batch runs.
