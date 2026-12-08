# Poster Composition Archetypes & Integrated AI Typography

Typography is **generated together with the artwork** inside the image model. Never treat text as a flat afterthought — specify its **composition zone, script character, material texture, lighting interaction, and exact quoted wording** so lettering looks natively crafted into the poster.

---

## 1. Ten Poster Composition Archetypes

Describe the spatial layout visually in your prompt:

1. **Magazine Cover (`magazine-cover`)**: Bold oversized masthead spanning the top edge, crisp micro-captions in top/bottom corners, hero subject centered or rising slightly in front of the masthead letters for layered editorial depth.
2. **Asymmetric Split (`asymmetric-split`)**: Hero subject occupying ~55% on left or right; clean negative-space column on the opposite side holding vertically balanced headline, subline, and minimal accent rule.
3. **Hero Bottom-Up (`hero-bottom-up`)**: Generous calm upper 35–40% sky/backdrop dedicated to crisp headline typography; hero subject rising naturally from the lower 60–65%.
4. **E-Commerce Stage (`ecom-stage`)**: Clean upper zone for bold promo headline + subtle badge; sculpted podium/pedestal center holding the hero product; tidy bottom strip for short benefit tag or price callout.
5. **Luxury Centerpiece (`luxury-centerpiece`)**: Wide calm margins framing a sculptural centered subject with subtle inner border hairline and refined small-scale centered title below or above.
6. **Oriental Scroll (`oriental-scroll`)**: Generous ink-paper negative space (`留白`) with vertical Chinese calligraphy arranged top-to-bottom on one side, anchored by a tiny vermilion seal stamp (`印章`), balancing the subject on the opposite third.
7. **Swiss Modular Grid (`swiss-grid`)**: Crisp hairline grid lines dividing flush-left heavy sans typography, numbered index markers (`01`, `02`), and cleanly framed objective photography.
8. **Cinematic Letterbox (`cinematic-poster`)**: Atmospheric widescreen/vertical film frame with smooth darkened lower third, wide-tracked cinematic title, and compact film-credit style metadata at the bottom edge.
9. **Keynote / Guest Split (`keynote-split`)**: Structured editorial information block on one side (event tag, speaker name, topic headline, date/venue), crisp studio portrait filling the opposite side.
10. **Bold Typographic Wall (`brutalist-typo`)**: Monumental tightly-stacked display typography filling 60%+ of the poster width as the primary visual architecture, with the subject tightly framed or breaking playfully across the letterforms.

---

## 2. Style-Matched Typography Material & Form Dictionary

Pair the poster's visual style with matching integrated typography descriptors:

| Aesthetic Family | Integrated Typography Prompt Descriptors |
| :--- | :--- |
| **Luxury / Editorial / French** | `refined high-contrast serif lettering, crisp editorial grotesque subtitle, subtle embossed gold-foil or clean ink-on-paper finish` |
| **Neo-Chinese / Song Ink / Dunhuang** | `expressive Chinese brush calligraphy arranged vertically, accompanied by a tiny carved vermilion red seal stamp, natural ink-on-xuan-paper texture` |
| **Cyber / Y2K / Glass / Aura** | `sleek geometric futuristic typography, subtle liquid chrome or frosted translucent glass letterforms with delicate edge highlights` |
| **HK Neon / Vaporwave / Glitch** | `retro Hong Kong glowing neon-tube Chinese lettering, warm amber and cyan tube reflections, or subtle chromatic edge glow` |
| **Papercut / Felt / Clay / 3D** | `tactile 3D lettering crafted from layered cut paper / fuzzy stitched wool felt / soft matte sculpted polymer clay casting real shadows` |
| **Riso / American Vintage / Comic** | `bold textured woodblock or screenprinted block typography with subtle halftone ink grain and weathered poster patina` |
| **Ugly-Cute / Polaroid / Doodle** | `playful wobbly hand-drawn marker lettering, casual handwritten margin notes, charming imperfect ink strokes` |
| **Swiss / Brutalist / E-Commerce** | `ultra-bold condensed geometric sans-serif headline, razor-sharp contrast, clean structured layout alignment` |

---

## 3. Chinese & Bilingual Text Accuracy Tips for Image Models

1. **Keep Text Concise & Punchy**: Image models render **1–8 Chinese characters** for a hero title (plus an optional **4–14 character** subtitle or 1 short English eyebrow) with far higher accuracy than dense paragraphs. Cut fluff aggressively.
2. **Always Quote Exact Strings**: Wrap every piece of intended on-poster text in straight quotation marks, e.g. `bold serif Chinese title "双色星眸" and delicate subtitle "秋日暖阳 · 冬日晴空"`.
3. **Reserve Clean Contrast Zones**: Explicitly state where the typography sits (`in the uncluttered upper-third negative space`, `over a smooth darkened bottom gradient`) and require high tonal contrast (`crisp ivory lettering against deep olive shadow`).
4. **Prevent Hallucinated Extra Words**: End prompts with a clean guardrail such as `Render ONLY the exact quoted text cleanly and legibly; no extra gibberish words, random letters, or fake watermarks.`
