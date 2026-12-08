---
name: poster-studio
description: >-
  All-inclusive poster art-direction and prompt-engineering studio for products
  (商品海报/电商主图/促销KV), portraits and people (人物海报/嘉宾/KOL/写真/影视风),
  and general objects or scenes (潮玩/美食/文创/数码/宠物/活动宣发/社媒封面). Use
  whenever the user asks to design, generate, or refine a poster from scratch or from
  reference photos, where the model autonomously selects the optimal style from a
  100-style tiered catalog across diverse mediums, upgrades static poses into alive
  gestures while preserving subject identity without cutouts, designs style-matched
  integrated typography, and outputs strictly ONE high-craft poster by default.
---

# Poster Studio

An **engine-agnostic**, prompt-centric poster design studio. The agent acts as a **Commercial Art Director**: visually recognizing any reference subject, upgrading stiff postures into living gestures, picking a genuinely distinct aesthetic from a **100-style two-tier catalog (10 packs × 10 styles)**, injecting viral spatial/optical hooks + **style-matched integrated typography**, and producing **strictly 1 finished poster** by default.

## Core Principles

1. **Strict Single-Output Discipline (单版直出，严禁多版浪费 Token)**:
   - Default output is **STRICTLY ONE (1) poster**: pick 1 best style, craft 1 complete prompt, and invoke image generation **1 time** (producing 1 image).
   - **NEVER** generate 2–3 versions or comparisons unless the user explicitly asks for multiple options (e.g., `"出3版"` / `"生成2张对比"`).
   - Keep replies concise; during visual check, accept the first output if solid and allow **at most 1** retry ONLY for fatal defects.
2. **Anti-Homogenization & Strict Token Hygiene**: Read **only** the Tier-1 index ([references/style-matrix.md](./references/style-matrix.md)) first, consciously diversify across visual mediums (Printmaking / Painting / Heritage / Cinema / Tactile Craft / Optical 3D / Retro Subculture / Illustration — **never** default mechanically to `minimal-luxury` or `editorial-magazine`), then read **only** the 1 matching pack under `references/styles/`.
3. **Alive Pose & Interaction (拒绝证件照式呆板站姿)**: Unless the user asks to freeze the original pose, **separate Identity Lock from Pose Staging** using [references/pose-and-staging.md](./references/pose-and-staging.md) — give pets/animals, people, and products dynamic gestures, head tilts, prop/lettering interaction, or kinetic energy.
4. **Engine-Agnostic Prompts & Mandatory Visual Hook**: Write natural-language prompts usable across any modern image model (Gemini / Nano Banana, GPT Image, Seedream / 即梦, Qwen-Image / 通义万相, Midjourney, Flux). Inject **at least 1 Signature Visual Hook** from [references/prompt-engineering.md](./references/prompt-engineering.md) with `70/25/5` color restraint.
5. **Integrated Typography & Visual Subject Recognition**: Text is generated natively inside the poster (matching medium, material, and light). Inspect reference photos via `read_file` to lock identity visually instead of using cutouts.

---

## Workflow

### Step 1: Intake, Subject Recognition & Pose Choice
1. Classify `product` / `portrait` / `object` / `concept` and pick aspect ratio from [references/platform-specs.md](./references/platform-specs.md) (default `3:4`).
2. If reference photo(s) exist, inspect via `read_file` to lock defining identity traits (face, heterochromia/eye colors, fur markings, packaging geometry, logo).
3. Consult [references/pose-and-staging.md](./references/pose-and-staging.md) to select **1 lively Pose / Staging action** suited to the subject (e.g., `curious-head-tilt`, `paw-over-frame`, `over-shoulder-turn`, `diagonal-levitation`).
4. Distill copy into **1 punchy Hero Title** (`2–6` Chinese chars or `1–3` English words) + optional short `Subtitle` + optional micro `Tag`. Avoid prohibited Chinese ad-law absolutes (`最/第一/唯一/国家级`).

### Step 2: Two-Stage Autonomous Style Selection
1. Read [references/style-matrix.md](./references/style-matrix.md) -> choose **1 Primary Style ID** (+ optional 30% accent) that creates fresh, memorable medium contrast rather than repetitive photo clichés.
2. Read **ONLY** the 1 matching pack under `references/styles/` to retrieve palette, lighting/medium DNA, typography form, and optical keywords.

### Step 3: Craft One High-Craft Poster Prompt
Consult [references/prompt-engineering.md](./references/prompt-engineering.md) (plus [references/subject-playbooks.md](./references/subject-playbooks.md) / [references/layout-and-typography.md](./references/layout-and-typography.md) as needed) to assemble **1 cohesive prompt** combining:
- Aspect ratio + chosen medium/style + `70/25/5` palette;
- Reference identity lock + **selected alive Pose & Vitality cues**;
- At least **1 Viral Visual Hook** + real optical/medium physics;
- **Integrated Typography**: exact quoted text (`"主标题"`), medium-matched lettering form/material, layering/contrast zone, and zero-gibberish guardrail.

### Step 4: Generate 1 Output (or Deliver Prompt) & Quick Check
- **If an image model is available and the user wants a rendered poster**: invoke it **once** for **1 image**, inspect via `read_file` (identity fidelity, alive pose, legible quoted text, unobstructed face/label, style fidelity), retry at most once ONLY for fatal defects, then deliver.
- **If prompts-only is requested or no image backend is available/healthy**: deliver the single complete ready-to-use prompt clearly with chosen style, pose, and aspect ratio.

---

## Bundled References

- **Tier-1 Style Index & Anti-Homogenization Router (100 Styles)**: [references/style-matrix.md](./references/style-matrix.md)
- **Tier-2 Style Packs (10 Packs × 10 Styles)** *(read ONLY the chosen pack)*: [01-commercial-luxury.md](./references/styles/01-commercial-luxury.md) · [02-lifestyle-atmospheric.md](./references/styles/02-lifestyle-atmospheric.md) · [03-eastern-global-heritage.md](./references/styles/03-eastern-global-heritage.md) · [04-fine-art-painting.md](./references/styles/04-fine-art-painting.md) · [05-printmaking-ephemera.md](./references/styles/05-printmaking-ephemera.md) · [06-cinema-photography.md](./references/styles/06-cinema-photography.md) · [07-tactile-craft-3d.md](./references/styles/07-tactile-craft-3d.md) · [08-surreal-optical-space.md](./references/styles/08-surreal-optical-space.md) · [09-retro-subculture-tech.md](./references/styles/09-retro-subculture-tech.md) · [10-illustration-pop-niche.md](./references/styles/10-illustration-pop-niche.md)
- **Core Craft Guides**: [pose-and-staging.md](./references/pose-and-staging.md) · [subject-playbooks.md](./references/subject-playbooks.md) · [layout-and-typography.md](./references/layout-and-typography.md) · [platform-specs.md](./references/platform-specs.md) · [prompt-engineering.md](./references/prompt-engineering.md)
