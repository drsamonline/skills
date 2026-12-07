---
name: nived-india-market-workspace
description: Nived: a static, browser-only market research workspace for Indian markets — NIFTY 50, SENSEX, Bank NIFTY and India VIX, a regime read from a year of daily closes, 24 shares and 9 funds with five-year scenario bands, walk-forward analog studies, a local call journal and CSV export. No build step, no server. Use when extending Nived, or when a data page must run from one JSON file with no API at runtime.
metadata:
  title: "Nived — a browser-only India market workspace"
---

# Nived — a browser-only India market workspace

A static, browser-only market research workspace for Indian markets. Plain HTML, CSS and JavaScript that GitHub
Pages serves directly: no build step for the page, no server, no runtime API.

## When to use

- Adding an index, a share, a fund or a study to Nived.
- Building a data page whose entire data layer is one shipped JSON file.
- Deciding how a statistical claim is worded on a page aimed at a non-quant reader.

## Method

1. Data is `data/market.json` — that file is the whole data layer. Refresh it with `npm run data`
   (`scripts/fetch-market.mjs`), then commit it; the page reads nothing else at runtime.
2. CSS is built: `npm run build:css` runs Tailwind into `assets/app.css` (`npm run watch:css` while working).
3. Code split: `boot.js` starts, `app.js` is the UI (panels, rows, saved assets, CSV export), `analytics.js` is
   the statistics (regime score, scenario bands, analog study). Keep statistics out of the DOM code.
4. Tests are `node --test`: `npm test`, or `test:unit` for `test/analytics.test.js` and `test:smoke` for
   `test/smoke.test.js`. `npm run lint` is eslint.
5. `npm run check:version` (`scripts/check-version.mjs`) is the version-consistency gate — bump the version
   everywhere it is asserted, not just in one file.
6. Fonts are self-hosted woff2, latin plus a rupee glyph subset — a page about ₹ that renders a missing glyph
   is the bug this avoids.

## Key files

- `index.html`, `app.js`, `analytics.js`, `boot.js`, `assets/app.css`.
- `data/market.json`, `scripts/{fetch-market.mjs,check-version.mjs}`.
- `test/{analytics.test.js,smoke.test.js}`, `eslint.config.js`, `package.json`.
- `manifest.webmanifest`, `404.html`, `robots.txt`, `icons/`, `og-image.png`.
- `AUDIT.md`, `ROADMAP.md`, `CHANGELOG.md`.

## Gotchas

- **The statistics are descriptive, not predictive.** The page calls them scenario bands, historical patterns
  and a regime read — a change that turns one into a forecast changes what the product claims.
- **One JSON file means one freshness stamp.** If `data/market.json` is stale, every panel is stale, and the
  page cannot tell; the fetch script and the commit date are the only provenance.
- **The saved-assets list and the call journal live in the browser**, not in the data file — clearing storage
  loses them, which is the intended trade for having no account.
- **Tailwind output is committed** (`assets/app.css`): editing HTML classes without running `build:css` ships a
  page whose styles do not exist.

## Source projects

- [Nived](https://github.com/drsamonline/Nived) — README, `package.json`, `AUDIT.md`, `ROADMAP.md`,
  `data/market.json`, `scripts/`.
