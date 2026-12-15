---
name: vhs-bwdif-prores-aces
description: Execute broadcast-safe archival VHS/film restoration and 8-bit AI-to-DaVinci Resolve ACES mezzanine prep via FFmpeg: probe interlacing with idet, de-interlace with bwdif BEFORE any AI upscaler, block non-commercial CodeFormer (NTU S-Lab 1.0) on paid jobs in favor of BSD-3 GFPGAN v1.4 blended 65% + film grain, and transcode 8-bit AI MP4s to zero-warning 10-bit ProRes 422 HQ (format=yuv422p10le before deband) with ffprobe-verified bt709/bt709/bt709 NCLC 1-1-1 tags.
---

# VHS bwdif Restoration & ProRes 422 HQ ACES Prep Skill

## 1. Archival VHS / Hi8 De-Interlace Gate (ALWAYS Run Before AI Upscaling!)
1. Probe field order across 120 frames first:
   ```bash
   ffmpeg -i raw_vhs.mov -vf "idet" -frames:v 120 -f null - 2>&1 | grep -E "Single frame|Multi frame"
   ```
2. De-interlace cleanly into 10-bit ProRes 422 HQ (`mode=send_field` for smooth 59.94p camcorder VHS; `mode=send_frame` for 29.97p/25p):
   ```bash
   ffmpeg -v warning -y -i raw_vhs.mov \
     -vf "bwdif=mode=send_frame:parity=auto:deint=all,format=yuv422p10le,setparams=color_primaries=bt709:color_trc=bt709:colorspace=bt709:range=tv" \
     -c:v prores_ks -profile:v 3 -vendor apl0 -pix_fmt yuv422p10le -movflags +write_colr vhs_prog_10bit.mov
   ```
3. **Commercial License Red Line (Face Restoration):**
   - **BLOCK CodeFormer (`NTU S-Lab License 1.0`) on paid commercial work**—even when called through fal.ai or Replicate!
   - Use **GFPGAN v1.4 (`BSD-3 / Apache-2.0`)** or paid **Topaz Video / Image** commercially.
   - **Anti-Wax Blend:** Always blend restored output at **60–75% opacity** over the clean original (`0.35*A+0.65*B`) + subtle monochrome grain (`noise=alls=5:allf=t+u`) so human identity stays authentic.

## 2. De-Baking 8-Bit AI MP4s Into Verified 10-Bit ProRes 422 HQ (NCLC 1-1-1)
- **CRITICAL FILTER ORDER:** Put `format=yuv422p10le` **BEFORE** `deband` (avoids slow `bgr48le` swscaler warnings).
- **CRITICAL NCLC TAGS:** Include BOTH `setparams=color_primaries=bt709:color_trc=bt709:colorspace=bt709:range=tv` inside `-vf` AND `-movflags +write_colr` so QuickTime writes real `bt709/bt709/bt709` atoms (not `unknown`):
```bash
ffmpeg -v warning -y -i raw_ai_8bit.mp4 \
  -vf "format=yuv422p10le,deband=1thr=0.02:2thr=0.02:3thr=0.02:blur=1,setparams=color_primaries=bt709:color_trc=bt709:colorspace=bt709:range=tv" \
  -c:v prores_ks -profile:v 3 -vendor apl0 -pix_fmt yuv422p10le \
  -color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv -movflags +write_colr -an ai_aces_mezzanine.mov
```
- Verify via `ffprobe`: `pix_fmt=yuv422p10le`, `color_space=bt709`, `color_primaries=bt709`, `color_transfer=bt709`.
- **DaVinci Resolve CST Hand-Off:** Input Color Space = `Rec.709`, Input Gamma = `Gamma 2.4`, **Tone Mapping = `None`**, lift crushed AI `0 IRE` black floor, match 35mm grain to live A-roll, and tag `Rec.709-A` (`1-2-1`) for macOS QuickTime review screeners.
