# Picture_Skill

AI 视觉与海报创作 Agent Skills 仓库（兼容 Antigravity、Claude Code、Codex、Cursor 等支持 `SKILL.md` 规范的 AI Agent）。

---

## 收录 Skill

### `poster-studio` — 4 维正交 · 全品类海报策划与提示词设计工作室

面向**商品海报**（电商主图 / 促销 KV / 新品首发）、**人物海报**（模特大片 / 嘉宾演讲 / KOL / 影视写真）以及**通用物品与宠物**（萌宠 / 潮玩 / 美食 / 文创 / 数码 / 活动宣发）的纯提示词驱动视觉设计 Skill。

核心架构：**24 大底层创意引擎 × 100 种跨媒介画风 × 30 种动态 Pose × 原生融合字体**。

#### 核心特性
- **出图前「最多 3 选 1」强制差异化确认（防跑偏 + 省 Token）**：
  - 未指定风格/创意时，模型先给出 **3 个完全不同赛道**（来自不同创意家族、不同画风分册、不同动态 Pose）的方案供选择，用户确认 `1`/`2`/`3` 后才加载命中的 **1 个分册**，**严格只生成 1 张成品图**（也可说“直接出图”跳过确认）。
- **24 大去重创意构图引擎（`references/creative-concepts.md`，6 大家族 × 4 种）**：
  - **物理介质破界**：表皮破界内外联动（撕纸破洞/拉链/卷角）、第四面墙错觉（破框/贴雨窗）、折痕立体书、日常载体伪装（号外/登机牌/火柴盒）
  - **形态与材质魔术**：异质同构、材质置换、固态融化/消解、形态渐变演化
  - **空间、尺度与视角悖论**：埃舍尔矛盾空间、极端尺度反转、错位透视脑洞、微距见宇宙
  - **完形心理学与双重视觉**：图地反转正负形、刻意减缺完形填空、移形换影/镜像秘境、聚沙成塔微粒成象
  - **解构、透视与时间折叠**：奇观解剖/爆炸剖面、切片棱镜重组、时间折叠双态同框、因果连锁动态势能
  - **文字即图形与符号颠覆**：文字容器/巨字建筑、文字图形化、条码/符号颠覆、极简孤色聚焦
- **100 种美学风格 · 两级按需加载（10 大分册 × 10 种，防风格同质化）**：
  - `01-commercial-luxury.md`（商业奢华棚拍） · `02-lifestyle-atmospheric.md`（生活方式氛围） · `03-eastern-global-heritage.md`（东方国潮非遗） · `04-fine-art-painting.md`（纯艺绘画媒介） · `05-printmaking-ephemera.md`（版画与纸品票据） · `06-cinema-photography.md`（电影与胶片摄影） · `07-tactile-craft-3d.md`（实体手作与 3D） · `08-surreal-optical-space.md`（超现实与光学实验） · `09-retro-subculture-tech.md`（复古亚文化与赛博） · `10-illustration-pop-niche.md`（插画波普与小众）
- **动态 Pose 与生命感调度（`references/pose-and-staging.md`）**：严格区分身份锁定与动作重构，内置 30 种生动动作，拒绝呆板证件照。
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
            ├── subject-playbooks.md
            ├── layout-and-typography.md
            ├── platform-specs.md
            ├── prompt-engineering.md
            └── styles/
                ├── 01-commercial-luxury.md
                ├── 02-lifestyle-atmospheric.md
                ├── 03-eastern-global-heritage.md
                ├── 04-fine-art-painting.md
                ├── 05-printmaking-ephemera.md
                ├── 06-cinema-photography.md
                ├── 07-tactile-craft-3d.md
                ├── 08-surreal-optical-space.md
                ├── 09-retro-subculture-tech.md
                └── 10-illustration-pop-niche.md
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
