---
name: poster-studio
description: >-
  All-inclusive poster art-direction and prompt-engineering studio for products
  (商品海报/电商主图/促销KV), portraits and people (人物海报/嘉宾/KOL/写真/影视风),
  and general objects or scenes (潮玩/美食/文创/数码/宠物/活动宣发/社媒封面). Use
  whenever the user asks to design, generate, or refine a poster from scratch or from
  reference photos, where the model autonomously selects the optimal style from a
  50-style tiered catalog, preserves and adapts the subject visually without cutouts,
  designs style-matched integrated typography, and crafts engine-agnostic prompts
  (invoking any available image model or delivering ready-to-use prompts).
---

# Poster Studio

An **engine-agnostic**, prompt-centric poster design studio. The agent acts as an **Art Director**: visually recognizing any reference subject, autonomously selecting the optimal aesthetic from a **50-style two-tier catalog**, designing **style-matched integrated typography** generated directly within the artwork, and outputting a cohesive prompt (and rendering it via whatever image generation capability is available when requested).

## Core Principles

1. **Autonomous Style Selection — Never Default to Generic**: Select the best-fitting primary style (optionally accented 70/30) via Two-Stage Lazy Loading from [references/style-matrix.md](./references/style-matrix.md) based on subject category, audience, emotional tone, and input image colors.
2. **Strict Token Hygiene**: Read **only** the Tier-1 index ([references/style-matrix.md](./references/style-matrix.md)) first, then read **only** the 1 (or at most 2) matching Tier-2 pack file(s) under `references/styles/`. **Never** load all 5 packs into context.
3. **Engine-Agnostic Prompts**: Never lock the workflow to a single image backend. Craft complete, natural-language prompts that work across modern image models (Gemini / Nano Banana, GPT Image, Seedream / 即梦, Qwen-Image / 通义万相, Midjourney, Flux, etc.). Only add model-specific flags (like `--ar`) if the user explicitly requests a specific tool format.
4. **Integrated Typography**: Text must be **generated together with the poster** so lettering form, brush/stroke weight, texture, perspective, and lighting harmonize with the overall visual style — never paste external flat system fonts.
5. **Visual Subject Recognition Over Cutouts**: Never rely on background-removal cutouts. When reference photo(s) exist, visually inspect them first, identify defining physical traits (shape, label/logo, facial features, heterochromia, material, color), and instruct the image model to preserve identity while naturally adapting pose, lighting, shadows, and environment.

---

## Workflow

### Step 1: Intake & Visual Subject Recognition

1. **Classify Subject & Goal**: Identify `product` (商品/电商), `portrait` (人物/模特/嘉宾/IP), `object` (潮玩/美食/文创/数码/宠物/静物), or `concept` (活动/品牌/抽象主题), plus target platform/aspect ratio from [references/platform-specs.md](./references/platform-specs.md) (default `3:4`).
2. **Recognize Reference Image(s)** *(if provided)*: Open the user's reference photo(s) with `read_file` and note exact visual anchors to lock in the prompt:
   - Products: silhouette, packaging colors, label placement, material (glass, matte, brushed metal, fabric).
   - Portraits / Pets: facial structure, eye colors/asymmetry, hairstyle/fur texture, expression, signature attire.
3. **Refine Poster Copy**: Keep on-poster copy concise and hierarchical (`Hero Title`, optional `Short Subtitle`, optional `1–3 word Tag/Price`). Avoid prohibited Chinese ad-law absolutes (`最/第一/唯一/国家级`).

### Step 2: Autonomous Style Selection (Two-Stage Lazy Loading)

1. **Tier-1 Routing**: Read [references/style-matrix.md](./references/style-matrix.md) and choose **1 Primary Style ID** (and optional 30% Secondary Accent) from the 50-style catalog.
2. **Tier-2 Recipe Fetch**: Read **ONLY** the matching pack file(s) under `references/styles/` listed in that row's `Pack` column.
3. **Art Direction Summary**: Briefly establish:
   - Selected style(s) + 1-sentence rationale tied to the subject.
   - Color palette, lighting & material mood, composition archetype, and style-matched typography form.

### Step 3: Prompt & Art Direction Crafting

Consult [references/prompt-engineering.md](./references/prompt-engineering.md) (and [references/subject-playbooks.md](./references/subject-playbooks.md) / [references/layout-and-typography.md](./references/layout-and-typography.md) as needed) to assemble one cohesive, detailed poster prompt combining:
- Aspect ratio & overall poster genre/aesthetic;
- Subject description (or strict reference-image identity lock + natural lighting/environment adaptation);
- Composition, focal hierarchy, negative space, and atmosphere;
- **Integrated Typography Directive**: exact quoted text (`"主标题"`, `"副标题"`), lettering style/material (e.g., brushed ink calligraphy, embossed foil serif, neon glass, stitched felt, bold condensed grotesque), placement zone, and contrast against backdrop.

### Step 4: Generate or Deliver Prompt (+ Visual Check)

- **If an image generation tool is available and the user wants the image generated**:
  1. Invoke the available image generation tool/subagent with the crafted prompt (and reference image path if supplied).
  2. Visually inspect the generated image via `read_file` for: subject identity fidelity, legible accurate Chinese/English lettering, unobstructed eyes/faces/product labels, coherent lighting, and overall poster craft. Refine and regenerate once if major defects appear.
  3. Deliver the final image along with the prompt used and a brief style note.
- **If the user asks for prompts only, or if no image generation backend is available/healthy**:
  - Present the complete, copy-paste-ready prompt clearly (plus chosen style, aspect ratio, and brief usage notes) so the user can run it in any image model immediately.

---

## Bundled References

- **Tier-1 Style Index & Quick-Router (50 Styles)**: [references/style-matrix.md](./references/style-matrix.md)
- **Tier-2 Style Recipe Packs** *(read ONLY the chosen pack)*:
  - [references/styles/commercial-lifestyle.md](./references/styles/commercial-lifestyle.md)
  - [references/styles/art-heritage.md](./references/styles/art-heritage.md)
  - [references/styles/photo-cinema-retro.md](./references/styles/photo-cinema-retro.md)
  - [references/styles/tactile-surreal-3d.md](./references/styles/tactile-surreal-3d.md)
  - [references/styles/subculture-illustration.md](./references/styles/subculture-illustration.md)
- **Subject Recognition & Adaptation Playbooks**: [references/subject-playbooks.md](./references/subject-playbooks.md)
- **Composition Archetypes & Integrated Typography**: [references/layout-and-typography.md](./references/layout-and-typography.md)
- **Platform Aspect Ratios & Safe Zones**: [references/platform-specs.md](./references/platform-specs.md)
- **Engine-Agnostic Prompt Formulas**: [references/prompt-engineering.md](./references/prompt-engineering.md)
