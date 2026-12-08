# Viral Commercial Poster Prompt Engineering

Great AI posters combine **1 Creative Concept Engine (`creative-concepts.md`) + 1 Distinct Medium/Style (`style-matrix.md`) + 1 Alive Pose (`pose-and-staging.md`) + Real Optics/Medium Physics + Integrated Typography + `70/25/5` color restraint**.

> **Model-Agnostic Language Rule**: Write rich Chinese prompts when crafting Chinese-heavy posters (supported natively by Seedream / 即梦, Qwen-Image / 通义万相, Nano Banana, GPT Image) or crisp English with exact quoted strings `"..."`. Never append CLI flags like `--ar` unless the user asks for Midjourney syntax — state aspect ratio naturally (e.g., `vertical 3:4 poster`).

---

## Part 1: The 6 Viral Commercial Visual Hooks (爆款执行手法)

Combine your chosen **Creative Concept** with at least 1 optical/spatial craft hook below:

1. **Typography–Subject Interweaving & Occlusion (字体与主体前后穿插遮挡)**: Hero letters sit physically behind the subject's shoulder/hair/silhouette while petals, droplets, paws, or light beams pass in front of strokes.
2. **Three-Layer `f/1.4` Depth & Foreground Bokeh (前景大光圈虚化三层景深)**: Soft out-of-focus foreground branch/glass edge (`f/1.4` bokeh) + razor-sharp mid-ground hero + creamy blurred background.
3. **Spatial Interweaving & Surreal Architecture (空间穿插与错位建筑)**: Translucent jade glass waves or travertine arches slicing around the hero, or an indoor archway opening onto sunlit dunes/sea.
4. **3D Pop-Out & Physical Breach (破框/破洞与立体联动)**: Subject reaching physically across torn paper edges, glass panes, or inner borders casting real 3D shadows.
5. **Frozen Kinetic Motion (高速快门动态定格)**: `1/4000s` shutter freezing water splashes, crushed ice, swirling silk, mid-leap fur, or aromatic steam mid-air.
6. **Optical Physics & Material Tension (光学物理与材质反差)**: Tyndall sunlight beams on micro-cement, wet slate caustics, subsurface scattering, or cold glass/metal vs warm wool/paper under strict `70/25/5` restraint.

---

## Part 2: Engine-Agnostic Master Formulas

### Formula 1: Complete Poster from Scratch (Concept + Style + Alive Pose + Typography)

```text
[Format & Style]: A <aspect ratio, e.g. vertical 3:4> poster in <selected style/medium>, adhering to a disciplined 70/25/5 <dominant / secondary / accent> color palette.
[Creative Concept / Spatial Mechanic]: Built around the <chosen Concept ID from creative-concepts.md> visual mechanism — <exact spatial/metaphorical structure: e.g. outer monochrome broadsheet torn open in the center to reveal a vibrant world / cast shadow transforming into a hidden alter-ego / giant glass letter container>.
[Hero Subject & Dynamic Pose]: <detailed subject, tactile surface finish>, captured in an expressive <selected pose from pose-and-staging.md: e.g. curious 18° head tilt / paw reaching across the torn edge / over-shoulder turn> with lively eyes and natural vitality.
[Optics / Medium Physics & Depth]: <Shot on 85mm f/1.4 / 35mm cinema / authentic linocut ink-on-paper / tactile felt macro>, <key light + crisp rim light + real shadows>.
[Integrated Typography]: Integrated natively into the <zone / artifact masthead / glass surface / clean negative space>, render ONLY the exact title "<HERO_TITLE>" in <style-matched lettering form & material> with crisp legibility, paired with compact subtitle "<SUBTITLE>".
[Guardrails]: Render ONLY the exact quoted text cleanly and accurately; no extra gibberish words, no fake logos, no watermarks, no deformed limbs or warped objects.
```

### Formula 2: Reference-Image Subject Adaptation Poster (Identity Lock ≠ Frozen Statue)

