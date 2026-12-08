# Picture_Skill

AI 视觉与海报创作 Agent Skills 仓库（兼容 Antigravity、Claude Code、Codex、Cursor 等支持 `SKILL.md` 规范的 AI Agent）。

---

## 收录 Skill

### `poster-studio` — 全品类海报策划与提示词设计工作室

面向**商品海报**（电商主图 / 促销 KV / 新品首发）、**人物海报**（模特大片 / 嘉宾演讲 / KOL / 影视写真）以及**通用物品与宠物**（萌宠 / 潮玩 / 美食 / 文创 / 数码 / 活动宣发）的纯提示词驱动视觉设计 Skill。

#### 核心特性
- **严格单版直出省 Token**：默认每次仅筛选 1 套最优风格、组装 1 套完整提示词并生成 **1 张成品图**（绝不盲目多版抽卡浪费 Token），仅在用户主动要求对比或出现致命文字/主体缺陷时才二次输出。
- **动态 Pose 与生命感调度（`references/pose-and-staging.md`）**：严格区分**身份锁定**与**动作重构**——避免把参考图人物、宠物或商品拍成呆板“证件照”，内置 30 种生动动作库（如宠物歪头杀、扒框破框、文字后探头、飞扑定格；人物回眸、依托大字、行走抓拍；商品斜角悬浮、倾倒飞溅等）。
- **100 种美学风格 · 两级按需加载（防风格同质化）**：
  - **第一级总索引**（`references/style-matrix.md`）：跨媒介多样性路由表 + 100 种风格紧凑索引，禁止模型总是套用极简/杂志风，按需只读命中的 1 个分册，零上下文膨胀。
  - **第二级 10 大分册**（`references/styles/*.md`，每册 10 种，共 100 种）：
    1. `01-commercial-luxury.md` — 商业摄影与奢华棚拍（1–10）
    2. `02-lifestyle-atmospheric.md` — 生活方式与情绪氛围（11–20）
    3. `03-eastern-global-heritage.md` — 东方国潮与全球非遗（21–30）
    4. `04-fine-art-painting.md` — 纯艺绘画媒介（31–40）
    5. `05-printmaking-ephemera.md` — 版画工艺与纸品票据（41–50）
    6. `06-cinema-photography.md` — 电影美学与胶片摄影（51–60）
    7. `07-tactile-craft-3d.md` — 实体手作触感与萌趣 3D（61–70）
    8. `08-surreal-optical-space.md` — 超现实空间与光学实验（71–80）
    9. `09-retro-subculture-tech.md` — 复古时代、亚文化与赛博科技（81–90）
    10. `10-illustration-pop-niche.md` — 插画、波普潮流与小众美学（91–100）
- **6 大爆款视觉钩子 + 8 套高转化标杆范例**（`references/prompt-engineering.md`）：字体前后穿插遮挡、`f/1.4` 前景虚化三层景深、空间穿插建筑、3D 破框微缩、`1/4000s` 动态定格与 `70/25/5` 色彩克制。
- **完全引擎无关（Engine-Agnostic） & 字体与画面一体生成**：适配 Gemini / Nano Banana、GPT Image、即梦 Seedream、通义万相 Qwen-Image、Midjourney、Flux 等任意模型，原生生成与画面材质一致的字体。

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

---

## 使用示例

1. **宠物 / 动物海报（动态 Pose + 跨媒介选风）**：
   > “用这张异瞳白猫的照片做一张海报，动作自然生动一点，风格你自主挑选最亮眼的，主标题《双色星眸》。”
2. **商品海报（斜角悬浮 / 场景融合）**：
   > “基于这张护肤品图片帮我设计一张小红书 3:4 风格海报，主标题《琥珀精萃》，氛围高级有质感。”
3. **人物 / 活动海报**：
   > “帮我做一张 9:16 的独立音乐人巡演海报，主标题《夜航船》，副标题 2026 冬季限定巡演。”
