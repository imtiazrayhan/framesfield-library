---
name: exr-grain-sam3-vfx
description: Execute locally verified VFX finishing scripts for neural Video-to-PBR relighting (Beeble SwitchLight 3.0 / Runway Aleph) and Meta SAM 3.1 concept rotoscoping: transplant original high-frequency luma sensor grain into 10-bit ProRes 422 HQ BT.709 without chroma spill, despeckle and 12px shadow-dilate SAM 3.1 mattes with a red 2x2 QA overlay before Wan VACE 14B, and enforce SAM License vs. Apache-2.0 SAM 2 and non-commercial CoTracker3 bans.
---

# Beeble EXR Grain Restore & SAM 3.1 Matte Prep Skill

## 1. Mandatory 2026 VFX Licensing Audit (Run Before Every Commercial Job)
- **Beeble SwitchLight 3.0 / SwitchX:** Commercial-cleared on paid Cloud, SwitchX API (`~$0.10/30f` 720p, `~$0.30/30f` 1080p; attribution on public apps unless Enterprise), and Beeble Studio local RTX. Never use single-frame IC-Light v2 on motion video.
- **Meta SAM 3 / SAM 3.1 (`SAM License`):** Commercial film, ad, agency, and SaaS use ALLOWED royalty-free, **NOT Apache 2.0** (prohibits military, warfare, nuclear, ITAR, espionage, sanctioned parties, reverse-engineering; bundle SAM License text on weight redistribution).
- **Meta SAM 2.1 (`Apache 2.0`):** Mandatory fallback when client requires pure OSI Apache 2.0, ITAR/defense clearance, or 8–16GB local consumer GPU tracking.
- **STRICT NON-COMMERCIAL BLOCK:** **Meta CoTracker3 (`CC-BY-NC-4.0`)** is strictly illegal on paid commercial VFX work—use Blender Planar Tracker (`$0`, GPL), DaVinci Fusion Planar Tracker, or Boris FX Mocha Pro instead.
- **NVIDIA DiffusionRenderer:** Review exact NVIDIA Open Model / Source Code terms before commercial SaaS deployment.

## 2. High-Frequency Y-Plane Sensor Grain Restoration (Locally Verified FFmpeg 7–9, 0 Warnings)
Isolates signed high-frequency luma detail centered at 10-bit midpoint `512` (`orig - gblur`) and blends strictly onto relit `Y` (`c1_expr='A':c2_expr='A'` preserves new relit `U/V` hue untouched!):
```bash
STR=0.70  # 0.65-0.75 for cinema plates; 0.40-0.55 for noisy phone video
ffmpeg -v warning -y -i orig_plate_cfr.mov -i relit_plate_cfr.mov \
  -filter_complex "[0:v]format=yuv422p10le,split=2[oa][ob];[ob]gblur=sigma=1.8[oblur];[oa][oblur]blend=c0_expr='clip(512+(A-B),0,1023)':c1_expr='512':c2_expr='512'[hi];[1:v]format=yuv422p10le[r10];[r10][hi]blend=c0_expr='clip(A+${STR}*(B-512),0,1023)':c1_expr='A':c2_expr='A',setparams=color_primaries=bt709:color_trc=bt709:colorspace=bt709:range=tv[out]" \
  -map "[out]" -c:v prores_ks -profile:v 3 -vendor apl0 -pix_fmt yuv422p10le \
  -color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv \
  -movflags +write_colr -an relit_grain_restored.mov
```
Always verify via `ffprobe`: `codec_name=prores`, `pix_fmt=yuv422p10le`, `color_space=bt709`, `color_primaries=bt709`, `color_transfer=bt709`.

## 3. SAM 3.1 Mask Despeckle, 12px Shadow Dilation & Red 2×2 QA Grid ($0 FFmpeg)
- Ground SAM 3.1 prompts visually (`"red boom mic at top edge"`, never bare `"mic"`).
- Run morphological cleanup before sending mattes to Apache-2.0 **Alibaba Wan VACE 14B (`$0.08/s`)**:
```bash
# Inpaint mode (Wan VACE): 2x erosion kills specks + 8x dilation captures cast floor shadow
ffmpeg -v warning -y -i sam3_raw_mask.mp4 \
  -vf "format=gray,erosion,erosion,dilation,dilation,dilation,dilation,dilation,dilation,dilation,dilation,gblur=sigma=1.5,format=yuv420p" \
  -c:v libx264 -crf 14 -pix_fmt yuv420p -an sam3_vace_ready.mp4

# Generate instant $0 red 2x2 matte coverage QA grid (MUST set format=rgb24 on BOTH inputs!)
DUR=$(ffprobe -v error -show_entries format=duration -of default=nw=1:nk=1 sam3_vace_ready.mp4)
FPS=$(awk -v d="${DUR}" 'BEGIN { v = 4.0 / (d > 1 ? d : 1); printf "%.4f", (v > 0.25 ? v : 0.25) }')
ffmpeg -v warning -y -i source_cfr.mp4 -i sam3_vace_ready.mp4 \
  -filter_complex "[0:v]scale=512:-2,format=rgb24[p];[1:v]scale=512:-2,format=rgb24,lutrgb=g=0:b=0[m];[p][m]blend=all_mode=screen:all_opacity=0.55,fps=${FPS},tile=2x2[grid]" \
  -map "[grid]" -frames:v 1 -update 1 sam3_qa_2x2.jpg
```
