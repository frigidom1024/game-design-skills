# Presentation, Controls & Art Style Lock

Use this reference in Step 2 and Step 3 so each concept's gameplay presentation,
player controls, and promo Key Art form one coherent identity.

## 1. Presentation & Control Matrix

Specify both **Visual Presentation** and **Core Controls** for every concept:

| Presentation | Typical Camera / Dimension | Core Control Feel | Best Suited For |
| :--- | :--- | :--- | :--- |
| **2D 横版动作/探索** | Side-view 2D / 2.5D parallax | WASD/摇杆 + 跳跃/冲刺/核心能力键 | Precision platformers, Metroidvania, deep-sea/cave descent |
| **俯视角动作/生存** | Top-down 2D or angled 3D | 移动 + 鼠标瞄准/自动攻击 + 走位闪避 | Roguelite, bullet heaven, squad tactics, cozy exploration |
| **等距箱庭 / 建造** | Isometric 2.5D / diorama 3D | 鼠标点选、拖拽摆放、缩放旋转视角 | City/base builders, turn-based tactics, cozy dioramas |
| **第一人称沉浸交互** | First-person 3D / cockpit | 视角环顾 + 物理抓取/旋钮/仪器操控 | Atmospheric horror, submarine/cockpit sims, walking mysteries |
| **桌面 / 卡牌 / 面板** | Fixed tabletop / diegetic UI | 鼠标拖拽出牌、点击翻查、印章/开关交互 | Deckbuilders, deduction, bureaucracy sims, roulette tension |
| **单手竖屏 / 极简触控** | Portrait 2D / minimal 3D | 单指滑动、长按蓄力、点击二选一 | Mobile-first viral loops, quick-session puzzle/arcade |

## 2. Art Style Palette (Distinctive, High-Contrast Options)

Choose styles that amplify the theme and stand out in a crowded store feed.
Across 5 concepts, vary the visual language unless the user locked one style:

- **精致像素 / HD-2D 像素**：高对比光影、粒子雾气、复古像素但带现代泛光（例：*Dave the Diver* / *Animal Well* / *Eastward*）
- **版画 / 绘本手绘线稿**：粗糙纸纹、炭笔或钢笔轮廓、低饱和底色配单一高饱和强调色（例：*Dredge* / *Don't Starve* / *Gris*）
- **PS1 / 低多边形复古（Low-Poly / Lo-Fi 3D）**：颗粒抖动、冷峻雾效、强烈神秘感与诡异氛围（例：*Signalis* / *Buckshot Roulette* / *Lethal Company*）
- **微缩粘土 / 纸雕立体书（Diorama / Tactile Craft）**：移轴景深、真实手工材质感、极易在社媒一眼吸睛
- **赛博荧光 / 故障波谱（Neon Synth / CRT Terminal）**：深黑底色、CRT 扫描线、荧光青/洋红高反差（例：*Inscryption* / *Balatro*）
- **浮世绘 / 水墨剪影 / 几何极简**：大片留白、强剪影轮廓、情绪张力极强（例：*Limbo* / *Monument Valley* / *Okami*）
- **清新低饱和卡通渲染（Cel-Shaded / Ghibli-esque）**：干净色块、通透天光、治愈与冒险感兼具（例：*A Short Hike* / *Sable*）

## 3. Art Style Lock Formula (For `image-generator`)

Every concept MUST define a 1-line `Art Style Lock` before generating its promo
image, using this 4-part formula:

> `[Rendering Medium & Craft] + [Color Palette & Contrast] + [Lighting & Atmosphere] + [Camera/Composition Cue]`

**Example**:
> `Hand-inked woodcut illustration with rough watercolor paper texture, deep abyssal indigo and bioluminescent amber-cyan accents, dramatic volumetric underwater light beams cutting through dark fog, dramatic 2.5D side-view cutaway framing`

### Promo Image Generation Rules

When calling `image-generator`:
1. Embed the **exact `Art Style Lock`** verbatim in the prompt.
2. Depict a **playable moment** that reflects the chosen presentation (e.g., if
   the game is an isometric diorama builder, show an isometric cutaway scene; if
   it is a first-person submarine cockpit game, frame from the brass-and-CRT
   cockpit looking out into the abyss).
3. Design for **thumbnail readability**: 1 clear hero subject, dramatic scale or
   tension, clean visual hierarchy, no text, no logos, no UI clutter or watermarks.
4. Default aspect ratio: **16:9** (Steam capsule / Bilibili / YouTube banner).
   Switch to **3:4** if the user targets Xiaohongshu / mobile vertical feeds.
