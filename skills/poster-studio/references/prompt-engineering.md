# Viral Commercial Poster Prompt Engineering

Great AI posters fail when prompts ask for generic "pretty backgrounds" that fill every pixel with noise. Build every prompt around **1 clear focal hero, 1 Signature Visual Hook, real camera/optical physics, integrated typography, and `70/25/5` color restraint**.

> **Model-Agnostic Language Rule**: Write rich Chinese prompts when crafting Chinese-heavy posters (supported natively by Seedream / 即梦, Qwen-Image / 通义万相, Nano Banana, GPT Image) or crisp English with exact quoted strings `"..."`. Never append CLI flags like `--ar` unless the user asks for Midjourney syntax — state aspect ratio naturally (e.g., `vertical 3:4 commercial poster`).

---

## Part 1: The 6 Viral Commercial Visual Hooks (爆款海报核心手法)

Always inject **at least 1** of these proven spatial/optical hooks into your prompt:

1. **Typography–Subject Interweaving & Occlusion (字体与主体前后穿插遮挡)**
   - *Why it converts*: Instantly kills the "cheap pasted text" look and creates 3D editorial depth.
   - *How to prompt*: Specify physical front/back layering — e.g., hero title letters tucked partially **behind** the model's shoulder/hair or bottle silhouette, while foreground petals, water droplets, or light beams pass **in front of** the letter strokes (`part of the giant 3D title sits physically behind the subject's shoulder while water splashes and petals interweave across the front of the strokes`).
2. **Three-Layer `f/1.4` Depth & Foreground Bokeh (前景大光圈虚化三层景深)**
   - *Why it converts*: Mimics real `85mm f/1.4` commercial studio/cinema lenses instead of flat CGI.
   - *How to prompt*: `Three-layer depth composition: soft out-of-focus foreground botanical branch/glass edge framing the corner (f/1.4 bokeh), razor-sharp hero subject in mid-ground, creamy blurred background depth.`
3. **Spatial Interweaving & Surreal Architecture (空间穿插与错位建筑)**
   - *Why it converts*: Drives "thumb-stop" scroll value on Xiaohongshu & brand feeds.
   - *How to prompt*: `Surreal spatial interweaving: translucent jade glass waves and smooth travertine stone arches slicing cleanly around the floating hero`, or `minimalist indoor plaster archway opening seamlessly onto sunlit desert dunes`.
4. **3D Pop-Out & Surreal Miniature (破框而出与微缩奇观)**
   - *Why it converts*: Delivers immediate playful/creative impact for pets, blind-box toys, food, and hero SKUs.
   - *How to prompt*: `3D pop-out visual illusion: hero bursting physically out of an inner poster frame`, or `monumental hero product standing inside a tilt-shift miniature handcrafted world with tiny props`.
5. **Frozen Kinetic Motion (高速快门动态定格)**
   - *Why it converts*: Adds tactile freshness, energy, and appetite appeal without clutter.
   - *How to prompt*: `High-speed 1/4000s shutter freezing crystal-clear water splashes / crushed ice / swirling silk / rising aromatic steam / metallic sparks mid-air around the hero`.
6. **Optical Physics & Material Tension (光学物理与材质反差)**
   - *Why it converts*: Signals high-ticket quality via believable light + restrained palette (`70%` dominant calm neutral/dark field, `25%` tonal mid-surface, `5%` focal accent).
   - *How to prompt*: `Tyndall sunlight beams cutting across Wabi-sabi micro-cement`, `wet dark slate caustics`, `subsurface scattering on frosted glass`, or contrast sleek cold glass/titanium against warm raw linen, felt, or travertine stone.

---

## Part 2: Engine-Agnostic Master Formulas

### Formula 1: Complete Poster from Scratch (Visuals + Integrated Typography)

```text
[Format & Style]: A <aspect ratio, e.g. vertical 3:4> commercial/editorial poster in <selected style>, adhering to a disciplined 70/25/5 <dominant / secondary / accent> color palette.
[Hero Subject & Material]: <detailed subject, exact tactile surface finish, pose/angle, scale cues>.
[Visual Hook & Depth Layering]: <1–2 hooks from Part 1: e.g. three-layer f/1.4 foreground bokeh / spatial interweaving glass waves / 3D pop-out frame / frozen splash>.
[Camera & Optical Physics]: Shot on <85mm f/1.4 studio prime / 35mm cinema anamorphic / macro lens>, <directional key light + crisp rim light + caustic/window shadows>, authentic textures, zero plastic smoothness.
[Integrated Typography]: Integrated natively into the <zone / behind-shoulder layer / clean negative space>, render the exact title "<HERO_TITLE>" in <style-matched lettering form & material> with crisp legibility and contrast, paired with compact subtitle "<SUBTITLE>" <and optional micro tag "<TAG>">.
[Guardrails]: Render ONLY the exact quoted text cleanly and accurately; no extra gibberish words, no fake logos, no watermarks, no deformed hands or warped objects.
```

### Formula 2: Reference-Image Subject Adaptation Poster (Recognize -> Adapt -> Typography)

```text
Using the attached reference image(s) as the hero subject:
- [Identity Lock]: Faithfully preserve the defining traits observed in the reference — <exact product silhouette, packaging label & brand mark / portrait facial structure, hairstyle & gaze / pet fur texture & exact eye colors>.
- [Scene, Hook & Lighting Adaptation]: Place the subject naturally inside <style-matched environment>, seamlessly adapting ambient reflections, edge rim light, and grounded contact shadows while applying <chosen Visual Hook: e.g. subtle f/1.4 foreground botanical bokeh / wet dark slate reflection / typography tucked behind shoulder>. Remove any borders, rounded screenshot corners, or low-res compression.
- [Composition & Typography]: Frame as a <aspect ratio> <composition archetype>, keeping the subject's <face/eyes/key label> 100% unobstructed. Render exact title "<HERO_TITLE>" in <style-matched typography & material> cleanly in the <zone>, with optional concise subtitle "<SUBTITLE>".
- [Guardrails]: Natural skin/material physics. Render ONLY the exact quoted text legibly; no extra random characters or watermarks.
```

### Formula 3: Pure-Visual / Textless Key Art (Only When User Asks for No Text)

```text
A <aspect ratio> textless commercial key visual in <selected style>. <Hero subject + tactile materials>, <Visual Hook + three-layer optical depth + lens & lighting physics>, disciplined 70/25/5 color palette. Pure visual artwork only — NO text, NO letters, NO numbers, NO logos, NO watermarks.
```

---

## Part 3: 8 High-Converting Viral Prompt Benchmarks (实战爆款标杆范例)

Use these as quality-bar references when crafting prompts for similar requests (adapt subject, copy, and style dynamically):

1. **高奢美妆/香水（字体穿插 + 水花景深大片）**：
   `竖版3:4高定商业广告大片，85mm f/1.4大光圈浅景深。画面黄金分割位放置一瓶晶莹磨砂琥珀玻璃精华瓶，1/4000s高速快门定格清透水花与白色茉莉花瓣在瓶身周围悬浮飞溅。背景为深邃墨绿暗调光斑（70%深墨绿、25%琥珀玻璃质感、5%鎏金高光）。画面上中部排布立体烫金衬线中文大标题“东方寻香”，部分飞溅水珠与花瓣自然穿插遮挡在字体笔画前方与后方，形成强三维空间遮挡感，下方小字“植萃冷萃精华”。电影级侧逆轮廓光，玻璃次表面散射真实通透，仅渲染引号内清晰无误的文字，无多余乱码水印。`
2. **侘寂松弛感产品（微水泥 + 丁达尔光束 + 窗影）**：
   `竖版3:4松弛感侘寂风商业摄影海报。细腻米白微水泥背景墙面（70%燕麦微水泥、25%暖灰石材台面、5%琥珀点缀），午后自然斜阳穿过木质百叶窗投下优雅光影与微尘丁达尔光束。天然粗糙洞石底座上摆放极简磨砂陶瓷护肤瓶，旁侧点缀一枝自然枯枝。画面左上角大面积干净留白，原生排版纤细高级黑衬线中文标题“肌底呼吸”及英文小字“QUIET RITUAL”，文字呈现压印纸张般的温和低对比高级感。`
3. **3C 数码 / AI 硬件（单点透视 + 激光穿透立体字）**：
   `16:9未来科技感商业主视觉海报。超广角单点强透视空间，深空钛黑极简暗调摄影棚，一款哑光拉丝钛金属AI智能音频设备悬浮于纵深光轨网格上方，冷青与霓虹紫精准边缘轮廓光勾勒金属倒角。上方悬浮巨型液态银白3D立体标题“智算未来”，下方小字“PRO AUDIO 2026”，一束细锐青色激光从设备折射穿过文字笔画缝隙，前景点缀轻微虚化光尘粒子。画面锐利干净，无杂乱HUD堆砌。`
4. **时尚杂志人物封面（人物肩发遮挡 3D 刊头大字）**：
   `A vertical 3:4 high-fashion magazine cover poster. Medium-format 85mm studio portrait of a poised model with natural skin pores, subtle rim light separating hair and shoulders against a desaturated warm stone backdrop. Massive bold ivory serif masthead "LUMIÈRE" spans the upper frame behind the crown of the model's head and hair for authentic physical depth occlusion, paired with crisp Chinese title "秋日序曲" cleanly placed in the uncluttered lower-left corner without touching the face. Minimalist 70/25/5 palette, glossy editorial print grain, render ONLY the quoted text.`
