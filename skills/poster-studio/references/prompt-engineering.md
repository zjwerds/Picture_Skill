# Engine-Agnostic Poster Prompt Formulas

Build every prompt as rich, clear art direction rather than vague buzzwords. These formulas work across modern image generation and editing models (Gemini / Nano Banana, GPT Image, Seedream / 即梦, Qwen-Image / 通义万相, Midjourney, Flux, etc.).

> **Model-Agnostic Note**: Write in clear descriptive sentences. Wrap exact on-poster text in quotation marks (`"..."`). Do **not** append tool-specific CLI flags like `--ar 3:4` or `--v 6` unless the user explicitly asks for Midjourney syntax — instead, state the aspect ratio naturally (e.g., `vertical 3:4 poster composition`) and pass any tool parameter separately if invoking an API/tool.

---

## Formula 1: Complete Poster from Scratch (Visuals + Integrated Typography)

```text
[Poster Genre & Ratio]: A <vertical 3:4 / 9:16 / 1:1 / 16:9> commercial/editorial poster in <selected style name + mood>.
[Hero Subject & Action]: <detailed subject description, tactile material finish, pose/angle, scale cues>.
[Environment & Props]: <minimal curated setting, surface textures, atmospheric depth>.
[Composition & Lighting]: <composition archetype from layout-and-typography.md>, <lighting direction, rim light, shadow character>, leaving uncluttered negative space in the <top third / left side / bottom third> for typography.
[Integrated Typography]: Integrated directly into the poster design in the <zone>, render the exact title "<HERO_TITLE>" in <style-matched lettering form & material, e.g., refined embossed gold serif / brushed xuan ink calligraphy / bold condensed grotesque> with strong contrast against the backdrop, paired with smaller clean subtitle "<SUBTITLE>" <and optional compact tag "<TAG>">.
[Finish & Guardrails]: Authentic tactile finish, natural skin/material physics, sharp focus on the hero. Render ONLY the exact quoted text cleanly and legibly; no extra gibberish words, no watermarks, no deformed hands or warped objects.
```

---

## Formula 2: Reference-Image Subject Adaptation Poster (Recognize -> Adapt -> Typography)

Use whenever the user supplies product, portrait, pet, or object reference photo(s). **Never** assume a raw cutout — instruct the model to recognize the subject visually and adapt lighting/environment seamlessly.

```text
Using the attached reference image(s) as the hero subject:
- [Subject Identity Lock]: Faithfully recognize and preserve the subject's defining traits from the reference — <explicitly list what you observed via read_file: e.g., exact bottle shape and label graphics / person's facial features and hairstyle / cat's snow-white long fur, pink nose, left amber eye and right sky-blue eye>.
- [Natural Scene & Lighting Adaptation]: Place the subject naturally inside <new scene/stage matching chosen style>, seamlessly adapting ambient reflections, rim lighting, and grounded contact shadows so the subject belongs organically in the scene. Remove any screenshot borders, rounded corners, or compression artifacts; render crisp full-bleed photographic/artistic detail.
- [Composition & Negative Space]: Frame as a <aspect ratio> <composition archetype>, keeping the subject's <face/eyes/key label> completely unobstructed and reserving clean negative space in the <zone> for poster text.
- [Integrated Typography]: Render the exact title "<HERO_TITLE>" in <style-matched typography form, material, and color> cleanly within the <zone>, accompanied by subtle subtitle "<SUBTITLE>" in <secondary zone>.
- [Guardrails]: Maintain natural skin/material texture and accurate subject proportions. Render ONLY the exact quoted text legibly; no extra random text, no fake logos, no watermarks.
```

---

## Formula 3: Pure-Visual / Textless Poster Key Art

Use only when the user explicitly requests a textless background or pure visual artwork without lettering.

```text
[Visual Genre & Ratio]: A <aspect ratio> textless key visual in <selected style>.
[Subject & Scene]: <subject + environmental storytelling + tactile materials>.
[Lighting & Craft]: <lighting setup, camera/medium texture, rich depth and color harmony>.
[Constraints]: Pure visual artwork only — NO text, NO letters, NO numbers, NO logos, NO watermarks anywhere in the image.
```
