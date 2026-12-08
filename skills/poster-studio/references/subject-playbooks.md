# Subject Recognition & Adaptation Playbooks

When reference photos are supplied, **visually inspect them first** (`read_file`) instead of cutting them out mechanically. Describe defining traits accurately so the image model preserves identity while naturally adapting pose, lighting, shadows, and environment.

---

## 1. Product Posters (`product` — 商品 / 电商 / 实物)

### Visual Recognition & Identity Preservation
- Inspect the product photo and explicitly anchor:
  1. **Silhouette & Proportions**: bottle neck, cap shape, shoe sole profile, device chamfered edges.
  2. **Packaging & Label Cues**: primary brand name, label geometry, material finish (frosted glass, brushed aluminum, matte ceramic, woven fabric).
  3. **Dynamic Staging**: Unless a rigid catalog front view is required, upgrade static flat product shots using [pose-and-staging.md](./pose-and-staging.md) (`diagonal-levitation`, `pour-and-splash`, `hand-in-frame-reach`, `unboxing-reveal`, or `wind-ribbon-embrace`).

### Lighting Prompts by Material
| Material | Lighting Strategy | Prompt Descriptor |
| :--- | :--- | :--- |
| **Glass / Perfume / Serum** | Backlit translucency + sharp vertical specular strip + caustic shadow | `backlit translucent glass, crisp vertical softbox reflection, delicate amber/clear liquid caustics on stone surface` |
| **Matte Cosmetics / Plastics** | Large diffused overhead softbox + subtle rim highlight | `smooth diffused studio softbox, gentle edge rim light, velvety matte finish` |
| **Metal / Electronics / Watches** | Dark studio negative fill carving crisp metallic gradients | `precision anodized metal reflections, crisp specular edge highlight, dark studio depth` |
| **Apparel / Fabrics** | Directional side raking light revealing weave and natural drape | `directional side key light revealing fabric weave, tactile stitching, and natural drape` |
| **Food / Beverages** | Warm 3/4 backlight + appetizing steam or condensation droplets | `warm golden backlight, glistening surface texture, delicate condensation droplets and subtle rising steam` |

### Chinese Ad-Law Safe Copy
- Never auto-invent prohibited absolute claims (`最...`, `第一`, `唯一`, `国家级`, `顶级`, `100%有效`, `根治`). Use compliant alternatives (`人气推荐`, `匠心甄选`, `限时礼遇`, `质感之选`).

---

## 2. Portrait Posters (`portrait` — 人物 / 模特 / 嘉宾 / IP)

### Visual Recognition & Identity Preservation
- Inspect the portrait reference carefully and lock:
  - Facial structure, eye shape/color, brow character, hairstyle, expression mood, and signature wardrobe/accessories.
- **Pose Upgrade**: Never freeze a reference selfie into a stiff passport stare — re-stage via [pose-and-staging.md](./pose-and-staging.md) (`over-shoulder-turn`, `candid-mid-stride`, `lean-on-type`, `hand-gesture-framing`, `dynamic-hair-wind`).
- **Natural Skin & Texture**: Explicitly prevent plastic AI smoothing with `natural skin pores, realistic skin tone transitions, crisp eyelash and individual hair strand detail`.
- **Rim Light Separation**: Always add subtle edge/hair separation (`soft rim light separating hair and shoulders cleanly from the background`).

### Gaze & Face Safe-Zone Rules
- **Gaze Alignment**: Place poster negative space and headline typography in the direction the subject is looking or facing, leaving breathing room ahead of the gaze.
- **Zero Face Occlusion**: Never place generated titles, badges, or graphic overlays across the subject's eyes, nose, or mouth. (In editorial magazine covers, the top masthead may sit cleanly *behind* the very crown of the head for depth.)
- **Natural Framing**: Avoid awkward crops through joints (neck, wrists, knees); prefer clean chest-up, waist-up, or full-body framing with generous headroom.

---

## 3. General Objects, Pets & Still Life (`object` — 潮玩 / 宠物 / 文创 / 数码 / 静物)

### Visual Recognition & Living Energy
- **Distinctive Traits**: For pets or collectibles, visually capture unique markings (e.g., exact heterochromia eye colors — left eye amber gold, right eye sky blue — coat fluffiness, ear shape, or toy paint finish) and lock them explicitly in the prompt.
- **Alive Animal Posing**: Animals MUST feel alive, never stuffed or static — choose a vivid pose from [pose-and-staging.md](./pose-and-staging.md) (`curious-head-tilt`, `paw-over-frame`, `peek-behind-type`, `paw-batting-prop`, `regal-lounge-glance`, `mid-leap-freeze`, `tail-wrap-letter`).
- **Scale Realism & Atmosphere**: Small objects need believable scale anchors (pebbles, book edges, moss, linen folds) unless framed as `surreal-miniature`, enriched with subtle atmospheric life (sunbeams, dust motes, mist, dappled leaf shadows).

---

## 4. Concept & Multi-Subject Posters (`concept` — 活动 / 主题 / 多元素)

- **One Visual Hero**: Give the poster **1 dominant focal subject** (~50–65% visual weight); keep secondary props or motifs smaller and harmonized in color temperature.
- **Unified Light & Color Grade**: Specify a single coherent light direction and shared film/color grade across all elements and typography so everything feels born inside the same frame.
