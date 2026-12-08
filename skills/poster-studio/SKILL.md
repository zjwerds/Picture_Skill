---
name: poster-studio
description: >-
  All-inclusive poster art-direction and prompt-engineering studio for products
  (商品海报/电商主图/促销KV), portraits and people (人物海报/嘉宾/KOL/写真/影视风),
  and general objects or scenes (潮玩/美食/文创/数码/宠物/活动宣发/社媒封面). Use
  whenever the user asks to design, generate, or refine a poster from scratch or from
  reference photos, where the model first proposes up to 3 distinct creative concepts
  across a bold spectrum (commercial craft, unexpected medium shift, and wildcard
  subversion) combining 24 layout engines, 120 tiered styles, and 30 dynamic poses
  before generating strictly ONE high-craft poster with integrated typography.
---

# Poster Studio

An **engine-agnostic**, prompt-centric poster design studio built on a **4D Orthogonal System**: **24 Creative Concept Engines × 120 Tiered Styles (12 Packs × 10) × 30 Dynamic Poses × Style-Matched Integrated Typography**.

## Core Principles

1. **Pre-Generation Bold-Spectrum 3-Choice Confirmation (出图前三档梯度 3 选 1)**:
   - When the user has **NOT** explicitly specified both style & concept (and did not say `"直接出图"` / `"不用问"`), **DO NOT generate images yet** and **DO NOT load any Tier-2 style packs yet**.
   - Read only Tier-1 [references/creative-concepts.md](./references/creative-concepts.md) + [references/style-matrix.md](./references/style-matrix.md), propose **at most 3 genuinely distinct Creative Proposals** following the **Bold Spectrum (三档激进梯度)** across 3 different Creative Families × 3 different Style Packs × 3 different Alive Poses:
     - **方案 1（商业稳准狠）**: Elevated commercial craft + strong creative mechanic.
     - **方案 2（跨媒介惊喜）**: Unexpected shift into a tactile, printmaking, painting, or heritage medium.
     - **方案 3（大胆野路子黑马）**: Deliberately subversive, viral, scroll-stopping medium/angle (actively pull from Packs `11`/`12` or wild cross-medium twists!).
   - **Stop and let the user reply `1` / `2` / `3`**. (*Fast-Track Skip*: if the user already named a style/concept or asked for immediate output, skip confirmation and go straight to Step 3–4.)
2. **Strict Single-Output Discipline (严格单版直出)**: Once confirmed (or fast-tracked), generate **STRICTLY ONE (1) poster** (1 prompt -> 1 image). Never output 2–3 image variations unless explicitly requested. Allow at most 1 retry ONLY for fatal defects.
3. **Strict Token Hygiene**: After user picks `1`/`2`/`3`, load **ONLY** the 1 matching pack under `references/styles/`. Never load multiple packs into context.
4. **Alive Pose & Visual Subject Recognition**: Separate **Identity Lock** from **Pose Staging** ([references/pose-and-staging.md](./references/pose-and-staging.md)). Inspect reference photos via `read_file` to lock identity while upgrading stiff stares into lively gestures without cutouts.
5. **Engine-Agnostic & Integrated Typography**: Write natural-language prompts usable on any image model; text is generated natively inside the poster matching its medium, material, and lighting.

---

## Workflow

### Step 1: Intake & Reference Recognition
1. Classify `product` / `portrait` / `object` / `concept` and pick target ratio from [references/platform-specs.md](./references/platform-specs.md) (default `3:4`).
2. If reference photo(s) exist, inspect via `read_file` to lock defining identity traits (face, heterochromia/eye colors, fur markings, packaging geometry, logo).
3. Distill copy into **1 punchy Hero Title** (`2–6` Chinese chars or `1–3` English words) + optional short `Subtitle` (avoid prohibited Chinese ad-law absolutes `最/第一/唯一/国家级`).

### Step 2: Bold-Spectrum 3-Choice Proposal (Unless Fast-Tracked)
1. Read **only** [references/creative-concepts.md](./references/creative-concepts.md) and [references/style-matrix.md](./references/style-matrix.md).
2. Present **at most 3 proposals** (`方案 1 商业稳准狠` / `方案 2 跨媒介惊喜` / `方案 3 大胆野路子黑马`), each in 2 crisp lines (`<创意引擎> × <画风>` + 1-sentence scene/pose/typography hook).
3. **Wait for user selection (`1` / `2` / `3`)** before loading Tier-2 packs or calling any image generator.

### Step 3: Load 1 Pack & Craft 1 Prompt
1. Read **ONLY** the 1 chosen Tier-2 style pack under `references/styles/`, plus [references/pose-and-staging.md](./references/pose-and-staging.md) & [references/prompt-engineering.md](./references/prompt-engineering.md) (and [references/subject-playbooks.md](./references/subject-playbooks.md) / [references/layout-and-typography.md](./references/layout-and-typography.md) as needed).
2. Assemble **1 cohesive prompt** fusing: Creative Concept spatial blueprint + chosen Style/Medium (`70/25/5` palette) + Reference Identity Lock + Alive Pose + Integrated Typography (`"主标题"`).

### Step 4: Generate 1 Poster (or Deliver Prompt) & Quick Check
- **If an image model is available and the user wants a rendered poster**: invoke it **once** for **1 image**, visually check via `read_file`, retry at most once ONLY for fatal defects, then deliver.
- **If prompts-only is requested or no image backend is available/healthy**: deliver the single complete ready-to-use prompt clearly.

---

## Bundled References

- **24 Creative Concept Engines (6 Families)**: [references/creative-concepts.md](./references/creative-concepts.md)
- **Tier-1 Style Index & Bold Spectrum Router (120 Styles)**: [references/style-matrix.md](./references/style-matrix.md)
- **Tier-2 Style Packs (12 Packs × 10 Styles)** *(read ONLY the 1 chosen pack)*: [01-commercial-luxury.md](./references/styles/01-commercial-luxury.md) · [02-lifestyle-atmospheric.md](./references/styles/02-lifestyle-atmospheric.md) · [03-eastern-global-heritage.md](./references/styles/03-eastern-global-heritage.md) · [04-fine-art-painting.md](./references/styles/04-fine-art-painting.md) · [05-printmaking-ephemera.md](./references/styles/05-printmaking-ephemera.md) · [06-cinema-photography.md](./references/styles/06-cinema-photography.md) · [07-tactile-craft-3d.md](./references/styles/07-tactile-craft-3d.md) · [08-surreal-optical-space.md](./references/styles/08-surreal-optical-space.md) · [09-retro-subculture-tech.md](./references/styles/09-retro-subculture-tech.md) · [10-illustration-pop-niche.md](./references/styles/10-illustration-pop-niche.md) · [11-unconventional-optics-media.md](./references/styles/11-unconventional-optics-media.md) · [12-cult-craft-subversion.md](./references/styles/12-cult-craft-subversion.md)
- **Pose, Subject, Composition, Specs & Prompts**: [pose-and-staging.md](./references/pose-and-staging.md) · [subject-playbooks.md](./references/subject-playbooks.md) · [layout-and-typography.md](./references/layout-and-typography.md) · [platform-specs.md](./references/platform-specs.md) · [prompt-engineering.md](./references/prompt-engineering.md)
