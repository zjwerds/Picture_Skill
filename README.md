# Picture_Skill

AI 视觉与海报创作 Agent Skills 仓库（兼容 Antigravity、Claude Code、Codex、Cursor 等支持 `SKILL.md` 规范的 AI Agent）。

---

## 收录 Skill

### `poster-studio` — 5 维正交 · 全品类海报策划与提示词设计工作室

面向**商品海报**（电商主图 / 促销 KV / 新品首发）、**人物海报**（模特大片 / 嘉宾演讲 / KOL / 影视写真）以及**通用物品与宠物**（萌宠 / 潮玩 / 美食 / 文创 / 数码 / 活动宣发）的纯提示词驱动视觉设计 Skill。

核心 5 维架构：**24 大底层创意引擎 × 150 种跨媒介画风 × 30 种动态 Pose × 机位焦段与空间关系系统 × 原生融合字体**。

#### 核心特性
- **智能托管决策 · 仅确认重点（零问卷）**：模型自动决定镜头焦段、机位角度、三层空间构图、姿态、光影与字体；首轮仅呈现最多 3 个核心创意风格方向 + 一行默认标题/比例，用户回复 `1/2/3` 即可一键出图（想改标题或比例顺带说即可）。
- **Turn 1 零生图硬闸门 + 交付即闭嘴（防抢跑 + 零废话省 Token）**：
  - 未指定风格/创意时，Turn 1 严格只做图片识别与方案策划，**禁止提前生图污染上下文**；按三档梯度输出 **3 个完全不同赛道**的方案供挑选：
    - **方案 1（商业稳准狠）**：高水准商业质感 + 创意构图机制
    - **方案 2（跨媒介惊喜）**：跳出普通摄影，切入版画、绘画、手作或东方非遗媒介
    - **方案 3（大胆野路子黑马）**：反常规、极易刷屏的刁钻载体/机器/实验光学视角（如门铃夜视鱼眼、吸塑玩具吊卡、宜家说明书、红外胶片印样、金缮、螺钿漆画、虫视长焦压缩等）
  - 用户回复 `1`/`2`/`3` 后才加载命中的 **1 个分册**，以**去术语纯散文级提示词（1+1+1 纯净原则，不泄露内部标签、不堆砌否定词）**严格生成 **1 张成品图**；成图交付即结束，绝不输出冗长“下一步建议”。
- **24 大去重创意构图引擎（`references/creative-concepts.md`，6 大家族 × 4 种）**：物理介质破界、形态材质魔术、空间尺度悖论、完形双重视觉、解构时间折叠、文字即图形与符号颠覆。
- **150 种美学风格 · 两级按需加载（15 大分册 × 10 种，防风格同质化）**：
  - `01-commercial-luxury.md`（商业奢华） · `02-lifestyle-atmospheric.md`（生活方式） · `03-eastern-global-heritage.md`（东方非遗） · `04-fine-art-painting.md`（纯艺绘画） · `05-printmaking-ephemera.md`（版画票据） · `06-cinema-photography.md`（电影胶片） · `07-tactile-craft-3d.md`（实体手作 3D） · `08-surreal-optical-space.md`（超现实光学） · `09-retro-subculture-tech.md`（复古赛博） · `10-illustration-pop-niche.md`（插画波普） · `11-unconventional-optics-media.md`（仪器视角与功能载体黑马） · `12-cult-craft-subversion.md`（冷门绝技与反讨好美学） · `13-oriental-luxury-craft.md`（东方隐奢材质：金缮/螺钿/衍纸/琉璃/宋锦） · `14-avantgarde-graphic-print.md`（先锋平面与手绘谱系：构成主义/欧普/莫比乌斯/清线/粉彩） · `15-experimental-photo-models.md`（实验光学与模型摄影：柯达红外/胶片印样/Knolling/建筑模型/棱镜/K-Pop）
- **机位、镜头焦段与空间位置关系系统（`references/camera-and-staging.md`）**：系统化定义 10 种机位仰俯角（虫视、荷兰角、过肩、窥视框中框等）+ 10 种光学焦段（8mm 鱼眼、14mm 超广、85mm f/1.4、200mm 长焦压缩、双焦点分镜 Split Diopter）+ 三层前景/中景/背景空间坐标公式。
- **动态 Pose 与生命感调度（`references/pose-and-staging.md`）**：严格区分身份锁定与动作重构，内置 30 种生动动作，拒绝呆板证件照。
- **15 分册字体五维同源融合（`references/layout-and-typography.md`，根治「贴片字」）**：将文字强制绑定为画面的物理组成部分——精确规定字形骨架、同源物理材质肌理（油墨渗纸/盲压凹印/奶油裱花/螺钿镶嵌/电影颗粒光晕）、画面取色墨色与光影遮挡，杜绝现代系统黑体硬贴在古风、胶片或手绘画面上的违和感。
- **完全引擎无关 & 字体一体生成**：适配 Gemini / Nano Banana、GPT Image、即梦 Seedream、通义万相 Qwen-Image、Midjourney、Flux 等任意模型。

---

## 目录结构

```text
Picture_Skill/
├── README.md
├── .gitignore
└── skills/
    └── poster-studio/
        ├── SKILL.md
        └── references/
            ├── creative-concepts.md
            ├── style-matrix.md
            ├── pose-and-staging.md
            ├── camera-and-staging.md
            ├── subject-playbooks.md
            ├── layout-and-typography.md
            ├── platform-specs.md
            ├── prompt-engineering.md
            └── styles/
                ├── 01-commercial-luxury.md
                ├── ... (共 15 个风格分册，每个 10 种，总计 150 种风格)
                └── 15-experimental-photo-models.md
```

---

## 安装方法

### 方式一：使用 `skills` CLI 一键安装
```bash
npx skills add https://github.com/zjwerds/Picture_Skill --skill poster-studio
```

### 方式二：手动复制到本地 Skills 目录
将本仓库中的 `skills/poster-studio` 目录复制到你所用 Agent 的对应路径即可：
- **Antigravity**：`.agents/skills/poster-studio`（项目级）或 `~/.gemini/config/skills/poster-studio`（全局）
- **Claude Code / Codex / Cursor**：`.claude/skills/poster-studio` 或 `.agents/skills/poster-studio`
