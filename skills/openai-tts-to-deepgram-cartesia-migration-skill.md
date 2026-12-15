---
name: openai-tts-2027-migration
description: Audit repositories for retiring OpenAI /v1/audio/speech TTS calls (gpt-4o-mini-tts, tts-1, tts-1-hd shutting down January 6, 2027) and migrate stateless batch voiceover scripts cleanly to Deepgram Aura-2 (48 kHz WAV), Cartesia Sonic-3.6, ElevenLabs, or local Apache-2.0 Qwen3-TTS / Kokoro-82M.
---

# OpenAI TTS January 6, 2027 Shutdown — Codebase Migration Protocol

OpenAI officially deprecated `gpt-4o-mini-tts`, `tts-1`, and `tts-1-hd` on `POST /v1/audio/speech` with permanent API shutdown set for **January 6, 2027** (pointing interactive conversational voice agents to WebSocket/WebRTC `gpt-realtime-2.1-mini`). Whenever auditing or refactoring a repository that uses OpenAI TTS for video narration, podcasts, Remotion renders, or CI batch voiceovers, follow these exact five steps:

## 1. Scan Every Code, Config & Workflow File First
Search the workspace (skipping `.git`, `node_modules`, `dist`, `.venv`) for all four retiring signatures:
- `/v1/audio/speech`
- `audio.speech.create`
- `gpt-4o-mini-tts`
- `tts-1` and `tts-1-hd`

Report every matching `file:line` plus monthly character volume estimate before modifying code.

## 2. Do NOT Force WebSockets (`gpt-realtime-2.1-mini`) Into Stateless Batch Scripts
Unless the user is building a bidirectional live phone/voice assistant, **never rewrite a stateless batch narration or CI script around WebSockets**. Route directly to a durable stateless HTTPS POST provider or local open-weight model:

| Use Case | Recommended Replacement | Verified Rate | Native Output |
| --- | --- | --- | --- |
| **Closest drop-in PAYG REST (English/explainers)** | **Deepgram Aura-2** (`POST /v1/speak`) | `$0.030/1K chars` (`~$0.024/min`, `$0` seat) | Native `48000 Hz` `linear16` WAV |
| **Multilingual ads & cloned brand voices (44 langs)** | **Cartesia Sonic-3.6** (`POST /tts/bytes`) | `$5/mo` Pro (`~$0.038/min`) | Native `48000 Hz` PCM WAV |
| **Expressive commercial acting & spot foley** | **ElevenLabs TTS** (`POST /v1/text-to-speech`) | `$0.04` Flash / `$0.08` Expr per 1K (`$6/mo` Starter+) | `pcm_44100` (resample to 48 kHz) |
| **Air-gapped NDA / high-volume audiobooks (`$0`)** | **Qwen3-TTS** or **Kokoro-82M** (Apache 2.0) | `$0.00` local GPU/CPU | Local WAV -> resample 48 kHz |

## 3. Refactor Behind One Thin Provider Adapter + Dry-Run Cost Gate
Replace scattered vendor HTTP calls with a single `synthesize_wav(text, voice, out_path, provider)` module:
- Print exact character count and estimated USD cost in `--dry-run` mode before making live paid calls.
- Read keys strictly from env vars (`DEEPGRAM_API_KEY`, `CARTESIA_API_KEY`, `ELEVENLABS_API_KEY`)—never hardcode secrets.
- Keep a deterministic SHA-256 cache on `(provider, voice, sample_rate, text)` so repeated video renders never double-bill unchanged lines.

## 4. Upgrade Output Hygiene From Legacy 24 kHz to Broadcast 48 kHz WAV
Legacy OpenAI `/v1/audio/speech` defaulted to `24 kHz` MP3/WAV, forcing NLE upsampling. During migration:
- Request `encoding=linear16&container=wav&sample_rate=48000` on Deepgram Aura-2 (or `48000` PCM WAV on Cartesia).
- If using ElevenLabs (`44.1 kHz`) or local weights, resample explicitly via FFmpeg (`-ar 48000 -ac 2 -c:a pcm_s16le`) and pad tails (`apad=pad_dur=0.25`).

## 5. Run Mandatory Verification Before Closing the PR
1. Re-run the repo grep to confirm **zero** remaining live `gpt-4o-mini-tts`, `tts-1`, or `/v1/audio/speech` calls.
2. Run `ffprobe -v error -show_entries stream=codec_name,sample_rate,channels,duration -of default=noprint_wrappers=1 <out.wav>` on one synthesized test beat to confirm `pcm_s16le` at `48000` Hz and non-zero duration.
