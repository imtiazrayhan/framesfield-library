# V2V Object Removal & Subject Swap Prompt Framework

## Lane A — Meta SAM 2 + Wan VACE 14B Clean-Plate Removal ($0.08/s)
GOLDEN RULE: Never write "remove the boom mic" in the positive prompt!
Positive Prompt Formula:
"[EXACT REVEALED EMPTY SURFACE & TEXTURE], [MATCHED DIRECTIONAL LIGHTING & COLOR TEMP], [SHUTTER GRAIN & DEPTH OF FIELD], static consistent architecture with zero foreground obstructions."
Negative Prompt Formula:
"[DELETED OBJECT NOUNS], dark cast shadow smudge, ghost outline, mask flicker, blurry patch, warped straight lines"

## Lane B — Kling O1 Mask-Free Subject / Wardrobe / Prop Swap ($0.168/s, keep_audio: true)
Positive Prompt Formula:
"Replace [EXACT ITEM IN @Video1] with [EXACT REPLACEMENT IN @Image1], matching realistic fabric creases, hand grip occlusion, and [SCENE KEY LIGHT DIRECTION]. Keep the speaker's exact face, expression, lip movement, hands, background geometry, and camera motion completely unchanged."
