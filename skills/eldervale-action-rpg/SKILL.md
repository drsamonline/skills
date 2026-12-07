---
name: eldervale-action-rpg
description: Ashes of Eldervale: a third-person low-poly action RPG in a browser tab — Three.js r160, TypeScript and Vite, every tree, bone and sound effect generated or bundled in-repo, with a save schema, a level editor, a documentation site and an itch.io packager. Use when working in eldervale, or when a browser game needs a zero-external-asset build with budgets.
metadata:
  title: "Ashes of Eldervale — an asset-free action RPG"
---

# Ashes of Eldervale — an asset-free action RPG

A third-person low-poly action RPG that runs in a browser tab: sword, sprint, quest, save. Three.js r160,
TypeScript and Vite, with every tree, bone and sound effect generated in code or bundled in the repository.

## When to use

- Adding a system to `eldervale` — combat, quest, save, HUD, world generation.
- Setting up a browser game that must ship with **zero external assets** and a stated budget.
- Building the docs site or the itch.io package for a game repo.

## Method

1. `npm install`, then `npm run dev`. `npm run build` is `tsc --noEmit && vite build`, so types gate the build.
2. Tests: `npm test` (vitest), `npm run test:coverage`, and `npm run test:e2e` (`tests/e2e/smoke.mjs`, puppeteer).
3. Keep the tree as it is: `game/` is the built site (`game/index.html` + `game/src`), `editor/` is the level
   editor (`index.html`, `structures.json`), `documentation/` is the docs site source.
4. `npm run docs:build` (`tools/build_docs.mjs`) rebuilds the documentation site; `npm run package:itch`
   (`tools/package_itch.mjs`) produces the itch.io package.
5. When you add a file that came from outside, record it in `assets/CREDITS.md` — that file is how "zero
   external assets" stays true.
6. Read `documentation/architecture.md` before changing the loop and `documentation/save-schema.md` before
   touching persistence; `documentation/localisation.md` owns strings, `documentation/performance.md` the
   budget.

## Key files

- `game/index.html`, `game/src/` — the game.
- `editor/index.html`, `editor/structures.json` — the level editor.
- `documentation/{architecture.md,save-schema.md,performance.md,localisation.md,itch.md}`.
- `assets/{CREDITS.md,models,textures,audio,hero.png}`.
- `tools/{build_docs.mjs,package_itch.mjs}`, `tests/e2e/smoke.mjs`.
- `AGENTS.md`, `PLAN.md`, `ROADMAP.md`, `ENHANCEMENTS.md`.

## Gotchas

- **The budget is the contract.** The README states ~300 KB gzipped and ~60 of 150 draw calls; a feature that
  blows either is a regression even if it works.
- **`eldervale-itch.zip` is committed at the root** — a packaged build in the tree, not a source file.
- **Generated geometry and generated audio are the point.** Replacing a generated tree with a downloaded model
  breaks the zero-external-assets claim in the README and in `assets/CREDITS.md`.
- **The save schema is documented** in `documentation/save-schema.md`; a field added in code and not there is a
  schema the next person cannot migrate.

## Source projects

- [eldervale](https://github.com/drsamonline/eldervale) — README, `package.json`, `documentation/`,
  `assets/CREDITS.md`, `AGENTS.md`.
