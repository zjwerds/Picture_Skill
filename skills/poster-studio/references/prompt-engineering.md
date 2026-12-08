# Pure-Prose Poster Prompt Engineering

Image models fail when prompts leak structured meta-labels (`[Format]`, `70/25/5`, `Identity Lock`, `worm-eye-monumental`), overload the scene with 4 competing gimmicks, leave spatial position vague (`"in the center"`), or end in pink-elephant negative lists (`no gibberish, no deformed hands`). Write every prompt as **one natural, physically vivid paragraph** with exact lens, camera angle, 3-layer spatial coordinates, pose, and typography.

---

## Part 1: The 5 Iron Laws of High-Craft Prompts

1. **Zero Jargon Leakage**: Never put bracket headers (`[Format & Style]:`), internal IDs (`surface-breach-linkage`, `worm-eye-monumental`), ratio shorthand (`70/25/5`), or meta tags (`Visual Hook`, `Guardrails`) into the prompt sent to the image model. Translate every choice into visible textures, colors, camera elevation, focal length, and shadows.
2. **1+1+1 Purity (Stop Concept Overload)**: Combine **1** Creative Concept + **1** Medium/Style + **1** Alive Pose + **1** Hero Title (plus at most 1 short optional subtitle). Never pile extra competing gimmicks onto an already strong concept.
3. **Positive Physical Specificity (No Pink-Elephant Negatives)**: Never append `"no gibberish, no watermarks, no deformed hands, no warped objects"`. State positive craft: `clean full-bleed edge-to-edge print`, `sharp legible lettering reading exclusively "..."`, `natural proportions`.
4. **Cinematic Camera, Lens & 3-Layer Spatial Coordinates (`camera-and-staging.md`)**: Every prompt must specify **where the camera sits** (`low worm's-eye angle`, `90-degree overhead flatlay`, `18-degree Dutch tilt`, `peeping through an arch`), **what optics shape space** (`14mm ultra-wide`, `85mm f/1.4 shallow bokeh`, `200mm telephoto compression`, `split diopter`), and **where foreground, hero, and background sit relative to the typography**.
5. **Fluent Visual Prose (90–160 English words or 120–220 Chinese chars)**: Open with **Aspect Ratio, Camera Angle, Lens & Medium**, flow into **Spatial Concept & 3-Layer Positional Placement**, then **Subject Identity & Alive Pose**, then **Light Direction & Contact Shadows**, and close with **Integrated Typography & Exact Quoted Copy**. Write fluent Chinese prose for Chinese-headline posters (or clean English prose with exact quoted `"..."`); never append CLI flags (`--ar`, `--v`) unless requested.

---

## Part 2: Fluent Prose Blueprints (Zero Brackets)

### Blueprint A: Poster from Scratch
> Shot from `<camera angle and focal length in plain words>`, a `<aspect ratio>` `<medium and aesthetic style>` poster dominated by `<primary calm/dark backdrop color>` with `<secondary material>` and a restrained `<single focal accent color>`. Built around `<spatial/conceptual scene with explicit foreground/midground/background coordinates>`, `<hero subject with tactile finish>` sits `<positional placement and gaze direction>` in `<one expressive alive pose>`, illuminated by `<key light direction, rim light, and grounded contact shadows>`. Integrated naturally in `<exact placement zone and lettering material/form>`, crisp legible typography reads exclusively `"<HERO_TITLE>"` `<optional: paired with subtle smaller "<SUBTITLE>">`, leaving generous breathing room around the clean full-bleed composition.

### Blueprint B: Reference-Image Subject Adaptation
> Using the attached reference image as the hero subject, faithfully preserve `<exact observable identity traits: silhouette, label graphics, facial features, fur markings, exact eye colors>` while cleanly removing any original borders or low-resolution artifacts and re-staging the posture into `<one lively dynamic pose with natural vitality>`. Captured from `<exact camera elevation and lens focal length>`, place the subject `<explicit positional placement in frame>` inside `<physical spatial concept + matching medium environment with foreground/background spatial relationship>`, seamlessly adapting ambient reflections, edge rim light, and real contact shadows across surfaces while keeping `<face, eyes, and key brand label>` completely clear. In `<uncluttered contrast zone>`, render sharp style-matched lettering reading exclusively `"<HERO_TITLE>"` `<optional subtle subtitle>` as a native part of the artwork.

