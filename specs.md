# Audited AI Creative Model Specs & Pricing Ledger

109 audited AI video, image, audio, 3D, CAD & MCP models (87 current, 22 legacy/discontinued) mirrored from [FramesField Specs](https://framesfield.com/specs).

- Zero-auth JSON API: [https://framesfield.com/api/v1/specs.json](https://framesfield.com/api/v1/specs.json) · [https://framesfield.com/api/v1/pricing.json](https://framesfield.com/api/v1/pricing.json) · [https://framesfield.com/api/v1/licenses.json](https://framesfield.com/api/v1/licenses.json)
- Historical price tracking: [https://framesfield.com/benchmarks/history](https://framesfield.com/benchmarks/history)
- Commercial rights & watermark ledger: [https://framesfield.com/licensing](https://framesfield.com/licensing)

| Model | Category | Status | Deployment | Verified Rate | License | Spec Sheet |
| --- | --- | --- | --- | --- | --- | --- |
| ACE Music v1 Flash (Open Weights) | audio | current | open-weight | $0.00 Local (8GB · <$500K) | Apache 2.0 (Code) · ACE Music v1 Flash Community License (<$500K) | [Spec](https://framesfield.com/specs/ace-music-v1-flash) |
| ACE-Step 1.5 Open-Weight Music Foundation | audio | current | open-weight | $0.00 Local MIT (<4GB VRAM) | MIT License (Open Weights & Code) | [Spec](https://framesfield.com/specs/ace-step-1-5) |
| Alibaba Qwen3-TTS (Open-Weight Voice Clone & Design) | audio | current | hybrid | $0.00 Local Apache 2.0 | Apache 2.0 (Open Weights, Tokenizer & Code) | [Spec](https://framesfield.com/specs/qwen3-tts) |
| BS-Roformer Stem Separation (audio-separator) | audio | current | open-weight | $0.00 Local Open-Weight | MIT (audio-separator CLI) · Community UVR Open Model Weights (verify per-checkpoint attribution) | [Spec](https://framesfield.com/specs/bs-roformer) |
| Cartesia Sonic TTS API | audio | current | hosted | $0.04–$0.05 / 1k chars (~$0.04/min) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/cartesia-sonic) |
| Chatterbox TTS (MIT Open-Weight) | audio | current | hybrid | $0.00 Local (MIT) · $0.025 / 1k chars | MIT (Open-Weight) | [Spec](https://framesfield.com/specs/chatterbox-tts) |
| Deepgram Aura-2 TTS API | audio | current | hosted | $0.030 / 1k chars (~$0.024/min) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/deepgram-aura-2) |
| ElevenLabs Audio Isolation | audio | current | hosted | $0.12 / min direct · $0.10 / min fal.ai | Proprietary Commercial API | [Spec](https://framesfield.com/specs/elevenlabs-audio-isolation) |
| ElevenLabs Music API | audio | current | hosted | $0.15 / min direct · $0.60 / min fal.ai | Proprietary Commercial API | [Spec](https://framesfield.com/specs/elevenlabs-music) |
| ElevenLabs Scribe Speech-to-Text | audio | current | hosted | $0.20 / hr (~$0.0033/min) direct · $0.008/min fal.ai | Proprietary Commercial API | [Spec](https://framesfield.com/specs/elevenlabs-scribe-stt) |
| ElevenLabs Sound Effects v2 | audio | current | hosted | $0.12 / min API · 200 cr / clip | Proprietary Commercial API | [Spec](https://framesfield.com/specs/elevenlabs-sfx) |
| ElevenLabs TTS & SFX | audio | current | hosted | $0.08 / 1k chars (~1 min) | Proprietary API | [Spec](https://framesfield.com/specs/elevenlabs-tts) |
| Kokoro-82M (Open-Weight TTS) | audio | current | hybrid | $0.00 Local · $0.02 / 1k chars API | Apache 2.0 (Open-Weight) | [Spec](https://framesfield.com/specs/kokoro-82m) |
| Meta SAM Audio (Segment Anything for Audio) | audio | current | hybrid | $0 local · Serverless GPU | Meta Custom SAM License (NOT Apache 2.0 / MIT) | [Spec](https://framesfield.com/specs/meta-sam-audio) |
| MiniMax Music 2.0 | audio | current | hosted | $0.03 / song (33 per $1) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/minimax-music-2) |
| Mirelo SFX 2.0 Video-to-Audio Foley | audio | current | hosted | ~$0.0215 / sec (10 cr/s) | Commercial Hosted API & Subscription Tiers | [Spec](https://framesfield.com/specs/mirelo-sfx-2) |
| MMAudio V2 Video-to-Audio Foley | audio | current | hybrid | $0.001–$0.002 / sec | CC-BY-NC-4.0 (Upstream Model Weights) · Serverless API Wrapper | [Spec](https://framesfield.com/specs/mmaudio-v2) |
| OpenAI GPT-4o mini TTS | audio | legacy | hosted | ~$0.015 / min | Proprietary API | [Spec](https://framesfield.com/specs/openai-gpt-4o-mini-tts) |
| Stable Audio Open 1.0 | audio | current | open-weight | $0.00 (Community License) | Stability AI Community License (<$1M Rev) | [Spec](https://framesfield.com/specs/stable-audio-open) |
| Suno v5 | audio | legacy | hosted | $10/mo Pro (~$0.50 / master) | Proprietary Commercial Subscription (Paid Download Cleared) | [Spec](https://framesfield.com/specs/suno-v5) |
| Suno v6 | audio | current | hosted | $10/mo Pro (~$0.50 / master) | Proprietary Commercial Subscription (Paid Download Cleared) | [Spec](https://framesfield.com/specs/suno-v6) |
| Ableton Live MCP (Remote Script Bridge) | design | current | open-weight | $0 MIT Bridge (+ Live 12 $99–$749) | MIT (Bridge) + Ableton Live Perpetual | [Spec](https://framesfield.com/specs/ableton-live-mcp) |
| build123d & build123d-mcp (Open-Source Python CAD) | design | current | open-weight | $0.00 Local Apache 2.0 | Apache 2.0 (build123d Python Kernel) · Open-Source MCP Wrappers | [Spec](https://framesfield.com/specs/build123d-cad) |
| ComfyUI MCP (Local Port 8188 Server) | design | current | open-weight | $0 Local GPU (MIT vs AGPL-3.0) | MIT (Community) / AGPL-3.0 (Comfy-Org) | [Spec](https://framesfield.com/specs/comfyui-mcp) |
| DaVinci Resolve MCP (Studio Bridge) | design | current | open-weight | $0 MIT Bridge (+ $295 Resolve Studio) | MIT (Bridge) + Blackmagic Studio Perpetual | [Spec](https://framesfield.com/specs/davinci-resolve-mcp) |
| Hyper3D Rodin (Gen-2) | design | current | hosted | $0.40 / 3D model | Proprietary Commercial API | [Spec](https://framesfield.com/specs/hyper3d-rodin) |
| Jawset Postshot 3D Gaussian Splatting | design | current | hybrid | €17/mo Indie · €39/mo Studio | Proprietary Commercial Desktop EULA (Floating License on Indie/Studio) | [Spec](https://framesfield.com/specs/jawset-postshot) |
| LichtFeld Studio (Open-Source 3DGS) | design | current | open-weight | $0.00 Open Source (GPLv3) | GNU General Public License v3.0 (GPLv3) | [Spec](https://framesfield.com/specs/lichtfeld-studio) |
| Meshy 3D API | design | current | hosted | $0.60 / textured 3D model | Proprietary API | [Spec](https://framesfield.com/specs/meshy-3d) |
| Microsoft TRELLIS (MIT 3D) | design | current | open-weight | $0.00 (MIT Local · $0.02 API) | MIT License (Open Weights) | [Spec](https://framesfield.com/specs/trellis-3d) |
| PATINA PBR Material & Texture API | design | current | hosted | $0.08 / PBR set · $0.17 / extract | Hosted Commercial Serverless API | [Spec](https://framesfield.com/specs/patina-pbr) |
| Plask Motion AI Single-Camera MoCap | design | current | hosted | $18/mo Std · $50/mo Pro | Proprietary Commercial SaaS & Developer API | [Spec](https://framesfield.com/specs/plask-motion) |
| Tencent Hunyuan3D 2.0 | design | current | open-weight | $0.00 (Open-Weight · ~$0.48 API) | Tencent Hunyuan Community License (<1M MAU · Non-EU/UK/KR) | [Spec](https://framesfield.com/specs/hunyuan-3d-2) |
| Tripo 3D API | design | current | hosted | $0.30 / textured 3D model | Proprietary API | [Spec](https://framesfield.com/specs/tripo-3d) |
| Unreal Engine 5 MCP (C++ TCP Bridge) | design | current | open-weight | $0 Native / MIT ($0 Film Seats) | Epic Games UE 5.9 EULA (Built-In MCP) · MIT (chongdashu/unreal-mcp) | [Spec](https://framesfield.com/specs/unreal-engine-mcp) |
| VAST AI UniRig (Universal 3D Auto-Rigging) | design | current | open-weight | $0.00 Local Open-Weight (MIT) | MIT License (Open Source Code & Weights) | [Spec](https://framesfield.com/specs/unirig-3d) |
| Zoo.dev Design Studio & Zookeeper KCL | design | current | hybrid | $20/mo Plus · $99/mo Pro | Apache 2.0 (KCL language & open tooling) · Proprietary Commercial Cloud Geometry Kernel & Design Studio | [Spec](https://framesfield.com/specs/zoo-text-to-cad) |
| Adobe Firefly Image 4 | image | legacy | hosted | Enterprise API · Web from $9.99/mo | Proprietary Enterprise (IP Indemnified) | [Spec](https://framesfield.com/specs/adobe-firefly-4) |
| Alibaba Qwen-Image (20B) | image | current | open-weight | $0.00 (Apache 2.0 Local) | Apache 2.0 (20B Base & Edit) | [Spec](https://framesfield.com/specs/qwen-image) |
| BiRefNet v2 Matte & Cutout | image | current | hybrid | $0 local (MIT) · ~$0.002 fal.ai | MIT (Open Weights) · Hosted Serverless API | [Spec](https://framesfield.com/specs/birefnet-v2) |
| Black Forest Labs FLUX 3 Image | image | current | hybrid | $0.048 / 1K · $0.009 Klein | Proprietary API (FLUX 3 Image) · FLUX Kommunity License (FLUX 3 Image Klein 5.6B) | [Spec](https://framesfield.com/specs/flux-3) |
| Black Forest Labs FLUX.1 Kontext Pro | image | legacy | hybrid | $0.04 / image | Proprietary API ([pro]/[max]) · FLUX Non-Commercial License ([dev]) | [Spec](https://framesfield.com/specs/flux-1-kontext-pro) |
| Black Forest Labs FLUX.1 Schnell | image | current | open-weight | $0.00 (Apache 2.0 Local) | Apache 2.0 (Open Weights) | [Spec](https://framesfield.com/specs/flux-1-schnell) |
| Black Forest Labs FLUX.2 Pro | image | legacy | hosted | $0.03 / 1MP (+$0.015/MP) | Proprietary API | [Spec](https://framesfield.com/specs/flux-2-pro) |
| Bria FIBO & 3.2 API | image | current | hosted | $0.032 / image · $0.018 RMBG | Proprietary Enterprise (100% Licensed Data + IP Indemnified) | [Spec](https://framesfield.com/specs/bria-fibo) |
| Bria RMBG 2.0 Background Removal | image | current | hybrid | $0.018 / cutout ($0.03 w/ prompt) | Proprietary Commercial API · CC BY-NC-4.0 Open Weights | [Spec](https://framesfield.com/specs/bria-rmbg-2) |
| ByteDance Seedream 4.5 | image | legacy | hosted | $0.04 / image (1K–4K) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/seedream-4-5) |
| ByteDance Seedream 5.5 | image | current | hosted | $0.020 – $0.035 / img | Proprietary Commercial API | [Spec](https://framesfield.com/specs/seedream-5-5) |
| CodeFormer Face Restoration (Non-Commercial) | image | current | hybrid | ~$0.0021 / MP (Non-Comm.) | NTU S-Lab License 1.0 (Non-Commercial Only) | [Spec](https://framesfield.com/specs/codeformer-restore) |
| FASHN Virtual Try-On v1.6 | image | current | hosted | $0.075 / try-on image | Proprietary Commercial API | [Spec](https://framesfield.com/specs/fashn-tryon-1-6) |
| FLUX Control-LoRA Depth & Canny | image | current | hybrid | $0.04 / MP LoRA · $0.05 / MP Pro | Hosted Commercial API · BFL Dev Non-Commercial Local Weights | [Spec](https://framesfield.com/specs/flux-control-lora) |
| FLUX LoRA Fast Trainer & Inference | image | current | hybrid | $2.00 / train · $0.035 / MP | Hosted Commercial Inference · Portable .safetensors Adapter | [Spec](https://framesfield.com/specs/flux-lora-trainer) |
| Gemini 2.5 Flash Vision QC Judge | image | current | hosted | ~$0.0001–$0.0003 / QC | Commercial Cloud API (Paid Tier / Vertex AI) | [Spec](https://framesfield.com/specs/gemini-flash-vision-qc) |
| GFPGAN Face Restoration (Commercial BSD-3) | image | current | hybrid | $0 local · ~$0.0034 / run | BSD-3-Clause / Apache-2.0 (Commercial Safe) | [Spec](https://framesfield.com/specs/gfpgan-restore) |
| Google Gemini 2.5 Flash Image | image | legacy | hosted | $0.039 / image | Proprietary API | [Spec](https://framesfield.com/specs/gemini-2-5-flash-image) |
| Google Gemini 3.1 Flash Image | image | legacy | hosted | $0.067 / 1K · $0.151 / 4K | Proprietary Commercial API | [Spec](https://framesfield.com/specs/gemini-3-1-flash-image) |
| Google Gemini Nano Banana 3 | image | current | hosted | $0.0336 / 1K · $0.113 / 4K | Proprietary API (Paid Tier Only · Zero-Training Guarantee) | [Spec](https://framesfield.com/specs/gemini-nano-banana-3) |
| Google Nano Banana 2.1 | image | legacy | hosted | $0.034 / 1K · $0.113 / 4K | Proprietary API | [Spec](https://framesfield.com/specs/gemini-nano-banana-2-1) |
| GPT-4o mini Vision QC Judge | image | current | hosted | ~$0.00012 / 1024px QC | Commercial Cloud API | [Spec](https://framesfield.com/specs/gpt-4o-mini-vision-qc) |
| HiDream-I1 (17B MIT) | image | current | open-weight | $0.00 (MIT Local · $0.05/MP API) | MIT License (Open Weights) | [Spec](https://framesfield.com/specs/hidream-i1) |
| IC-Light V2 Product & Interior Relighting | image | current | hybrid | $0.10 / output megapixel | Hosted Commercial API · Apache-2.0 v1 Local Roots | [Spec](https://framesfield.com/specs/iclight-v2) |
| Ideogram 3.0 | image | legacy | hosted | $0.03 – $0.09 / img | Proprietary API | [Spec](https://framesfield.com/specs/ideogram-3) |
| Ideogram 4.6 | image | current | hosted | $0.008 – $0.20 / img | Proprietary API | [Spec](https://framesfield.com/specs/ideogram-4-6) |
| Ideogram 4.6 Dev (Open Weights) | image | current | open-weight | $0.00 Local (24GB FP8/NF4) | Apache 2.0 (Code) · Gated Ideogram 4.6 License (<$1M Commercial) | [Spec](https://framesfield.com/specs/ideogram-4-6-dev) |
| Midjourney v7 | image | legacy | hosted | $10–$60/mo (~$0.05/job) | Proprietary Subscription (>$1M Pro/Mega rule) | [Spec](https://framesfield.com/specs/midjourney-v7) |
| Midjourney V8 | image | legacy | hosted | $10–$60/mo (~$0.05/job) | Proprietary Subscription (>$1M Pro/Mega rule) | [Spec](https://framesfield.com/specs/midjourney-v8) |
| Midjourney V9 | image | current | hosted | $10–$120/mo (~$0.05/job) | Proprietary Subscription (>$1M Pro/Mega & Stealth Rule) | [Spec](https://framesfield.com/specs/midjourney-v9) |
| OpenAI GPT Image 1 | image | discontinued | hosted | $0.011 – $0.167 / img | Proprietary API | [Spec](https://framesfield.com/specs/gpt-image-1) |
| Recraft V3 | image | legacy | hosted | $0.04 raster · $0.08 SVG | Proprietary API | [Spec](https://framesfield.com/specs/recraft-v3) |
| Recraft V4.1 | image | current | hosted | $0.035 raster · $0.08 SVG | Proprietary API | [Spec](https://framesfield.com/specs/recraft-v4-1) |
| Retro Diffusion Pixel Art & Sprite API | image | current | hosted | $0.05 Lite · $0.10 Core · $0.18 Pro ($0.03–$0.06 API/MCP) | Proprietary Commercial API & Plans (No AI Training / No Thin Wrapper) | [Spec](https://framesfield.com/specs/retro-diffusion) |
| Topaz Image Upscale API | image | current | hosted | $0.08 (24MP) – $0.32 (96MP) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/topaz-image-upscale) |
| Alibaba Wan 2.2 (A14B MoE) | video | current | open-weight | $0.00 (Open-Weight) | Apache 2.0 | [Spec](https://framesfield.com/specs/wan-2-2) |
| Alibaba Wan VACE 14B Video Editor | video | current | hybrid | $0.08 / sec (720p) · $0 local | Apache-2.0 (Open Weights) · Hosted Serverless API | [Spec](https://framesfield.com/specs/wan-vace-14b) |
| Beeble SwitchLight 3.0 & SwitchX | video | current | hybrid | $0.10–$0.30 / 30 frames API | Proprietary Commercial Cloud / API / Local Desktop License | [Spec](https://framesfield.com/specs/beeble-switchlight-3) |
| Black Forest Labs FLUX 3.1 Video | video | current | hosted | $0.10–$0.44 / sec | Proprietary API (Enterprise Custom Weights Only) | [Spec](https://framesfield.com/specs/flux-3-1-video) |
| ByteDance Seedance 1.0 Pro | video | legacy | hosted | ~$0.124 / sec (1080p) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/seedance-1-pro) |
| ByteDance Seedance 2.5 | video | current | hosted | ~$0.22 – $1.84 / sec | Proprietary Commercial API | [Spec](https://framesfield.com/specs/seedance-2-5) |
| ByteDance SeedVR2 Video Upscaler | video | current | hybrid | $0.001 / output MP · $0 local | Apache-2.0 (Open Weights) · Hosted Serverless API | [Spec](https://framesfield.com/specs/seedvr2-video-upscale) |
| Depth Anything V2 & Video Depth API | video | current | hybrid | $0.04 / sec API · $0 local ViT-S | Apache-2.0 (Small ViT-S) · CC-BY-NC-4.0 (Base/Large/Giant) | [Spec](https://framesfield.com/specs/depth-anything-v2) |
| Google Gemini Omni 1.2 Flash | video | current | hosted | ~$0.07 / sec (720p) | Proprietary API | [Spec](https://framesfield.com/specs/gemini-omni-flash) |
| Google Veo 3.1 | video | legacy | hosted | $0.40 / sec | Proprietary API | [Spec](https://framesfield.com/specs/veo-3-1) |
| Kling 2.6 Pro | video | legacy | hosted | $0.14 / sec | Proprietary API | [Spec](https://framesfield.com/specs/kling-2-6) |
| Kling 4.0 | video | current | hosted | $0.157 – $0.549 / sec | Proprietary API | [Spec](https://framesfield.com/specs/kling-4) |
| Kling 4.5 Preview | video | current | hosted | $0.049 – $0.197 / sec | Proprietary Commercial API (Preview) | [Spec](https://framesfield.com/specs/kling-4-5-preview) |
| Kling O1 Video-to-Video Edit | video | current | hosted | $0.168 / sec ($0.84 / 5s) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/kling-o1-v2v-edit) |
| Lightricks LTX-2 (Open-Weight AV) | video | current | open-weight | $0.00 (Open-Weight AV) | LTX-2 Community License (<$10M Rev) | [Spec](https://framesfield.com/specs/ltx-2) |
| LTX-2 / LTX-2.3 Video LoRA Trainer | video | current | hybrid | $2.20–$4.80 / 1k steps | Hosted Commercial API · Lightricks Open-Weight License | [Spec](https://framesfield.com/specs/ltx-lora-trainer) |
| Luma Ray 3.2 | video | current | hosted | $0.20 / sec (720p SDR) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/luma-ray-3) |
| Meta SAM 2 Video Segmentation | video | current | hybrid | $0.00 local · ~$0.02/clip API | Apache-2.0 (Open Weights) · Hosted Serverless API | [Spec](https://framesfield.com/specs/sam2-video) |
| Meta SAM 3 & SAM 3.1 Concept Segmentation | video | current | hybrid | $0 local · ~$0.005/req API | Meta Custom SAM License (NOT Apache 2.0 — see SAM 2 for unrestricted Apache 2.0) | [Spec](https://framesfield.com/specs/meta-sam-3) |
| MiniMax H3 (Hailuo 3) | video | current | hybrid | $0.08 – $0.13 / sec | Proprietary Cloud API · MiniMax H3 Community License (768p H3-Base weights; regional exclusions apply) | [Spec](https://framesfield.com/specs/minimax-h3) |
| MiniMax Hailuo 02 | video | legacy | hosted | $0.082 / sec (1080p) | Proprietary API | [Spec](https://framesfield.com/specs/minimax-hailuo-02) |
| OpenAI Sora 2 | video | discontinued | hosted | Discontinued (was $0.10 – $0.50 / sec) | Proprietary API | [Spec](https://framesfield.com/specs/sora-2) |
| Pika 2.2 | video | legacy | hosted | $0.04/s (720p) · $0.09/s (1080p) | Proprietary Commercial API & Subscription | [Spec](https://framesfield.com/specs/pika-2-2) |
| Pika H3 Flex | video | current | hybrid | $0.01 – $0.08 / sec | Proprietary Hosted API · Open Adapter Weights (inherits MiniMax H3 base license terms) | [Spec](https://framesfield.com/specs/pika-h3-flex) |
| PixVerse v4.5 API | video | legacy | hosted | $0.04/s (720p) · $0.08/s (1080p) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/pixverse-v4-5) |
| PixVerse V6 | video | current | hosted | $0.045 – $0.115 / sec | Proprietary Commercial API | [Spec](https://framesfield.com/specs/pixverse-v6) |
| PixVerse V7 | video | current | hosted | $0.036 – $0.266 / sec | Proprietary Commercial API | [Spec](https://framesfield.com/specs/pixverse-v7) |
| Runway Act-Two | video | current | hosted | $0.05 / sec ($3.00 / min) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/runway-act-two) |
| Runway Aleph 2.0 | video | current | hosted | $0.28 / sec ($0.56 min) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/runway-aleph-2) |
| Runway Gen-4 Turbo | video | current | hosted | $0.05 / sec | Proprietary API | [Spec](https://framesfield.com/specs/runway-gen-4) |
| Runway Gen-4.5 | video | current | hosted | $0.12 / sec | Proprietary API | [Spec](https://framesfield.com/specs/runway-gen-4-5) |
| Sync Lipsync 2.0 | video | current | hosted | $0.05 – $0.083 / sec @ 25 fps ($3 – $5 / min) | Proprietary Commercial API | [Spec](https://framesfield.com/specs/sync-lipsync-2) |
| Tencent HunyuanVideo 1.5 | video | current | open-weight | $0.00 (Open-Weight · $0.075/s API) | Tencent Hunyuan Community License | [Spec](https://framesfield.com/specs/hunyuan-video-1-5) |
| Topaz Video Upscale API | video | current | hosted | $0.01 – $0.08 / sec (2× at 60fps) | Proprietary Commercial API & Desktop Subscription | [Spec](https://framesfield.com/specs/topaz-video-upscale) |
| Vidu Q2 API | video | legacy | hosted | $0.05 – $0.10 / sec | Proprietary Commercial API | [Spec](https://framesfield.com/specs/vidu-q2) |
| Vidu Q4 | video | current | hosted | $0.045 – $0.39 / sec | Proprietary Commercial API | [Spec](https://framesfield.com/specs/vidu-q4) |
| Wan Video LoRA Trainer (fal.ai & musubi-tuner) | video | current | hybrid | $5.00 / 1k steps · $0 local | Apache-2.0 (Wan Weights & Local Training) · Hosted Commercial API | [Spec](https://framesfield.com/specs/wan-lora-trainer) |
