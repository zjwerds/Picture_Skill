---
name: poster-studio
description: >-
  All-inclusive poster art-direction and prompt-engineering studio for products
  (商品海报/电商主图/促销KV), portraits and people (人物海报/嘉宾/KOL/写真/影视风),
  and general objects or scenes (潮玩/美食/文创/数码/宠物/活动宣发/社媒封面). Use
  whenever the user asks to design, generate, or refine a poster from scratch or from
  reference photos, where the model autonomously selects the optimal style from a
  50-style tiered catalog, preserves and adapts the subject visually without cutouts,
  designs style-matched integrated typography, and outputs strictly ONE high-craft
  poster by default (saving tokens) using engine-agnostic viral commercial prompts.
---

# Poster Studio

An **engine-agnostic**, prompt-centric poster design studio. The agent acts as a **Commercial Art Director**: visually recognizing any reference subject, autonomously picking the optimal style from a **50-style two-tier catalog**, injecting high-converting spatial/optical visual hooks and **style-matched integrated typography**, and producing **strictly 1 finished poster** by default.

## Core Principles

1. **Strict Single-Output Discipline (单版直出，严禁多版浪费 Token)**:
   - Default output is **STRICTLY ONE (1) poster**: select 1 best style, write 1 complete prompt, and invoke image generation **1 time** (producing 1 image).
   - **NEVER** generate 2–3 versions, drafts, or multi-style comparisons unless the user explicitly asks for multiple options (e.g., `"出3版"` / `"生成2张对比"`).
   - Keep replies concise: 2-line art direction note + final image / prompt. During visual check, accept the first output if it is solid; allow **at most 1** retry ONLY for fatal defects (garbled/wrong main title, distorted face/product, severe clipping).
2. **Autonomous Style Selection & Strict Token Hygiene**: Read **only** the Tier-1 index ([references/style-matrix.md](./references/style-matrix.md)) first, pick 1 Primary Style (optional 30% accent), then read **only** the 1 matching Tier-2 pack under `references/styles/`. **Never** load all 5 packs at once.
3. **Engine-Agnostic Prompts**: Never lock to a single backend. Write rich natural-language prompts that work across modern image models (Gemini / Nano Banana, GPT Image, Seedream / 即梦, Qwen-Image / 通义万相, Midjourney, Flux). Omit tool CLI flags (like `--ar`) unless requested.
4. **Mandatory Viral Visual Hook (拒绝平庸 AI 味)**: Every poster prompt MUST combine **at least 1 Signature Visual Hook** from [references/prompt-engineering.md](./references/prompt-engineering.md) (Typography–Subject Interweaving, Foreground `f/1.4` Bokeh Depth, Spatial Interweaving, 3D Pop-Out Miniature, Frozen Kinetic Motion, or Optical Physics & Material Tension) with strict `70/25/5` color restraint.
5. **Integrated Typography & Visual Subject Recognition**: Text is generated natively inside the poster (matching material, perspective, and lighting). For reference photos, inspect visually (`read_file`) and lock identity/details in the prompt instead of using cutouts.

---

## Workflow

### Step 1: Intake & Visual Subject Recognition
1. Classify `product` / `portrait` / `object` / `concept` and pick target aspect ratio from [references/platform-specs.md](./references/platform-specs.md) (default `3:4`).
2. If reference photo(s) exist, inspect via `read_file` to lock defining traits (product geometry, label cues, material; portrait face, eyes, hair, expression; pet markings/heterochromia).
3. Distill copy into **1 punchy Hero Title** (`2–6` Chinese chars or `1–3` English words) + optional short `Subtitle` + optional micro `Tag`. Avoid prohibited Chinese ad-law absolutes (`最/第一/唯一/国家级`).

### Step 2: Two-Stage Autonomous Style Selection
1. Read [references/style-matrix.md](./references/style-matrix.md) -> choose **1 Primary Style ID** (+ optional 30% Secondary Accent).
2. Read **ONLY** the matching pack under `references/styles/` to retrieve palette, lighting DNA, typography form, and optical keywords.

### Step 3: Craft One High-Craft Poster Prompt
Consult [references/prompt-engineering.md](./references/prompt-engineering.md) (and [references/subject-playbooks.md](./references/subject-playbooks.md) / [references/layout-and-typography.md](./references/layout-and-typography.md) as needed) to assemble **1 cohesive prompt** featuring:
- Aspect ratio + chosen aesthetic;
- Subject description (or reference-image identity lock + natural scene/lighting adaptation);
- At least **1 Viral Visual Hook** + `70/25/5` palette + real optical/lens depth;
- **Integrated Typography**: exact quoted text (`"主标题"`), lettering material/style, spatial layering or clean contrast zone, and zero-gibberish guardrail.

### Step 4: Generate 1 Output (or Deliver Prompt) & Quick Check
- **If an image model is available and the user wants a rendered poster**: invoke it **once** for **1 image**, inspect via `read_file` (subject fidelity, legible quoted text, unobstructed face/label, cohesive mood), retry at most once ONLY for fatal defects, then deliver.
- **If prompts-only is requested or no image backend is available/healthy**: deliver the single complete ready-to-use prompt clearly with chosen style and aspect ratio.

---

## Bundled References

- **Tier-1 Style Index (50 Styles)**: [references/style-matrix.md](./references/style-matrix.md)
- **Tier-2 Style Packs** *(read ONLY the chosen pack)*: [commercial-lifestyle.md](./references/styles/commercial-lifestyle.md) · [art-heritage.md](./references/styles/art-heritage.md) · [photo-cinema-retro.md](./references/styles/photo-cinema-retro.md) · [tactile-surreal-3d.md](./references/styles/tactile-surreal-3d.md) · [subculture-illustration.md](./references/styles/subculture-illustration.md)
- **Playbooks, Composition, Specs & Prompts**: [subject-playbooks.md](./references/subject-playbooks.md) · [layout-and-typography.md](./references/layout-and-typography.md) · [platform-specs.md](./references/platform-specs.md) · [prompt-engineering.md](./references/prompt-engineering.md)
