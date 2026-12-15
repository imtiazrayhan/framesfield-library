# Sequential Comic & Storyboard Panel Prompt Framework

Use alongside an attached 4-view Character Turnaround Sheet in FLUX 3, Midjourney V9, or Recraft V4.1
to keep character anatomy, wardrobe palette, ink line weight, and spatial blocking locked across pages.

## Single-Panel Prompt Formula
[PANEL ASPECT RATIO, SINGLE FULL-BLEED PANEL].
Camera & Blocking: [SHOT SIZE + CAMERA HEIGHT + LEFT/RIGHT 180-DEGREE POSITION].
Character & Action: [EXACT CHARACTER FROM ATTACHED TURNAROUND + LOCKED WARDROBE HEXES + ONE CLEAR GESTURE & EXPRESSION].
Setting & Lighting: [ENVIRONMENT + CONSISTENT LIGHT DIRECTION].
Style Anchor: [EXACT VERBATIM INK WEIGHT, COLORING TECHNIQUE & PAPER TEXTURE].
Keep upper 25-30% clean for future vector speech balloon. Strictly silent art: zero speech bubbles, zero text, zero comic borders.

## Sequential Page Pacing Checklist
- Never generate an entire 6-panel page in one prompt—render each panel cleanly at its exact slot ratio.
- Reuse the exact Style Anchor sentence word-for-word on every panel in the issue.
- Assemble silent panels on a 300 DPI page grid (Topaz Image API $0.08/page) and set crisp vector balloons (7-9pt uppercase comic font, 20% inner padding).
