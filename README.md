# framesfield-library

> An open, copy-paste library of **AI creative `SKILL.md` playbooks, verified ComfyUI API JSON graphs, prompt frameworks, audited model specs, and workflows** — the git-native mirror of **[FramesField.com](https://framesfield.com)**.

Everything here is generated from [FramesField.com](https://framesfield.com) and kept in sync. Browse raw files directly in this repository, install them from the terminal with one command, or query live pricing and commercial license caps from your coding agent via **[framesfield-mcp](https://github.com/imtiazrayhan/framesfield-mcp)**.

## Quick Install (CLI & MCP)

```bash
# Add the live Specs, Pricing & License MCP server to Claude Code or Codex
claude mcp add framesfield -- npx -y framesfield-mcp
codex mcp add framesfield -- npx -y framesfield-mcp

# Install any raw SKILL.md or ComfyUI JSON directly via CLI
npx -y -p framesfield-mcp framesfield install ffmpeg-beat-sync-montage-and-concat-skill --dir .claude/skills

# Compare verified per-second API pricing in your terminal
npx -y -p framesfield-mcp framesfield compare kling-4 runway-gen-4-5
```

## What's Inside

| Catalog | Count | Description |
| --- | ---: | --- |
| [Skills, Prompts & MCP Configs](skills.md) | 110 | Raw `SKILL.md`, subagents, prompt frameworks & ComfyUI JSONs in [`skills/`](skills/) |
| [ComfyUI API Graphs](comfyui/README.md) | 8 | Verified local open-weight ComfyUI API JSON workflows in [`comfyui/`](comfyui/) |
| [Audited Model Specs](specs.md) | 107 | Verified API rate cards, resolution limits & commercial rights (85 active) |
| [Step-by-Step Workflows](workflows.md) | 88 | Reproducible studio pipelines with real dollar budgets |
| [Pillar Field Guides](guides.md) | 54 | Deep-dive cinematography, local GPU, pricing & licensing handbooks |
| [Browser-Local Studio Tools](tools.md) | 13 | Zero-upload calculators for video budgets, VRAM, 300 DPI, FFmpeg & licensing |

**372 items**, every entry linking back to its canonical reference on [FramesField.com](https://framesfield.com).

## Popular Starting Points on FramesField

- [AI Video Project Cost Calculator](https://framesfield.com/tools/video-cost-calculator)
- [GPU & VRAM Open-Weight Fit Checker](https://framesfield.com/tools/vram-calculator)
- [Commercial Rights, Watermark & Apache 2.0 Ledger](https://framesfield.com/licensing)
- [Historical AI Model Pricing & Deprecation Tracker](https://framesfield.com/benchmarks/history)
- [Free Zero-Auth JSON API & Embeddable Comparison Widget](https://framesfield.com/developers)
- [Start Here (Beginner Roadmap & Glossary)](https://framesfield.com/start) · [llms.txt](https://framesfield.com/llms.txt) · [RSS Feed](https://framesfield.com/rss.xml)

## About

[FramesField](https://framesfield.com) is an independent, zero-sponsorship reference library for AI video, image, audio, and 3D production — built around primary-source vendor API rate cards, commercial license audits, and executable creative tooling.

Part of a small network of independent maker tools:
- [framesfield-mcp](https://github.com/imtiazrayhan/framesfield-mcp) — Zero-dependency MCP server & CLI for FramesField
- [AgentsCamp](https://agentscamp.com) — Claude Code agents, skills & AI coding tool guides
- [SurePrompts](https://sureprompts.com) — Prompt engineering guides & benchmarks
- [TrimStats](https://trimstats.com) — Privacy-first web & AI crawler analytics under 2 KB
- [OptimizeCamp](https://optimizecamp.com) — Audit & optimize content for AI search
