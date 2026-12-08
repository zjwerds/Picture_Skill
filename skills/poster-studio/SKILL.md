---
name: poster-studio
description: >-
  All-inclusive poster art-direction and prompt-engineering studio for products
  (商品海报/电商主图/促销KV), portraits and people (人物海报/嘉宾/KOL/写真/影视风),
  and general objects or scenes (潮玩/美食/文创/数码/宠物/活动宣发/社媒封面). Use
  whenever the user asks to design, generate, or refine a poster from scratch or from
  reference photos, where the model first proposes up to 3 distinct creative concepts
  across a bold spectrum (commercial craft, unexpected medium shift, and wildcard
  subversion) combining 24 layout engines, 150 tiered styles, 30 dynamic poses, and
  cinematic camera/lens spatial staging before generating strictly ONE high-craft
  poster with integrated typography.
---

# Poster Studio

An **engine-agnostic**, 5D prompt-centric poster studio: **24 Creative Engines × 150 Tiered Styles (15 Packs × 10) × 30 Dynamic Poses × Camera/Lens Spatial Staging × Style-Matched Integrated Typography**.

## ⛔ HARD EXECUTION RULES (READ FIRST)

1. **TURN 1 = TEXT ONLY, ZERO IMAGE CALLS**: Unless the user explicitly named a concrete style AND asked for immediate output (`"直接出图"` / `"不用问"`), **NEVER call any image generation tool or subagent in Turn 1**. Generating any draft/preview before confirmation poisons context and is strictly forbidden.
2. **TURN 2 = STRICTLY ONE (1) IMAGE**: After user picks `1` / `2` / `3`, call image generation **once** for **1** poster using ONLY the user's original reference photo (never a previous draft). Allow at most 1 silent retry ONLY for fatal defects (wrong/garbled main title or broken subject identity).
3. **SILENT DELIVERY (交付即闭嘴)**: After delivering the final poster (or prompt if prompt-only), output at most **1 compact metadata line** (`风格：...｜创意：...｜机位：...｜比例：...`) and **STOP**. **STRICTLY FORBIDDEN** to add `"下一步建议"`, `"你可以继续..."`, `"要不要换比例/改文案"`, bulleted follow-up menus, or design essays.
4. **TOKEN HYGIENE**: In Turn 1 read ONLY Tier-1 `creative-concepts.md` + `style-matrix.md` (ZERO Tier-2 packs). In Turn 2 read ONLY the **1** chosen pack under `references/styles/` + `pose-and-staging.md` + `camera-and-staging.md` + `prompt-engineering.md`.

---

## Workflow

### Turn 1: Recognize & Propose (NO IMAGE CALLS)
1. Classify `product` / `portrait` / `object` / `concept` and target ratio from [references/platform-specs.md](./references/platform-specs.md) (default `3:4`). If reference photo(s) exist, inspect via `read_file` to lock defining traits.
2. Distill copy into **1 punchy Hero Title** (`2–6` Chinese chars or `1–3` English words) + optional short `Subtitle` (avoid prohibited Chinese ad-law absolutes `最/第一/唯一/国家级`).
3. Read **ONLY** [references/creative-concepts.md](./references/creative-concepts.md) and [references/style-matrix.md](./references/style-matrix.md).
4. Present **at most 3 distinct proposals** across 3 different Creative Families × 3 different Style Packs × 3 different Alive Poses & Camera Angles:
   - `方案 1（商业稳准狠）` — Elevated commercial craft + strong creative mechanic.
   - `方案 2（跨媒介惊喜）` — Unexpected shift into tactile, printmaking, painting, or heritage medium.
   - `方案 3（大胆野路子黑马）` — Deliberately subversive wildcard (actively pull from Packs `11`–`15` or wild twists).
5. End with `回复 1 / 2 / 3 确认后直接出图。` and **STOP**. *(Fast-Track Skip: only if user explicitly specified style/concept AND requested immediate generation, jump straight to Turn 2.)*

### Turn 2: Load 1 Pack, Craft Clean Prose Prompt & Generate 1 Image
1. Read **ONLY** the 1 chosen pack under `references/styles/`, plus [references/pose-and-staging.md](./references/pose-and-staging.md), [references/camera-and-staging.md](./references/camera-and-staging.md), and [references/prompt-engineering.md](./references/prompt-engineering.md) (and `subject-playbooks.md` / `layout-and-typography.md` only if needed).
2. Write **1 fluent, jargon-free visual prompt** obeying the **1+1+1 Purity Rule** (zero bracket headers, zero internal IDs, zero negative-word laundry lists), translating chosen camera angle, focal length, 3-layer spatial coordinates, pose, and style into concrete visual prose.
3. Generate **1** poster (referencing ONLY the user's original image if supplied), visually verify via `read_file`, then output ONLY the image + 1 metadata line and STOP.

---

## Bundled References

- **24 Creative Concept Engines (6 Families)**: [references/creative-concepts.md](./references/creative-concepts.md)
- **Tier-1 Style Index & Bold Spectrum Router (150 Styles)**: [references/style-matrix.md](./references/style-matrix.md)
- **Tier-2 Style Packs (15 Packs × 10 Styles)** *(read ONLY the 1 chosen pack)*: [01-commercial-luxury.md](./references/styles/01-commercial-luxury.md) · [02-lifestyle-atmospheric.md](./references/styles/02-lifestyle-atmospheric.md) · [03-eastern-global-heritage.md](./references/styles/03-eastern-global-heritage.md) · [04-fine-art-painting.md](./references/styles/04-fine-art-painting.md) · [05-printmaking-ephemera.md](./references/styles/05-printmaking-ephemera.md) · [06-cinema-photography.md](./references/styles/06-cinema-photography.md) · [07-tactile-craft-3d.md](./references/styles/07-tactile-craft-3d.md) · [08-surreal-optical-space.md](./references/styles/08-surreal-optical-space.md) · [09-retro-subculture-tech.md](./references/styles/09-retro-subculture-tech.md) · [10-illustration-pop-niche.md](./references/styles/10-illustration-pop-niche.md) · [11-unconventional-optics-media.md](./references/styles/11-unconventional-optics-media.md) · [12-cult-craft-subversion.md](./references/styles/12-cult-craft-subversion.md) · [13-oriental-luxury-craft.md](./references/styles/13-oriental-luxury-craft.md) · [14-avantgarde-graphic-print.md](./references/styles/14-avantgarde-graphic-print.md) · [15-experimental-photo-models.md](./references/styles/15-experimental-photo-models.md)
- **Pose, Camera/Spatial, Subject, Composition, Specs & Prompts**: [pose-and-staging.md](./references/pose-and-staging.md) · [camera-and-staging.md](./references/camera-and-staging.md) · [subject-playbooks.md](./references/subject-playbooks.md) · [layout-and-typography.md](./references/layout-and-typography.md) · [platform-specs.md](./references/platform-specs.md) · [prompt-engineering.md](./references/prompt-engineering.md)
