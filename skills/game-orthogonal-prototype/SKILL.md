---
name: game-orthogonal-prototype
description: >-
  After a game concept or theme is chosen, designs a 2x2 orthogonal design
  matrix (2 independent gameplay/experience axes, 4 genuinely different rule
  and mechanic quadrants), confirms the axes with the user, then builds 4
  zero-build single-file HTML5 playable exploratory prototypes (matching the
  concept's Art Style Lock atmosphere with Web Audio SFX and zero-friction
  playtesting) plus an index.html matrix launcher, and captures the playtest
  verdict in decision.md. Use when the user has picked a game concept and wants
  orthogonal playable prototypes to explore which gameplay direction works best.
---

# Game Orthogonal Prototype

Turn one selected game concept into **4 strictly orthogonal, immediately
playable single-file HTML5 exploratory prototypes** arranged on a **2×2 design
matrix**, so the user can play-test radically different gameplay structures and
discover which direction actually clicks before committing to a GDD or full
engine build.

## Inputs & Handoff

- **Concept source**: Read the selected proposal from
  `pitches/<theme-slug>/pitch-deck.md` (core concept, presentation/controls,
  `Art Style Lock`), OR accept a standalone concept/theme directly from the
  user. If neither is provided, ask which concept to prototype.
- **Output root**: `prototypes/<concept-slug>/`

## Phase 1: Orthogonal Gameplay Matrix Design (Gate 1)

Read [`references/orthogonal-axes.md`](./references/orthogonal-axes.md).

1. Identify the **2 highest-leverage, independent design axes (`X` and `Y`)**
   that open up the widest **gameplay exploration space** for this concept
   (focusing on core rules, player verbs, decision structures, information
   models, or systemic tension—only focusing on tactile feel when the genre is
   inherently action/physics-driven).
2. Define the **4 quadrants** (`Q1: X- × Y-`, `Q2: X+ × Y-`, `Q3: X- × Y+`,
   `Q4: X+ × Y+`). Each quadrant must be an **independent gameplay experiment**
   with its own distinct rule loop and player dilemma—never four parameter
   presets of the same template:
   - **Anchor + Wildcard Presentation Balance**: Do NOT rigidly lock all 4
     quadrants to one camera/dimension, and do NOT silently downgrade a 3D
     concept either. Keep **at least 1–2 quadrants faithful** to Stage 1's
     core immersion perspective (e.g., First-Person 3D cockpit), while
     **explicitly allowing other quadrants to break into alternative
     perspectives** (e.g., 2D grid, top-down radar, side cutaway) whenever a
     different view unlocks a more creative mechanic.
   - **At least 1 Wildcard twist**: Include at least one quadrant that borrows
     an unexpected mechanic or genre structure outside the theme's obvious
     tropes.
3. Present a compact 2×2 matrix to the user showing:
   - The `X` axis (`X-` vs `X+`) and `Y` axis (`Y-` vs `Y+`) and why these two
     axes best test the core gameplay unknown.
   - For each quadrant: short codename, **explicit presentation/perspective**
     (marking whether it is `忠实还原` or `刻意破界` and why), core playable
     loop, and the specific **gameplay hypothesis** it tests.
4. **STOP and wait for confirmation** (user approves, swaps an axis, or tweaks
   a quadrant) before writing any prototype code.

**Done when**: The user explicitly confirms the 2 axes and 4 quadrants.

## Phase 2: Parallel Exploratory Prototype Build & Verification

Read [`references/prototype-html-spec.md`](./references/prototype-html-spec.md)
before generating code.

1. Create `prototypes/<concept-slug>/` and build **all 4 prototypes in
   parallel** (dispatch 4 `self` subagents in parallel, or write cleanly in
   parallel) plus the **2×2 matrix launcher** `index.html`:
   - `quadrant-1-<slug>.html`
   - `quadrant-2-<slug>.html`
   - `quadrant-3-<slug>.html`
   - `quadrant-4-<slug>.html`
   - `index.html` (2×2 visual matrix linking all 4 quadrants with axis labels,
     gameplay hypotheses, and control hints)
2. Every prototype MUST meet the **Exploratory Playtest Bar**:
   - **Zero-build single-file HTML**: Opens directly in any browser with zero
     build step and zero external image/audio files. Use pure inline CSS/JS for
     2D/tabletop prototypes; when the concept's Presentation Lock requires true
     3D immersion, use pure-JS 3D projection/WebGL or a single ES-module
     Three.js CDN import so 3D immersion is never compromised.
   - **Honest Presentation Execution**: Build each quadrant in the **exact
     perspective approved in Phase 1**—faithfully render 3D/first-person
     quadrants in true 3D (pure-JS WebGL/raycasting or single Three.js ESM
     import) and build intentionally 2D/tabletop wildcard quadrants with crisp
     2D/DOM craft. Never silently downgrade an approved 3D quadrant to 2D.
   - **Genuinely distinct mechanics**: Build each quadrant around its own
     gameplay architecture—do not share a rigid parameter-driven framework
     across quadrants.
   - **Style-matched atmosphere**: Translate the concept's `Art Style Lock` into
     Canvas/SVG/DOM rendering, color tokens, lighting, and lightweight visual
     cues so each prototype carries the intended mood.
   - **Responsive feedback + Web Audio SFX**: Clear visual cause-and-effect for
     every rule interaction and procedural Web Audio API sound effects
     (initialized on first click/key, with a mute toggle).
   - **Lightweight experiment controls (no tuning-slider bloat)**: Keep the play
     area uncluttered. Provide `Restart (R)` and a `Key Moment` jump button
     (jumps straight into a pivotal dilemma or emergent rule interaction), plus
     an optional collapsed `State / Rule Log (Tab)` drawer when inspecting
     hidden state helps evaluate systemic/strategy rules.
   - **Throwaway discipline**: In-memory state only, no persistence, playable
     within 3 seconds of opening, concise on-screen how-to-play hint.
3. **Quick sanity check**: Confirm all 5 HTML files exist on disk, contain no
   broken relative links in `index.html`, and have clean JS syntax.

**Done when**: All 4 quadrant HTML prototypes and `index.html` exist in
`prototypes/<concept-slug>/` and pass syntax/link verification.

## Phase 3: Playtest Gate & Decision Capture (Gate 2)

1. Present clickable links to `prototypes/<concept-slug>/index.html` and each
   quadrant file, with a brief **"What gameplay question each quadrant tests"**
   guide.
2. **STOP and wait for the user's playtest verdict**:
   - **Lock a winner**: Pick 1 quadrant's gameplay direction to advance.
   - **Recombine mechanics**: e.g., "Q1's core rule + Q4's risk structure"
     (optionally build 1 merged confirmation prototype `proto-merged.html` if
     requested).
   - **Explore new axes**: Pick 2 new axes and re-run Phase 1.
3. Once the user locks a direction, write `prototypes/<concept-slug>/decision.md`
   recording:
   - Tested X/Y axes and 4 gameplay hypotheses.
   - Winning gameplay direction (or recombined rule recipe) and the concrete
     **"Aha!" moments** that made it work.
   - What fell flat in the rejected quadrants (so later stages never drift back
     into dead-end rules).
   - Recommended next step (rule deepening / GDD / engine vertical slice).

**Done when**: User verdict is captured in `prototypes/<concept-slug>/decision.md`.
