---
name: nano-banana-3-svg-batch
description: Automate Google Gemini Nano Banana 3 (gemini-nano-banana-3) API calls for live-text layered SVGs (task svg_layering), 3-6 layer RGBA decomposition, binary mask editing, and 50%-off Batch 4K/8K upscaling with strict cost caps, Paid-tier privacy checks, and C2PA preservation.
---

# Google Nano Banana 3 — Layered SVG, RGBA & 8K Batch Agent Protocol

Whenever writing scripts, pipelines, or batch jobs calling `gemini-nano-banana-3` on the Gemini API, Interactions API, or Vertex AI, enforce these non-negotiable production rules:

## 1. Paid API Gate & Zero-Training Verification
- `gemini-nano-banana-3` has **NO free API tier**. Before running live requests, verify `GEMINI_API_KEY` (Paid billing enabled) or Vertex AI credentials exist; fail cleanly with an informative message if unset.
- Paid Gemini API and Google Cloud Vertex AI tiers exclude prompts and generated assets from Google model training—safe for client NDA campaigns.

## 2. Exact Verified Pricing & 1K/2K Draft-First Cost Caps
Image output bills at `$30.00 / 1M tokens` Standard (`$15.00 / 1M` asynchronous 24h Batch — 50% off). Inputs bill at `$1.50 / 1M` Std (`$0.75 / 1M` Batch); text/thinking tokens bill at `$7.50 / 1M` Std (`$3.75 / 1M` Batch).

| Resolution | Image Tokens | Standard Rate | Batch Rate (50% Off) | Rule |
| --- | --- | --- | --- | --- |
| `1K` (`1024x1024`) | `1,120` | `$0.0336` | `$0.0168` | Default for concept grids & layout drafts |
| `2K` (`2048x2048`) | `1,680` | `$0.0504` | `$0.0252` | Default for `svg_layering`, RGBA cutouts & mask edits |
| `4K` (`4096x4096`) | `3,780` | `$0.1130` | `$0.0567` | Approved hero banners & digital OOH only |
| `8K` (`8192x8192`) | `11,340` | `$0.3402` | `$0.1701` | Signed-off print/packaging masters only |

- **ALWAYS print a `--estimate-only` cost breakdown** (Standard vs. 50%-off Batch) before executing loops exceeding 5 images or any `4K`/`8K` run.
- **NEVER iterate rough layouts at `4K` or `8K`**, and keep thinking level at `minimal` on high-volume batch runs so `$7.50/1M` thinking tokens do not inflate spend.
- Route any campaign catalog of 10+ finalized `4K`/`8K` exports through the **Batch API** to cut unit cost by exactly 50%.

## 3. Exact Mode & `imageConfig` Routing Rules
Always set `generationConfig.responseModalities: ["TEXT", "IMAGE"]` and match `imageConfig` to the deliverable:

1. **Live-Text Layered SVG (`task: svg_layering`):**
   - Set `imageConfig.outputMimeType: "image/svg+xml"` alongside `imageSize` (`1K` or `2K`) and explicit `aspectRatio`.
   - Specify exact headline copy in quotes, semantic `<g>` groups (`background`, `subject`, `typography`), and exact `#HEX` brand swatches so exported `.svg` files open with selectable `<text>` nodes in Figma and Illustrator.
   - **Pure-Vector Guardrail:** If the user wants a flat geometric logo, monogram, or UI icon with zero embedded rasters, recommend **Recraft V4.1 Vector** (`$0.08/SVG`) instead of hybrid SVG layering.
2. **3–6 Layer RGBA Decomposition:**
   - Set `imageConfig.outputMimeType: "image/png"` and request `3–6` aligned layers (background with occluded fill-in, props, primary subject, foreground copy/graphics).
   - Decode EVERY inline `image/png` part returned in `candidates[].content.parts[]` cleanly to numbered files (`*_layer_01.png` ... `*_layer_06.png`)—never overwrite or drop parts after index `0`.
3. **Native Transparent RGBA Cutouts:**
   - Set `imageConfig.outputMimeType: "image/png"` and instruct `background: transparent` with clean anti-aliased alpha edges and zero background haloing.
4. **Hard Binary PNG Mask Edits (`reference_type: base_image + mask`):**
   - Validate that the mask PNG matches the exact pixel width and height of the base image (`#FFFFFF` = edit zone, `#000000` = strictly locked pixels) before sending the request.
5. **Direct 4K / 8K Upscaling (`task: upscale`):**
   - Pass the approved `1K`/`2K` master as `base_image`, set `imageSize: "4K"` or `"8K"`, and explicitly forbid inventing extra logos or altering locked typography.

## 4. Provenance Preservation (SynthID & C2PA)
- Nano Banana 3 embeds imperceptible **SynthID** watermarks and **C2PA Content Credentials** automatically.
- Archive raw API output bytes before running `sharp`, ImageMagick, or Figma re-exports (which strip C2PA JUMBF boxes), and verify manifests with `c2patool` before shipping to enterprise clients.
