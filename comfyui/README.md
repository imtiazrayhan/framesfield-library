# FramesField ComfyUI API Graphs

Verified, terminal-output ComfyUI API JSON workflows mirrored from [FramesField.com](https://framesfield.com/skills). Every graph terminates in a real output node (`SaveVideo` / `SaveImage`) and matches exact latent/frame strides.

## How to Load
- **ComfyUI Browser UI:** `Settings → Enable Dev Mode Options → Load (API Format)`
- **ComfyUI REST API:** wrap the JSON in `{"prompt": ...}` and `POST http://127.0.0.1:8188/prompt`
- **VRAM Fit Check:** [https://framesfield.com/tools/vram-calculator](https://framesfield.com/tools/vram-calculator)

| Graph | File | Target | Canonical Docs |
| --- | --- | --- | --- |
| ComfyUI ACE Music v1 Flash 8GB INT8 Graph (48 kHz + ABC Score) | [`comfyui-ace-music-v1-flash-8gb-int8-graph.api.json`](comfyui-ace-music-v1-flash-8gb-int8-graph.api.json) | ComfyUI (Dec 11, 2026+ build) / ACE Music v1 Flash INT8 (8 GB+ VRAM) | [Guide & Notes](https://framesfield.com/skills/comfyui-ace-music-v1-flash-8gb-int8-graph) |
| ComfyUI FLUX High-Res 4x Upscale Graph | [`comfyui-flux-upscale-and-inpaint-graph.api.json`](comfyui-flux-upscale-and-inpaint-graph.api.json) | ComfyUI / 4x-UltraSharp / Print 300 DPI | [Guide & Notes](https://framesfield.com/skills/comfyui-flux-upscale-and-inpaint-graph) |
| ComfyUI FLUX.1 Kontext / Dev Keyframe Batch Graph | [`comfyui-flux-kontext-keyframe-graph.api.json`](comfyui-flux-kontext-keyframe-graph.api.json) | ComfyUI / FLUX FP8 | [Guide & Notes](https://framesfield.com/skills/comfyui-flux-kontext-keyframe-graph) |
| ComfyUI FLUX.1 Schnell 4-Step Commercial Graph | [`comfyui-flux-schnell-apache-4step-graph.api.json`](comfyui-flux-schnell-apache-4step-graph.api.json) | ComfyUI / FLUX.1 Schnell (Apache 2.0) | [Guide & Notes](https://framesfield.com/skills/comfyui-flux-schnell-apache-4step-graph) |
| ComfyUI Ideogram 4.6 Dev FP8 Typography Graph (24GB) | [`comfyui-ideogram-4-6-dev-fp8-typography-graph.api.json`](comfyui-ideogram-4-6-dev-fp8-typography-graph.api.json) | ComfyUI v0.48+ / Ideogram 4.6 Dev FP8 (24GB VRAM) | [Guide & Notes](https://framesfield.com/skills/comfyui-ideogram-4-6-dev-fp8-typography-graph) |
| ComfyUI Lightricks LTX-2 I2V Video Graph | [`comfyui-ltx2-audio-video-graph.api.json`](comfyui-ltx2-audio-video-graph.api.json) | ComfyUI / Lightricks LTX-2 | [Guide & Notes](https://framesfield.com/skills/comfyui-ltx2-audio-video-graph) |
| ComfyUI Wan 2.2 Dual-Expert I2V Graph | [`comfyui-character-turnaround.api.json`](comfyui-character-turnaround.api.json) | ComfyUI | [Guide & Notes](https://framesfield.com/skills/comfyui-character-turnaround) |
| ComfyUI Wan 2.2 I2V 121-Frame Apache 2.0 Graph | [`comfyui-wan-2-2-i2v-apache-graph.api.json`](comfyui-wan-2-2-i2v-apache-graph.api.json) | ComfyUI / Alibaba Wan 2.2 I2V (Apache 2.0) | [Guide & Notes](https://framesfield.com/skills/comfyui-wan-2-2-i2v-apache-graph) |