### Blueprint C: Textless Key Visual (Only When User Asks for No Text)
> Shot from `<camera angle and focal length>`, a `<aspect ratio>` purely visual `<medium and style>` artwork executing `<spatial/conceptual scene with clear 3-layer depth>`. `<Hero subject + alive pose + positional placement + tactile materials>`, lit by `<clear directional light and optical/medium depth>` with a disciplined dominant backdrop and single accent color, composed cleanly edge-to-edge with pure imagery and clean surfaces free of any lettering.

---

## Part 3: 10 Pure-Prose Gold-Standard Benchmarks

1. **撕纸破洞内外联动 × 复古号外（参考图异瞳白猫）**：
   `基于参考图中的长毛异瞳白猫，严格保留它蓬松纯白的毛发、精致粉鼻以及左眼琥珀金、右眼晴空冰蓝的特征，去除原图黑边与模糊感。竖版3:4平视微距创意海报，50mm标准定焦自然透视。外层是一张带着真实印刷网点与米黄纸纤维的复古英文报刊头版，正中央偏下位置被物理撕开一个不规则破洞，粗糙的锯齿纸边向外层报面投下真实立体阴影。破洞内部是一片阳光明媚的莫奈感夏日野花草甸，这只白猫正带着18度好奇歪头从破洞中探出身子，一只毛绒前爪真实扒出撕裂纸边并投下投影，眼神灵动透亮。报纸上方大面积干净留白区印着清晰锐利的黑色复古粗衬线中文大标题“双色星眸”，整张构图仅保留这一句标题，报刊质感真实克制。`
2. **高奢香氛 × 字体前后穿插与水花定格**：
   `竖版3:4高定商业摄影海报，微低机位15度略仰拍，85mm f/1.4大光圈浅景深。深邃墨绿暗调背景中，一瓶磨砂琥珀玻璃香水瓶位于画幅偏右三分之一处以25度斜角优雅悬浮，1/4000s高速快门定格一圈晶莹清透的水花与两片白色茉莉花瓣在瓶身周围飞溅。中上部排布立体烫金衬线中文大标题“东方寻香”，部分飞溅水珠自然穿过文字笔画前方与后方形成真实三维遮挡，下方一行克制小字“植萃冷萃精华”。电影级侧逆轮廓光打亮玻璃通透感与液体金光，画面干净高级，仅渲染引号内清晰文字。`
3. **侘寂微水泥产品 × 第一人称手部入镜与丁达尔光束**：
   `竖版3:4松弛感侘寂风商业摄影海报，35mm人文视角微俯拍。细腻燕麦米白微水泥墙面与粗糙洞石台面构成沉静背景，午后斜阳穿过木质百叶窗投下斜向窗影与柔和丁达尔光束。画幅右下角一只修长自然的人手从边缘优雅伸入，轻轻拿起放在中景洞石上的磨砂陶瓷精华瓶，前景左下角带过一枝虚化枯枝引导视线。左上角大面积干净留白处压印纤细高级黑衬线中文标题“肌底呼吸”及小字“QUIET RITUAL”，整体光线通透真实。`
4. **时尚杂志人物封面 × 回眸扬发与刊头景深遮挡**：
   `A vertical 3:4 high-fashion magazine cover photograph shot slightly below eye level on an 85mm f/1.4 medium-format lens. Anchored slightly right of center against a warm limestone studio backdrop, a poised model turns gracefully in a candid over-the-shoulder pose looking left toward open negative space as a soft breeze lifts stray hair strands, showing natural skin texture, sparkling eye catchlights, and crisp rim lighting along her shoulder. Spanning the upper edge, an oversized bold ivory serif masthead reading exclusively "LUMIÈRE" sits physically behind the crown of her hair and ear for authentic layered depth, while a clean small Chinese title reading "秋日序曲" anchors the uncluttered lower-left corner well clear of her face.`