```text
Using the attached reference image(s) as the hero subject:
- [Identity Lock]: Faithfully preserve the defining traits observed in the reference — <exact product silhouette, packaging label & brand mark / portrait facial structure, hairstyle / pet fur texture & exact eye colors>.
- [Dynamic Pose Upgrade & Vitality]: Keep identity 100% faithful while re-staging the posture into <selected pose from pose-and-staging.md: e.g. curious 15° head tilt with one paw resting over a torn paper breach / over-shoulder turn / 25° diagonal levitation>, giving sparkling lively eyes and organic energy instead of a stiff static stare.
- [Creative Concept & Scene Adaptation]: Embed the subject into the <chosen Concept ID from creative-concepts.md> architecture inside <style-matched environment>, seamlessly adapting ambient reflections, edge rim light, and grounded shadows across boundaries. Remove any screenshot borders, rounded corners, or compression artifacts.
- [Composition & Typography]: Frame as a <aspect ratio> poster keeping the subject's <face/eyes/key label> 100% unobstructed. Render exact title "<HERO_TITLE>" in <style-matched typography & material> cleanly in the <zone>, with optional concise subtitle "<SUBTITLE>".
- [Guardrails]: Natural skin/fur/material physics. Render ONLY the exact quoted text legibly; no extra random characters or watermarks.
```

### Formula 3: Pure-Visual / Textless Key Art (Only When User Asks for No Text)

```text
A <aspect ratio> textless key visual in <selected style/medium>, executing the <chosen Concept ID> spatial metaphor. <Hero subject + alive dynamic pose + tactile materials>, <three-layer optical/medium depth>, disciplined 70/25/5 color palette. Pure visual artwork only — NO text, NO letters, NO numbers, NO logos, NO watermarks.
```

---

## Part 3: 10 High-Converting Viral Prompt Benchmarks (实战爆款标杆范例)

1. **高奢美妆/香水（斜角悬浮 + 字体穿插 + 水花景深）**：
   `竖版3:4高定商业广告大片，85mm f/1.4大光圈浅景深。画面黄金分割位斜角悬浮（25度动态倾角）一瓶晶莹磨砂琥珀玻璃精华瓶，1/4000s高速快门定格清透水花与白色茉莉花瓣在瓶身周围悬浮飞溅。背景为深邃墨绿暗调光斑（70%深墨绿、25%琥珀玻璃质感、5%鎏金高光）。画面上中部排布立体烫金衬线中文大标题“东方寻香”，部分飞溅水珠与花瓣自然穿插遮挡在字体笔画前方与后方，形成强三维空间遮挡感，下方小字“植萃冷萃精华”。电影级侧逆轮廓光，仅渲染引号内清晰文字，无多余乱码水印。`
2. **侘寂松弛感产品（手部入镜互动 + 微水泥 + 丁达尔光束）**：
   `竖版3:4松弛感侘寂风商业摄影海报。细腻米白微水泥背景墙面（70%燕麦微水泥、25%暖灰石材台面、5%琥珀点缀），午后斜阳穿过百叶窗投下丁达尔光束。一只自然修长的人手正从侧方轻轻拿起洞石底座上的磨砂陶瓷护肤瓶，赋予鲜活使用感，旁侧点缀一枝枯枝。左上角大面积留白处原生排版纤细高级黑衬线中文标题“肌底呼吸”及英文小字“QUIET RITUAL”，呈纸张压印般温和高级感。`
3. **3C 数码 / AI 硬件（单点透视 + 剖面结构 + 激光穿透立体字）**：
   `16:9未来科技感商业主视觉海报。超广角单点强透视空间，深空钛黑极简摄影棚，哑光拉丝钛金属AI智能音频设备以30度锐利仰角悬浮于纵深光轨网格上方，冷青与霓虹紫边缘轮廓光勾勒倒角。上方悬浮巨型液态银白3D立体标题“智算未来”，下方小字“PRO AUDIO 2026”，一束细锐青色激光从设备折射穿过文字笔画缝隙，前景点缀轻微虚化光尘粒子。画面锐利干净，无杂乱HUD堆砌。`
4. **时尚杂志人物封面（回眸甩发动态 + 人物遮挡刊头大字）**：
   `A vertical 3:4 high-fashion magazine cover poster. Medium-format 85mm studio portrait of a poised model in a candid over-the-shoulder turn, gentle studio breeze lifting stray hair strands, natural skin pores, and sparkling gaze toward the camera against a warm stone backdrop. Massive bold ivory serif masthead "LUMIÈRE" spans the upper frame behind the crown of her head and hair for physical depth occlusion, paired with crisp Chinese title "秋日序曲" cleanly placed in the uncluttered lower-left corner without touching the face. 70/25/5 palette, glossy editorial print grain, render ONLY the quoted text.`
