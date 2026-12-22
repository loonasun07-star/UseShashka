# AGENTS.md

Welcome to the **uzbCAR** (BMW Shashka 3D) repository. This document serves as a guide for AI agents working on this codebase to ensure effective, consistent contributions.

---

## 1. Essential Commands

- **Development Server**: `npm run dev` (starts Vite dev server)
- **Production Build**: `npm run build` (`tsc -b && vite build`)
- **Preview Production Build**: `npm run preview`

---

## 2. Code Organization & Architecture

Built with **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Three.js** for high-performance 3D highway racing.

- **`src/main.tsx` & `src/App.tsx`**: Entry point and root application state container managing game phases (`menu`, `playing`, `paused`, `gameover`).
- **`src/game/`**: Core game logic and rendering subsystem:
  - `GameEngine.ts`: Manages the Three.js scene graph, animation/render loop, input listeners, camera adjustments, physics updates, collision detection, and traffic spawning.
  - `constants.ts`: Global configuration constants (lane positions, speeds, nitro rules, near-miss margins).
  - `vehicles.ts`: Procedural vehicle and player car factory using Three.js primitives and materials.
  - `world.ts`: Infinite road generation, environment tiles, streetlights, and barriers.
  - `effects.ts`: Visual effects (speed lines, nitro spark systems).
  - `math.ts`: Helper functions (lerp, damp, clamp, smoothstep).
  - `storage.ts`: LocalStorage management for best scores.
- **`src/components/`**: React UI overlays (HUD, Main Menu, Pause Screen, Game Over Screen, Touch Controls, MStripes).

---

## 3. Code Patterns & Conventions

- **Vanilla Game Loop in Three.js**: `GameEngine` runs a standard `requestAnimationFrame` loop updating delta time (`dt`), physics, and rendering through `EffectComposer` (with bloom and post-processing passes).
- **Component Lifecycle**: React controls the UI state overlay, while `GameEngine` owns the canvas DOM element and Three.js lifecycle.
- **Strict Typing**: TypeScript is fully enforced (`tsconfig.json`, `tsconfig.app.json`). Avoid `any` types.

---

## 4. Testing & QA Approach

- There are no automated unit test suites configured in `package.json`.
- Visual QA snapshots and logs are stored under `.qa/` (`flow.mjs`, `check.mjs`, `perf.mjs`). Use them for checking visual flow if applicable.

---

## 5. Important Gotchas & Non-Obvious Patterns

- **Three.js Resource Management**: When adding meshes or textures, ensure proper disposal if objects are recreated, though most static elements (tiles, pooling traffic cars) are reused or managed via object pooling (`POOL_SIZES`).
- **Input Handling**: Keyboard listeners are bound inside `GameEngine` for smooth gameplay responsiveness alongside React state transitions.
