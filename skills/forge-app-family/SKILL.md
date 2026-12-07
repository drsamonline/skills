---
name: forge-app-family
description: The shape every app-* repository in this fleet shares: a landing page at docs/, the app itself at docs/play/index.html, web-kit.js and export-kit.js vendored beside it, five Node test harnesses and one build-apps workflow that turns the same source into an EXE and an APK. Use when adding an app-*, auditing one, or bringing an older app up to the current scaffold.
metadata:
  title: "Forge app family — the app-* scaffold"
---

# Forge app family — the app-* scaffold

52 repositories named `app-*` are one program shape repeated: a landing page, one offline app, two vendored
kits and a test suite that has to pass before the EXE and the APK are built. Measured 2026-12-07: 51 of the 52
carry `docs/play/index.html`, 50 carry `.github/workflows/build-apps.yml`, 46 vendor `docs/play/web-kit.js`,
and 37 carry all five test files.

## When to use

- Creating a new `app-*` repository, or auditing an existing one against the family.
- An app's CI is green but the page 404s its own runtime, or the release has no EXE/APK attached.
- Deciding whether a change belongs in the app or in `web-kit` / `export-kit`.

## Method

1. **Layout.** Landing page at `docs/index.html` (served by Pages, `.nojekyll` present); the app at
   `docs/play/index.html` with `app.js` and any engine file beside it; `manifest.webmanifest`, `sw.js`,
   `icon-192.png`, `icon-512.png` in the same folder; `PAGES.json` at the root.
2. **Kits.** Load `web-kit.js` then `export-kit.js` with plain `<script src>` tags next to the page. Both are
   one file, no build step, and work from `file://`.
3. **`package.json`.** `private: true`, licence `PolyForm-Noncommercial-1.0.0`, and scripts that are just the
   test runners: `self-tests`, `page-smoke`, `ui-tests`, `failed-save`, `page-render`. `jsdom` is the only
   devDependency, and CI installs it with `npm install --no-save jsdom`.
4. **The five harnesses.** `tests/self-tests.js` asserts the engine's must-nots and the spec's "done means";
   `tests/page-smoke.js` proves every local `src`/`href` resolves to a file on disk and nothing points
   off-origin; `tests/ui-tests.js` drives the page in jsdom and asserts it is wired to the engine;
   `tests/failed-save.js` runs the app with storage blocked; `tests/page-render.js` checks the render.
5. **CI.** `.github/workflows/ci.yml` runs self-tests, then page-smoke, then the jsdom UI tests.
   `build-apps.yml` hands the same source to `app-builder`, which produces `<app>-portable.exe` and
   `<app>.apk` and attaches both to a release.
6. **README.** A card SVG between `<!-- visual:start -->` and `<!-- visual:end -->`, links to the demo, the
   landing page and the release, the plan row in `forge` → `QUEUE/PLAN.json`, the licence, the sponsor block,
   and a Status table with four rows: **Built**, **Release**, **Not built**, **Untested**.

## Key files

- `docs/play/index.html`, `docs/play/app.js` — the app.
- `docs/play/web-kit.js`, `docs/play/export-kit.js` — vendored kits.
- `docs/play/sw.js`, `docs/play/manifest.webmanifest` — install and offline cache.
- `tests/{self-tests,page-smoke,ui-tests,failed-save,page-render}.js` — the five harnesses.
- `package.json`, `.github/workflows/ci.yml`, `.github/workflows/build-apps.yml`, `PAGES.json`.
- `BUILD-PROMPT.md` — the brief the app was built from (present in 36 of the 52).

## Gotchas

- **The kits are copies, not dependencies.** 61 apps fleet-wide carry the same `web-kit.js` build, version
  `0.1.0`, while the kit repository is at `1.1.0`; 49 carry `export-kit.js` `1.0.0` while the kit is `2.0.0`.
  Upgrading a kit means editing every copy, and nothing warns you.
- **`page-smoke` exists because a scaffold once shipped with its kits in the wrong folder**: the page 404'd its
  own runtime and the build stayed green.
- **15 of the 52 apps do not have all five harnesses** (`app-endpoints`, `app-jacquard`, `app-clip-loom` and
  others carry one or none), so a green CI there proves less than it looks.
- **"Not built" and "Untested" are part of the deliverable.** `app-argue`, for example, says on the page and in
  the app that the counterparty is a bundled script, not a model, and that voice practice is untested.
- **The plan row is an external fact.** It points at a row in `forge` → `QUEUE/PLAN.json`; renumbering the
  plan silently breaks it.

## Source projects

- [app-argue](https://github.com/drsamonline/app-argue) — rehearsal against a scripted counterparty; the
  Status table and the five-harness suite at their most complete.
- [app-calm-room](https://github.com/drsamonline/app-calm-room), [app-attention](https://github.com/drsamonline/app-attention) — the same scaffold on a different subject.
- [app-builder](https://github.com/drsamonline/app-builder) — the EXE and APK builder the workflow calls.
- [web-kit](https://github.com/drsamonline/web-kit), [export-kit](https://github.com/drsamonline/export-kit) — the two vendored kits.
