# Picture_Skill

AI 视觉与海报创作 Agent Skills 仓库（兼容 Antigravity、Claude Code、Codex、Cursor 等支持 `SKILL.md` 规范的 AI Agent）。

---

## 收录 Skill

### `poster-studio` — 全品类海报策划与提示词设计工作室

面向**商品海报**（电商主图 / 促销 KV / 新品首发）、**人物海报**（模特大片 / 嘉宾演讲 / KOL / 影视写真）以及**通用物品与场景**（潮玩 / 美食 / 宠物 / 文创 / 数码 / 活动宣发）的纯提示词驱动视觉设计 Skill。

#### 核心特性
- **50 种美学风格 · 两级按需加载**：
  - **第一级总索引**（`references/style-matrix.md`）：12 类主体路由表 + 50 种风格紧凑索引，防止上下文膨胀。
  - **第二级 5 大分册**（`references/styles/*.md`）：命中后再按需读取对应分册，包含精确配色、光影材质、构图与避坑指南：
    1. `commercial-lifestyle.md` — 商业与生活方式（10 种）
    2. `art-heritage.md` — 传统艺术与东方文化（8 种）
    3. `photo-cinema-retro.md` — 摄影、电影与复古美学（8 种）
    4. `tactile-surreal-3d.md` — 实体材质、超现实与 3D（12 种）
    5. `subculture-illustration.md` — 亚文化、数字科技与插画（12 种）
- **完全引擎无关（Engine-Agnostic）**：输出通用高质量视觉提示词，可配合 Gemini / Nano Banana、GPT Image、即梦 Seedream、通义万相 Qwen-Image、Midjourney、Flux 等任意生图模型使用。
- **字体与画面一体生成**：放弃僵硬的外部叠字，在提示词中直接定义与整体风格浑然一体的字体材质（如宣纸毛笔朱印、浮雕箔金、霓虹灯管、毛毡缝线、层叠纸雕等）。
- **视觉识别主体替代抠图**：当传入真实参考图时，模型先视觉识别核心特征并锁定身份，再自然融合光影、环境与接地阴影。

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
            ├── subject-playbooks.md
            ├── layout-and-typography.md
            ├── platform-specs.md
            ├── prompt-engineering.md
            └── styles/
                ├── commercial-lifestyle.md
                ├── art-heritage.md
                ├── photo-cinema-retro.md
                ├── tactile-surreal-3d.md
                └── subculture-illustration.md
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

1. **商品海报（传图融合）**：
   > “基于这张护肤品图片帮我设计一张小红书 3:4 风格海报，主标题《琥珀精萃》，氛围高级有质感。”
2. **人物 / 宠物海报（自主选风）**：
   > “用这张异瞳白猫的照片做一张海报，风格你根据主体自主挑选最搭的，主标题《双色星眸》。”
3. **纯文案创作海报**：
   > “帮我做一张 9:16 的独立音乐人巡演海报，主标题《夜航船》，副标题 2026 冬季限定巡演。”
