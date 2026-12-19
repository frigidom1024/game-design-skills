---
name: game-concept-pitch
description: >-
  Given a theme, brainstorms 5 marketing-first game concepts with original or
  set-operation gameplay mechanics, concrete presentation/controls, locked art
  styles, and matching Key Art promo images for quick eye-catching validation.
  Use when the user gives a theme to brainstorm game ideas, wants 5 game pitches
  with promo images and copy, or wants to test game hooks before prototyping.
---

# Game Concept Pitch

Turn a theme into **5 distinct, marketing-first game pitches**—each pairing a
high-hook gameplay concept, concrete presentation/controls, a locked art style,
and a matching Key Art promo image—so the user can judge eye-catching appeal
before committing to prototyping or a GDD.

## Inputs & Defaults

- **Theme** (required): If missing, ask the user for a theme before starting.
- **Count**: Default **5** concepts (override if the user specifies another number).
- **Optional locks**: If the user pre-locks a platform, audience, presentation,
  or art style, apply it across the batch; otherwise maximize contrast across
  all 5 proposals.

## Workflow

### Step 1: Trend & Reference Grounding

1. Run 1–2 quick `search_web` queries only when the theme benefits from recent
   (2023–2026) Steam/indie hits or viral hook references; skip if classic and
   recent references are already solid.
2. Read [`references/gameplay-set-ops.md`](./references/gameplay-set-ops.md)
   for the gameplay generation operators and classic/recent reference pool.

**Done when**: You have concrete classic + recent reference games relevant to
the theme.

### Step 2: Diverge 5 Concepts (Gameplay + Presentation + Art Style)

Read [`references/presentation-and-art.md`](./references/presentation-and-art.md)
before locking visual and control specs.

Design 5 distinct concepts covering the theme from different angles:
- **Gameplay diversity**: Include at least **1 original mechanic** born from
  the theme's core metaphor, plus **3–4 gameplay set-operations** (`A ∪ B`,
  `A ∩ B`, `A \ B`, `A × B`) grounded in classic or recent hit games.
- **Presentation & Controls**: For every concept, specify camera/dimension and
  the primary player control loop (how it feels in the first 10 seconds).
- **Art Style Lock**: For every concept, define a concrete visual style
  (medium, palette mood, lighting, texture) and condense it into a reusable
  `Art Style Lock` string. Avoid generic labels ("anime", "realistic"); name
  specific aesthetics and lighting cues.
- **Marketing Hook**: Frame each concept around a store-page/social-media hook
  (one-sentence elevator pitch, visual selling point, target player fantasy).

**Done when**: All 5 concepts have non-overlapping core loops, explicit control
schemes, distinct `Art Style Lock` strings (unless user-locked), and clear
marketing hooks.

### Step 3: Generate Style-Locked Key Art in Parallel

Invoke `image-generator` subagents **in parallel** (one per concept) to produce
5 Key Art promo images (`16:9` Steam capsule / store-banner composition by
default, or `3:4` if targeting mobile/Xiaohongshu).

Each `image-generator` prompt MUST bind:
1. **Exact Art Style Lock** from Step 2 (verbatim medium, palette, lighting,
   and rendering cues).
2. **Presentation & Gameplay Moment**: Visual cues matching the chosen camera
   angle and core mechanic in action (so the art truthfully previews the game).
3. **Marketing Composition**: One dominant focal subject, strong silhouette and
   color contrast, readable at thumbnail size, clean negative space, zero garbled
   or random text overlays.

Wait for all 5 subagents to return image paths. Copy or move the generated
images into `pitches/<theme-slug>/images/concept-01.png` through `concept-05.png`
(create the directory if needed).

**Done when**: All 5 image files exist in `pitches/<theme-slug>/images/` and
each visually matches its concept's locked art style.

### Step 4: Polish Marketing Copy & Assemble Pitch Deck

Read [`references/pitch-card-template.md`](./references/pitch-card-template.md).

1. Write each concept's marketing card in crisp, concrete Chinese (unless the
   user wrote in another language). Lead with player fantasy, playable twist,
   and visual hook.
2. Apply marketing-copy discipline (if `copywriting` and `humanizer-zh` skills
   are available, follow their standards): use specific verbs and concrete
   gameplay moments; cut AI clichés ("不仅……更是……", "沉浸式体验", "史诗级",
   "独特而迷人").
3. Save the full pitch deck to `pitches/<theme-slug>/pitch-deck.md` with
   relative image embeds (`./images/concept-01.png` etc.).

**Done when**: `pitches/<theme-slug>/pitch-deck.md` is written with all 5 cards
and valid image links.

### Step 5: Eye-Catching Review Gate (Stop & Hand Off)

Present in chat:
1. A compact 5-row comparison table (代号/标题、玩法来源/集合运算、表现形式与操控、艺术风格、一句话钩子).
2. All 5 pitch cards with clickable links to the promo images and
   `pitches/<theme-slug>/pitch-deck.md`.
3. Clear next-step choices and **STOP**—do not write a GDD or prototype until
   the user chooses:
   - **晋级深化**：挑 1–2 个方案进入下一步（深化核心循环 / 细化美术参考 / 输出 GDD 或可玩原型）
   - **交叉混搭**：例如“方案 2 的玩法 + 方案 4 的艺术风格”重新出图
   - **换一批重来**：保留反馈方向，再生成 5 个新提案
