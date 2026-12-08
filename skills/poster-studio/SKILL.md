---
name: poster-studio
description: >-
  All-inclusive poster art-direction and prompt-engineering studio for products
  (商品海报/电商主图/促销KV), portraits and people (人物海报/嘉宾/KOL/写真/影视风),
  and general objects or scenes (潮玩/美食/文创/数码/宠物/活动宣发/社媒封面). Use
  whenever the user asks to design, generate, or refine a poster from scratch or from
  reference photos, where the model first proposes up to 3 distinct creative concepts
  (combining 24 layout engines, 100 tiered styles, and 30 dynamic poses) for user
  confirmation before generating strictly ONE high-craft poster with integrated typography.
---

# Poster Studio

An **engine-agnostic**, prompt-centric poster design studio built on a **4D Orthogonal System**: **24 Creative Concept Engines × 100 Tiered Styles × 30 Dynamic Poses × Style-Matched Integrated Typography**.

## Core Principles

1. **Pre-Generation 3-Choice Confirmation (出图前最多 3 选 1，防跑偏 + 省 Token)**:
   - When the user has **NOT** explicitly specified both style & layout (and did not say `"直接出图"` / `"不用问"`), **DO NOT generate images yet** and **DO NOT load any Tier-2 style packs yet**.
   - Read only Tier-1 [references/creative-concepts.md](./references/creative-concepts.md) + [references/style-matrix.md](./references/style-matrix.md), propose **at most 3 genuinely distinct Creative Proposals** enforcing the **3×3 Diversity Lock** (3 different Creative Families × 3 different Style Packs × 3 different Alive Poses), and **stop to let the user reply `1` / `2` / `3`**.
   - **Fast-Track Skip**: If the user already specified a clear style/concept or asked for immediate generation, skip confirmation and go straight to Step 3–4.
2. **Strict Single-Output Discipline (严格单版直出)**: Once confirmed (or fast-tracked), generate **STRICTLY ONE (1) poster** (1 prompt -> 1 image). Never generate 2–3 image variations unless explicitly requested. Accept solid first results; allow at most 1 retry ONLY for fatal defects.
3. **Strict Token Hygiene & Anti-Homogenization**: After the user picks `1`/`2`/`3`, load **ONLY** the 1 matching pack under `references/styles/`. Diversify across mediums — never default mechanically to `minimal-luxury` or `editorial-magazine`.
4. **Alive Pose & Visual Subject Recognition**: Separate **Identity Lock** from **Pose Staging** ([references/pose-and-staging.md](./references/pose-and-staging.md)). Inspect reference photos via `read_file` to preserve identity while upgrading stiff stares into lively gestures without cutouts.
5. **Engine-Agnostic & Integrated Typography**: Write natural-language prompts usable on any image model; text is generated natively inside the poster matching its medium, material, and lighting.

---

## Workflow

### Step 1: Intake & Reference Recognition
1. Classify `product` / `portrait` / `object` / `concept` and pick target ratio from [references/platform-specs.md](./references/platform-specs.md) (default `3:4`).
2. If reference photo(s) exist, inspect via `read_file` to lock defining identity traits (face, heterochromia/eye colors, fur markings, packaging geometry, logo).
3. Distill copy into **1 punchy Hero Title** (`2–6` Chinese chars or `1–3` English words) + optional short `Subtitle` (avoid prohibited Chinese ad-law absolutes `最/第一/唯一/国家级`).

### Step 2: 3-Choice Creative Proposal (Unless Fast-Tracked)
1. Read **only** [references/creative-concepts.md](./references/creative-concepts.md) and [references/style-matrix.md](./references/style-matrix.md).
2. Present **at most 3 distinct proposals** spanning 3 different Creative Families, 3 different Style Packs, and 3 different Alive Poses (from [references/pose-and-staging.md](./references/pose-and-staging.md) or quick summary). Format each concisely in 2 lines (`方案 N：<创意引擎> × <画风>` + 1-sentence scene/pose/typography hook).
3. **Wait for user selection (`1` / `2` / `3`)** before loading Tier-2 packs or calling any image generator.

### Step 3: Load 1 Pack & Craft 1 Prompt
1. Read **ONLY** the 1 chosen Tier-2 style pack under `references/styles/`, plus [references/pose-and-staging.md](./references/pose-and-staging.md) & [references/prompt-engineering.md](./references/prompt-engineering.md) (and [references/subject-playbooks.md](./references/subject-playbooks.md) / [references/layout-and-typography.md](./references/layout-and-typography.md) as needed).
2. Assemble **1 cohesive prompt** fusing: Creative Concept spatial blueprint + chosen Style/Medium (`70/25/5` palette) + Reference Identity Lock + Alive Pose + Integrated Typography (`"主标题"`).

### Step 4: Generate 1 Poster (or Deliver Prompt) & Quick Check
- **If an image model is available and the user wants a rendered poster**: invoke it **once** for **1 image**, visually check via `read_file` (identity fidelity, creative concept execution, alive pose, legible quoted text, unobstructed face/label), retry at most once ONLY for fatal defects, then deliver.
- **If prompts-only is requested or no image backend is available/healthy**: deliver the single complete ready-to-use prompt clearly.

---

## Bundled References

- **24 Creative Concept Engines (6 Families)**: [references/creative-concepts.md](./references/creative-concepts.md)
- **Tier-1 Style Index & Anti-Homogenization Router (100 Styles)**: [references/style-matrix.md](./references/style-matrix.md)
- **Tier-2 Style Packs (10 Packs × 10 Styles)** *(read ONLY the 1 chosen pack)*: [01-commercial-luxury.md](./references/styles/01-commercial-luxury.md) · [02-lifestyle-atmospheric.md](./references/styles/02-lifestyle-atmospheric.md) · [03-eastern-global-heritage.md](./references/styles/03-eastern-global-heritage.md) · [04-fine-art-painting.md](./references/styles/04-fine-art-painting.md) · [05-printmaking-ephemera.md](./references/styles/05-printmaking-ephemera.md) · [06-cinema-photography.md](./references/styles/06-cinema-photography.md) · [07-tactile-craft-3d.md](./references/styles/07-tactile-craft-3d.md) · [08-surreal-optical-space.md](./references/styles/08-surreal-optical-space.md) · [09-retro-subculture-tech.md](./references/styles/09-retro-subculture-tech.md) · [10-illustration-pop-niche.md](./references/styles/10-illustration-pop-niche.md)
- **Pose, Subject, Composition, Specs & Prompts**: [pose-and-staging.md](./references/pose-and-staging.md) · [subject-playbooks.md](./references/subject-playbooks.md) · [layout-and-typography.md](./references/layout-and-typography.md) · [platform-specs.md](./references/platform-specs.md) · [prompt-engineering.md](./references/prompt-engineering.md)