5. **王家卫港风 / 电影感人物（百叶窗霓虹 + 35mm 颗粒情绪大片）**：
   `竖版3:4 90年代港风电影感人物叙事海报。35mm胶片颗粒与变形宽银幕柔和虚化，暗调青绿与暖红霓虹交织的光影透过百叶窗斜洒在人物侧脸，保留真实皮肤质感与发丝轮廓光，眼神极具故事感并望向画面留白处。底部暗部留白区域排版怀旧港风细长衬线中文标题“夜色微澜”及极简电影演职表小字“2026 ARCHIVE”，克制留白，绝不遮挡面部五官。`
6. **萌宠 / 潮玩破框微缩（3D 破框而出 + 微观奇幻世界）**：
   `竖版3:4立体破框创意海报。画面内嵌一层极简奶油白相框，一只毛发蓬松、极具神采的萌宠/哑光搪胶潮玩正探出半个身子“破框而出”，爪子与身形真实跨越边界产生投影景深；相框内部是一座移轴微缩奇幻小花园/云朵微缩城市，柔和棚拍暖光照明，毛发纤维与材质触感极其逼真。上方干净天空留白处呈现可爱圆润3D膨胀质感中文标题“奇遇日常”，仅渲染准确标题，无杂字。`
7. **垂涎美食 / 饮品（冰花水雾飞溅 + 暗调暖金逆光微距）**：
   `竖版3:4高级美食商业特写海报，微距大光圈镜头。暗调深焙岩板桌面，一杯满载碎冰与冷萃咖啡/鲜果茶的透明玻璃杯置于视觉重心，1/4000s定格晶莹冰块、水珠飞溅与细腻冷雾缭绕，暖金色逆光打亮液体琥珀通透感与杯壁凝露。顶部干净暗调虚化区排布食欲感烫金粗衬线中文“一口入夏”与微标“现萃原叶”，70%暗调岩板衬托主体高亮食欲感，绝不出现冷蓝暗沉光。`
8. **国潮节庆礼盒（前景桂花虚化 + 宣纸烫金毛笔字穿插）**：
   `竖版3:4东方美学国潮商业海报。青瓷釉色与温润宣纸底纹背景，70%青灰雅致底色搭配25%暖木漆器礼盒与5%朱砂红点缀。礼盒置于中景石案之上，前景边缘虚化一枝微距桂花枝条形成f/1.4大光圈遮挡景深。右侧竖排飘逸毛笔书法标题“月满清秋”，辅以一枚微缩朱砂篆刻印章“秋”，桂花枝影轻微与书画边缘交错呼应，柔和暖灯聚光凸显东方诗意与高级克制感。`
