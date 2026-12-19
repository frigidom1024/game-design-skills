# Single-File HTML5 Exploratory Prototype Spec

Use this reference in Phase 2 when generating the 4 quadrant prototypes and
the `index.html` 2×2 launcher.

## 1. Zero-Build Single-File Architecture & Presentation Lock

Every `quadrant-N-<slug>.html` must open directly in a browser with **zero
build step** and **zero external image/audio assets**:
- Single `.html` file with inline `<style>` and `<script>` (no external fonts,
  PNGs, or MP3s).
- Full-viewport responsive layout (`100vw × 100vh`, `overflow: hidden`) so the
  playable game space is the focus.
- **Match Each Quadrant's Approved Perspective (No Silent Downgrades)**:
  - Build each quadrant using the rendering stack that matches the perspective
    explicitly approved in Phase 1 (whether `忠实还原` or `刻意破界`):
    - **First-Person 3D / Cockpit / 3D Diorama**: Use a single ES-module
      Three.js CDN import (`https://unpkg.com/three@0.160.0/build/three.module.js`
      or `esm.sh`) for real 3D geometry, fog, lighting, and low-res PS1
      pixelated canvas scaling—OR pure-JS WebGL / 3D perspective raycasting
      when offline self-containment is preferred. Frame the viewport with
      diegetic cockpit/world cues if the concept relies on first-person
      presence.
    - **2D Side-View / Top-Down / Physics**: HTML5 `<canvas>` or `<svg>`.
    - **Tabletop / Cards / Deduction / Narrative**: Crisp interactive DOM +
      `<canvas>` / `<svg>` hybrid (still framed inside the concept's physical
      setting, e.g., diegetic desk or submarine instrument bay).
- Top minimal bar: Quadrant badge (`Q1 · X- × Y-`), codename, one-line
  how-to-play hint, **Mute toggle**, **Restart (`R`)**, **Key Moment**, **Back
  to Matrix (`./index.html`)**, and optional **Rule/State Log (`Tab`)**.

## 2. Avoid the Fixed-Framework Trap

Each quadrant is an **independent exploratory build**, not a reskin of a shared
engine:
- Design each quadrant's data model, win/loss loop, and UI around its own
  gameplay hypothesis.
- Do **not** add numeric tuning sliders by default—sliders anchor attention on
  tweaking parameters inside a fixed box instead of questioning whether the
  underlying rule is fun.

## 3. Translating `Art Style Lock` Into Pure Code

Do not default to generic grey wireframe boxes. Extract concrete visual tokens
from the concept's `Art Style Lock`:
- **Color tokens**: Define CSS custom properties (`--bg`, `--surface`,
  `--primary`, `--accent`, `--danger`, `--ink`) directly from the locked
  palette.
- **Atmosphere layer**: Add lightweight pure-CSS/Canvas style cues matching the
  art lock:
  - *PS1 / CRT / Terminal*: subtle scanline overlay, phosphor glow (`shadowBlur`),
    monospaced telemetry, slight vignette.
  - *Woodcut / Storybook / Watercolor*: warm paper grain, bold ink outlines,
    single high-contrast accent highlight.
  - *Clay / Paper Diorama*: layered drop shadows, warm rim highlights, soft
    terracotta/pastel surfaces, springy motion.
  - *HD-2D Pixel / Bioluminescent*: crisp silhouettes, layered parallax,
    bioluminescent glow particles.
  - *Ukiyo-e*: bold sumi-ink outlines, flat layered wave shapes, high-contrast
    vermilion accents.

## 4. Clear Feedback & Procedural Web Audio

Every prototype must make its rules legible and satisfying to interact with:
- **Rule feedback**: Crisp cause-and-effect animations (card snap, chain
  reaction highlight, state transition pulse, subtle shake/particles where
  fitting) so the player immediately understands *why* a move succeeded or
  backfired.
- **Web Audio API SFX** (zero external audio files):
  - Lazy `AudioContext` initialized on the first user click/keydown.
  - Synthesize 3–5 tailored cues matching the theme and gameplay (e.g., stamp
    thud, card flip noise burst, sonar ping, combo chime, alarm pulse).
  - Respect the top-bar Mute button at all times.

## 5. Lightweight Experiment Controls

Keep the play area clean and unobtrusive:
- **`重开 (R)`**: Instant zero-latency reset to start a fresh run.
- **`关键局势 (Key Moment)`**: Jumps directly into a high-stakes dilemma,
  complex board state, or emergent mid/late-game interaction so the user can
  test the prototype's deepest moment immediately without grinding.
- **Optional `规则/状态日志 (Tab)` Drawer** (collapsed by default): Only surfaces
  compact live state variables and recent rule-resolution events so the user can
  verify systemic/strategy behavior when needed.

## 6. `index.html` 2×2 Matrix Launcher Spec

`prototypes/<concept-slug>/index.html` serves as the visual comparison hub:
- Displays concept title, `Art Style Lock` summary, and the `X` and `Y` axis
  labels along the top and left edges of a **2×2 CSS Grid**.
- Each quadrant card shows:
  - Quadrant tag (`Q1`–`Q4`) and coordinate (`X- × Y-` etc.)
  - Codename & 1-sentence **gameplay hypothesis**
  - Core loop & interaction summary
  - Prominent **`开始试玩 →`** link to `./quadrant-N-<slug>.html`
- Clean visual styling echoing the concept's palette so all 5 files feel like a
  cohesive exploratory kit.
