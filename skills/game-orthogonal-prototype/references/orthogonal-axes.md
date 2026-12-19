# Orthogonal Gameplay Axes & 2×2 Matrix Design

Use this reference in Phase 1 to choose two genuinely independent design axes so
all 4 prototypes explore unmistakably different **gameplay structures**—whether
the game is strategy, deduction, deckbuilding, management, puzzle, narrative, or
action.

## 1. What Makes Two Axes Truly Orthogonal?

Good axes pass two tests:
1. **Independence test**: Choosing `X+` does not force `Y+` or `Y-`. All four
   combinations (`X-Y-`, `X+Y-`, `X-Y+`, `X+Y+`) produce coherent, playable
   gameplay loops.
2. **Structural divergence test**: Moving along either axis changes **the core
   rules, player verbs, or decision architecture**—not merely numeric tuning
   like speed, HP, or difficulty.

Avoid weak/fake axes:
- Bad: "Easy vs Hard", "Fast vs Slow", "More Enemies vs Fewer Enemies" (these
  are numeric tweaks inside one fixed template, not exploratory gameplay).
- Good: "Deterministic Puzzle vs Push-Your-Luck Uncertainty", "Direct Spatial
  Agency vs Indirect Systemic/Rule Manipulation", "Hidden Deduction vs Open
  Combinatorial Optimization".

## 2. Genre-Agnostic Gameplay Axis Library

Pick the 2 axes that best expose the central gameplay unknown of the chosen
concept (or invent theme-specific axes following the same structure):

| Axis Category | Pole `-` | Pole `+` | Gameplay Question It Explores |
| :--- | :--- | :--- | :--- |
| **决策模型 (Decision Model)** | 确定性推演（信息明确，靠解法/最优解破局） | 概率博弈 / 贪心加码（Push-your-luck，靠止损与风险评估） | 玩家更享受“想通一招妙手”还是“赌一把的刺激” |
| **规则载体 (Mechanic Core)** | 空间/物理规则（位置、地形、连锁碰撞、配重） | 符号/系统规则（卡牌组合、词条协同、资源转换、线索推理） | 核心乐趣应该长在“空间场景里”还是“规则系统里” |
| **信息结构 (Information)** | 盲探/隐藏信息（声纳回波、迷雾、验伪推理） | 全景透明（一览全局，靠规划、构筑与连锁破局） | 吸引力来自“未知悬念与发现”还是“清晰算计与爽快构筑” |
| **互动方式 (Player Agency)** | 间接调控（下指令、排程、摆设施、改规则看系统演化） | 直接操作（亲手执行核心动作、实时干预或微操） | 玩家想当“幕后操盘手/设计师”还是“一线执行者” |
| **时间与节奏 (Cadence)** | 回合/事件驱动（无时间压迫，纯思考权衡） | 实时流动（局势持续演化，靠临场应变） | 紧张感应该来自“一步错满盘输”还是“局势不等人” |
| **循环尺度 (Loop Structure)** | 单核极致循环（高频重复一个独特玩法钩子） | 双循环互补（外勤探索/采集 ↔ 营地整理/经营/验货） | 游戏应该做“高纯度单核上头”还是“双阶段节奏交替” |
| **胜负与代价 (Stakes)** | 渐进崩坏（系统失衡、连锁恶化，可救场止损） | 瞬时定局（高光破局或一步翻车） | 戏剧性来自“拆东墙补西墙地救火”还是“一招定生死” |

## 3. Keeping Exploration Unbounded (Anchor + Wildcard Rule)

To avoid both "boxing creativity into one perspective" and "accidentally
forgetting the original immersion hook":
1. **Faithful Anchor (1–2 quadrants)**: Preserve Stage 1's core perspective
   (e.g., First-Person 3D cockpit, Isometric diorama) in at least 1–2 quadrants
   so the original pitch's immersion is genuinely playtested.
2. **Creative Wildcard (1–2 quadrants)**: Deliberately let other quadrants
   break perspective or borrow an unexpected genre grammar (e.g., turning a
   submarine horror pitch into a Minesweeper deduction board or a 2D stealth
   sonar chase) when it unlocks a stronger, more surprising core loop.
3. **Make every perspective choice explicit in Gate 1** so the user approves
   which quadrants stay faithful and which ones break out.

## 4. Matrix Presentation Format (Gate 1 Output)

Present Phase 1 cleanly so the user can approve or adjust in under 30 seconds:

```markdown
## 正交玩法矩阵：<概念名>

- **X 轴（<轴名>）**：`X-` <左极描述> ⟷ `X+` <右极描述>
- **Y 轴（<轴名>）**：`Y-` <下极描述> ⟷ `Y+` <上极描述>
- **选轴理由**：<1~2 句说明为什么这两条轴最能探出这款游戏最有趣的核心玩法>

| 象限 | 坐标 | 代号 | 表现形式（忠实 / 破界） | 核心玩法循环 | 验证的玩法假设 |
| :---: | :---: | :--- | :--- | :--- | :--- |
| Q1 | `X- × Y-` | ... | `忠实还原` <视角> | ... | ... |
| Q2 | `X+ × Y-` | ... | `刻意破界` <视角及理由> | ... | ... |
| Q3 | `X- × Y+` | ... | `忠实还原` <视角> | ... | ... |
| Q4 | `X+ × Y+` | ... | `刻意破界` <视角及理由> | ... | ... |
```
