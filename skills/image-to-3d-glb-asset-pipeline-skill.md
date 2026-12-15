---
name: image-to-3d-glb-pipeline
description: Prepare clean orthographic reference stills for Tripo 3D or Meshy 3D Image-to-3D generation, optimize resulting .glb PBR meshes (metric scale, origin pivot, <=30k web triangles, Draco/WebP compression under 2 MB), and wire zero-LCP-regression web 3D viewers or Blender MCP studio renders.
---

# Image-to-3D GLB Mesh & Web/Blender Prep Protocol

Whenever generating, inspecting, optimizing, or embedding AI 3D assets (`.glb` / `.fbx`) from Tripo 3D or Meshy 3D, enforce this end-to-end technical pipeline:

## 1. Pre-Generation 2D Input Gate & API Version Guard (Dec 2026)
AI 3D reconstruction fails whenever the input still contains dramatic shadows, cluttered rooms, or extreme wide-angle distortion. Before calling Tripo 3D (`$0.30` std textured GLB on USD-native H-Series / H3.5 Preview) or Meshy 3D API v2 (`$0.40` textured default-quad **T3 Preview** or `~$0.60` **Meshy-7.5** on Pro):
- **Enforce Current Endpoints Only:**
  - On **Tripo 3D**, pin current **H-Series / H3.5 Preview** model IDs (up to 5M faces + built-in watertight/thin-wall Auto Fix printability check)—do NOT call retired `v2.5-20250123`.
  - On **Meshy 3D**, target **API v2 (`/openapi/v2/`)**, **Meshy CLI 1.0** (`meshy inspect model`), and hosted **Remote MCP (`https://mcp.meshy.ai/mcp`)**. Never generate new scripts on `meshy-7` (retires Dec 31, 2026), API v1, or local `@meshy-ai/meshy-mcp-server` (shutting down March 15, 2027). Note Text-to-Motion `prime` mode is geo-blocked (HTTP 400) in EU/UK/South Korea—pass `mode: "swift"` there.
- Supply an **isolated front-elevation or clean 3/4 studio still** on pure matte white or transparent alpha (generated natively via `Google Nano Banana 3` `background: transparent` RGBA, `Seedream 5.5` RGBA PNG, `Ideogram 4.6` transparent mode, or `FLUX 3 Image` + `Bria RMBG 2.0`).
- Ensure flat, even `5600K` lighting so baked shadows do not permanently paint dark streaks onto the albedo PBR texture map (Tripo Texture v3.5 enables `delight` by default to strip residual directional shadows cleanly).
- Choose explicit topology add-ons only when needed: keep standard GLB for web spin viewers; request **Quad topology** (`+$0.05` Tripo Quad FBX or **Meshy T3 Preview** default quads at 10 cr mesh / 20 cr textured = `$0.40`) when artists will subdivide or sculpt in Blender/ZBrush; request **Low-Poly** (`+$0.10` Tripo) for real-time mobile games; use **Meshy-7.5** (`+1 cr` Rigging Check) for biped/quadruped auto-rigging.
- **Immediate Local Archive:** Always download and persist Tripo 3D outputs immediately after task completion—Tripo enforces **7-day server retention** on generated files.

## 2. Web Delivery Compression & Inspection (`gltf-transform`)
Raw AI-generated `.glb` files commonly ship at `8–25 MB` with uncompressed 4K PNG textures that stall mobile browsers. Optimize every web `.glb` cleanly before embedding:
```bash
# Inspect triangle count, texture dimensions, and file size
npx @gltf-transform/cli inspect ./raw/product.glb

# Compress geometry (Meshopt/Draco) and convert embedded textures to 1024px WebP (<2 MB target)
npx @gltf-transform/cli optimize ./raw/product.glb ./public/models/product.glb \
  --compress meshopt \
  --texture-compress webp \
  --texture-size 1024
```
Target limits for web e-commerce viewers:
- **File size:** `<= 2.0 MB` compressed `.glb` (ideal `< 1.2 MB`).
- **Triangle budget:** `<= 30,000` triangles for interactive hero SKUs (`<= 10,000` for grid items).
- **Pivot & Scale:** Bottom-center origin `(0, 0, 0)` resting cleanly on floor plane `Y = 0` in real-world meters (`glTF` spec).

## 3. Zero-LCP-Regression Web Embedding Rule
Never eagerly hydrate Three.js or `<model-viewer>` blocking initial page render:
- Render an instant sharp static **WebP poster image** matching the exact initial 3D camera angle (`poster="/images/product-hero.webp"` with explicit `width`/`height`).
- Set `reveal="interaction"` or lazy-initialize WebGL via `IntersectionObserver` only when scrolled into view, and provide keyboard/button fallback controls.

## 4. Blender MCP Studio Handoff
When routing the GLB into Blender via Blender MCP (`Skill 17`) for orthographic catalog stills or turntable video loops, verify real-world scale, disable harsh auto-baked specular overrides, apply a neutral 3-point softbox HDRI/area rig, and export lossless PNG frames.