5. **王家卫港风 / 电影感人物（趴桌回眸情绪 + 百叶窗霓虹）**：
   `竖版3:4 90年代港风电影感人物叙事海报。35mm胶片颗粒与变形宽银幕柔和虚化，人物慵懒倚坐窗边微侧回眸、发丝自然散落，暗调青绿与暖红霓虹透过百叶窗斜洒在侧脸，眼神极具故事感望向画面留白处。底部暗部留白区域排版怀旧港风细长衬线中文标题“夜色微澜”及极简演职表小字“2026 ARCHIVE”，克制留白，绝不遮挡面部五官。`
6. **萌宠 / 潮玩破框微缩（歪头杀 + 爪子扒框 + 3D 破框而出）**：
   `竖版3:4立体破框创意海报。画面内嵌一层极简奶油白相框，一只毛发蓬松、神采奕奕的猫咪正做出18度好奇歪头杀，一只前爪调皮地“破框而出”轻搭在相框底部边缘并投下真实投影，眼神灵动有神；相框内部是移轴微缩奇幻森林小花园，柔和暖光勾勒毛发飞丝。上方干净天空留白处呈现可爱圆润3D膨胀质感中文标题“奇遇日常”，仅渲染准确标题，无杂字。`
7. **垂涎美食 / 饮品（倾倒飞溅互动 + 暗调暖金逆光微距）**：
   `竖版3:4高级美食商业特写海报，微距大光圈镜头。暗调深焙岩板桌面，一只人手正将琥珀冷萃液缓缓倾倒入满载碎冰的透明玻璃杯，1/4000s定格晶莹冰块跃起、水珠飞溅与细腻冷雾缭绕，暖金色逆光打亮通透感与杯壁凝露。顶部暗调虚化区排布食欲感烫金粗衬线中文“一口入夏”与微标“现萃原叶”，70%暗调岩板衬托主体高亮食欲感。`
8. **国潮节庆礼盒（丝带环绕开启 + 前景桂花虚化 + 宣纸毛笔字）**：
   `竖版3:4东方美学国潮商业海报。青瓷釉色与温润宣纸底纹背景（70%青灰、25%暖木漆器、5%朱砂红）。漆器礼盒微启一角，金色流光丝带如微风拂过般环绕礼盒轻盈飘舞，前景边缘虚化一枝微距桂花枝条形成f/1.4大光圈遮挡景深。右侧竖排飘逸毛笔书法标题“月满清秋”，辅以一枚微缩朱砂篆刻印章“秋”，桂花枝影与书画边缘交错呼应，柔和暖灯聚光凸显东方诗意。`
9. **撕纸破洞内外联动（表皮破界 `surface-breach-linkage` + 复古号外风）**：
   `竖版3:4创意视觉海报。外层是一张真实的复古米黄新闻纸头版，带着细微印刷网点与分栏排版，上方印着醒目的粗衬线大标题“双色星眸”及报刊日期角标。报纸正中央被物理性地撕开一个不规则破洞，洞口露出粗糙的纸纤维毛边并向外层投下真实三维投影；破洞里面是一个色彩饱满、阳光明媚的春日奇幻花海，一只毛茸茸的异瞳白猫正带着15度好奇歪头从破洞中探出身来，一只毛绒前爪搭出撕裂纸边，形成强打破次元壁的视觉震撼。`
10. **影子剧场反差（移形换影 `shadow-reflection-secret` + 极简孤色聚焦）**：
    `竖版3:4极简超现实创意海报。70%大面积温暖石灰石墙面留白，午后低角度强斜阳在地面与墙面上投射出修长戏剧性剪影。画幅偏左下角一只小巧优雅的白猫正回眸端坐，而它在墙面上拉出的巨大影子却是一只昂首咆哮的雄狮轮廓，影子内部透出细腻金色微光。上方干净高光留白处排版克制优雅的衬线中文标题“心有猛虎”与英文小字“HIDDEN ROYALTY”，留白呼吸感十足，构图一眼震撼。`
