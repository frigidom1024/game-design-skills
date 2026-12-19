# Game Design Skills

一套面向 AI Coding Agent（Antigravity / Claude Code / Codex / Cursor 等）的游戏前期创意验证与探索性原型工作流 Skills。

核心理念：**先做营销眼球验证，再做正交探索原型，用最低成本证伪纸面假设，避免在错误方向上投入重度开发。**

## 工作流总览

```text
给定主题
  │
  ▼
[Stage 1] game-concept-pitch
  ├─ 原创机制 + 玩法集合运算（A∪B / A∩B / A\B / A×B）
  ├─ 锁定表现形式、操控与 Art Style Lock
  ├─ 并行生成 5 张风格一致的宣传图（Key Art）+ 营销向提案卡片
  └─ Gate：眼球测试筛选（晋级 / 混搭 / 换批）
  │
  ▼
[Stage 2] game-orthogonal-prototype
  ├─ 提炼 2 条独立玩法/体验正交轴（X × Y）→ Gate 1 确认
  ├─ Anchor + Wildcard：保底 1–2 个象限忠实还原原沉浸视角（含真 3D），其余鼓励破界创新
  ├─ 并行生成 4 个零构建单文件 HTML5 探索原型 + index.html 2×2 矩阵入口
  └─ Gate 2：试玩拍板并沉淀 decision.md（供 Stage 3 承接）
```

## 包含的 Skills

| Skill | 阶段 | 核心产出 | 路径 |
| :--- | :---: | :--- | :--- |
| **`game-concept-pitch`** | Stage 1 | 5 份营销优先游戏提案 + 5 张风格锁定宣传图 + `pitch-deck.md` | [`skills/game-concept-pitch/SKILL.md`](./skills/game-concept-pitch/SKILL.md) |
| **`game-orthogonal-prototype`** | Stage 2 | 2×2 正交玩法矩阵 + 4 个单文件 HTML5 探索原型 + `index.html` + `decision.md` | [`skills/game-orthogonal-prototype/SKILL.md`](./skills/game-orthogonal-prototype/SKILL.md) |

## 安装与跨项目复用

### 方式一：通过 Skills CLI 一键安装（推荐）

```bash
# 全局安装本仓库全部 skills
npx skills add frigidom1024/game-design-skills -g

# 或仅安装单个 skill
npx skills add frigidom1024/game-design-skills@game-concept-pitch -g
npx skills add frigidom1024/game-design-skills@game-orthogonal-prototype -g
```

### 方式二：手动复制到项目或全局目录

```bash
git clone https://github.com/frigidom1024/game-design-skills.git

# 仅在单个项目启用（复制到项目根目录 .agents/skills/）
cp -r game-design-skills/skills/* <your-project>/.agents/skills/

# 或全局启用（Antigravity 全局目录）
cp -r game-design-skills/skills/* ~/.gemini/config/skills/
```

## 快速上手示例

- **第一步（概念与宣传图）**：`用 game-concept-pitch，主题：无尽深海`
- **第二步（正交探索原型）**：`用 game-orthogonal-prototype 为方案 02《盲潜九千尺》设计正交探索原型`

## 版本记录

详见 [`CHANGELOG.md`](./CHANGELOG.md)。