5. **透明吸塑玩具吊卡 Starter Pack × 萌宠与配件**：
   `A vertical 3:4 straight-on studio product photograph shot with a 50mm distortion-free lens of a collectible blister-pack action figure toy card. Mounted on a crisp matte cream-and-vermilion printed cardboard backing with a die-cut hang hole at the top, a clear thermoformed glossy plastic blister shell seals the hero white odd-eyed cat (preserving its exact amber-left and blue-right eyes in a lively upright sitting pose with one raised paw) inside the left main compartment, alongside three neatly aligned miniature pockets on the right holding a tiny silver bell, a fish toy, and a yellow beanie. Printed crisply across the top cardboard header is bold retro sans typography reading exclusively "白猫限定版" and small tag "SERIES 01", lit by clean softbox specular highlights across the clear plastic edges.`
6. **凌晨门铃 CCTV 鱼眼夜视 × 极近贴镜嗅探**：
   `A vertical 3:4 8mm 180-degree ultra-wide fisheye doorbell security camera night-vision frame mounted at porch eye level. Shot in atmospheric infrared greenish-monochrome low-light grain on a quiet suburban porch at night with curved walls receding behind, a curious fluffy odd-eyed cat leans right up to the curved glass lens in a playful nose-boop closeup filling the lower-center foreground, its whiskers razor-sharp and faint amber-versus-blue eye glint visible under subtle porch ambient light, one paw pressed gently against the glass edge. Crisp green monospace camera OSD text in the top-left corner reads exclusively "REC ● 02:14" and bold crisp stencil lettering in the upper-right margin reads "深夜访客".`
7. **影子剧场移形换影 × 极简石墙**：
   `竖版3:4极简超现实摄影海报，略低机位35mm广角留白构图。大面积温暖浅灰石灰石墙面与地面占据七成视觉空间，午后低角度强斜阳从左下方射入。画幅偏左下角一只小巧优雅的纯白长毛猫正端坐回眸，眼神清澈；而它在右上方广阔石墙上投射出的修长巨大黑色影子，却化作一头昂首咆哮的威风雄狮剪影，狮影边缘透出微弱暖金轮廓光。左上方高光留白处排版克制优雅的深墨色衬线中文标题“心有猛虎”，构图极度干净有力。`
8. **复古宫廷裱花奶油蛋糕 × 90° 上帝视角微距**：
   `A vertical 3:4 strict 90-degree overhead bird's-eye macro photograph of an ornate pastel pistachio-and-blush vintage Lambeth buttercream cake sitting squarely on a linen-draped table in warm morning window light, shot on a 100mm macro lens. Intricate piped frosting ruffles, pearl sugar sprinkles, and glossy maraschino cherries frame a smooth cream-frosted center where an adorable cat portrait is artfully piped and sculpted in textured buttercream relief, flanked across the upper frosting curve by crisp 3D glossy white icing letters piped directly onto the cake reading exclusively "甜度超标", rich tactile pastry realism and soft appetizing shadows.`
9. **虫视仰拍 + 200mm 长焦压缩 × 螺钿黑漆流光大片**：
   `竖版3:4极低虫视仰拍结合200mm长焦空间压缩质感商业海报。极暗镜面黑漆器底面之上，一件精巧的磨砂黑曜石香氛瓶矗立于前景下三分之一处显得如纪念碑般挺拔，瓶身与下方漆面嵌有细腻的传统东方螺钿贝母碎光，在斜掠冷光下闪烁出幽蓝与绯红的贝母光泽。背后长焦拉近一轮巨大低垂的暖金满月虚化贴靠在黑漆天幕后方形成强烈空间压迫感，上方广阔深黑留白处排布纤细莹润的贝母白衬线中文标题“月下螺钿”，仅渲染引号内清晰文字。`
10. **90° 平铺拆解 Knolling + 柯达红外胶片印样**：
    `A vertical 3:4 strict 90-degree top-down bird's-eye studio photograph of an authentic 35mm darkroom film contact sheet resting flat beside three precision-aligned vintage rangefinder lenses and an orange grease pencil in clean knolling geometry on a matte charcoal desk, shot on a 50mm lens in crisp even overhead light. Inside the contact sheet grid, sequential surreal frames shot on Kodak Aerochrome infrared film glow with vivid crimson-pink foliage against deep cyan skies, with one central hero portrait circled boldly in red grease-pencil. Crisp white archival stencil lettering along the bottom dark border reads exclusively "红外档案 09".`
