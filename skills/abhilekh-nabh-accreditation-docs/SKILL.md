---
name: abhilekh-nabh-accreditation-docs
description: Offline, print-ready accreditation documents for Indian hospitals — NABH 6th Edition, SHCO 3rd Edition and AYUSH 1st Edition — with the standards held as swappable JSON data packs, a hand-written A4 paginator that gives running headers and "Page X of Y", and a SHA-256 hash-chained audit log described as tamper-evident rather than immutable. Use when building compliance paperwork that has to print correctly on a hospital PC with no internet.
metadata:
  title: "Abhilekh — NABH accreditation documents"
---

# Abhilekh — NABH accreditation documents

Abhilekh turns a hospital's accreditation standard into a document: pick the
programme, fill the merge fields, choose a chapter, and print an A4 pack whose
pages are real elements rather than a browser's idea of a page. The standards
are data, the layout is owned, and the record of what changed is a hash chain
that says what it is.

## When to use

- You are producing Indian hospital accreditation paperwork — NABH 6th Edition,
  SHCO 3rd Edition, AYUSH 1st Edition — that must be generated and printed
  offline.
- You need a standards-driven document generator where the standard is a data
  pack, not code.
- You need A4 pagination with running headers and "Page X of Y" without a
  polyfill or a layout engine.

## Method

1. **Ask for the programme before the level.** HCO, SHCO, Entry Level and AYUSH
   are separate standard books with separate eligibility and cycles; a level
   dropdown produces documents written against the wrong book.
2. **Keep standards as JSON packs.** Each pack is `id`, `name`, `standard`,
   `effective`, `note` and `templates[]`. A new edition is a new file, not a code
   change — and `validatePack()` gates what is loaded.
3. **Paraphrase, never copy.** The pack carries element codes, your own
   summaries and your own evidence checklists. The standard's text is
   all-rights-reserved and must not ship in a public repository.
4. **Own the paginator.** Pages are elements at 210 × 297 mm with a fixed 257 mm
   body; blocks are appended one at a time and the body is asked whether it
   overflowed; a heading is appended with the block after it; a table is
   appended row by row with its `<thead>` cloned onto each new page; a final
   pass moves any heading that ended up last. Print works because
   `@page { size: A4; margin: 0 }` and each page is exactly A4.
5. **Store in IndexedDB with a memory fallback.** Three stores — `kv` for
   settings, `docs`, `audit`. If IndexedDB is missing or blocked, every call
   falls back to memory, `storageMode()` returns `memory`, and the home screen
   says so in a banner. A failed save is never reported as saved.
6. **Chain the audit log.** Each entry is
   `{at, action, target, detail, actor, prev, hash}` with
   `hash = sha256(canonical(entry without hash))`. Verification walks the chain
   and fails on a broken link or an altered payload.
7. **One classic script, not modules.** `docs/play/abhilekh.js` is a UMD module:
   `window.A` in the browser, pure parts exported in Node for the tests. ES
   modules do not load from `file://`, and a hospital PC with no server is the
   case this app exists for.
8. **Skip what a static page cannot do.** No eSign, no email, no Aadhaar:
   signatures are typed, stamped and locked with a hash; reminders are in-app
   and as a calendar file.

## Key files / entry points

- `docs/play/abhilekh.js` — the whole application in five sections: tokens,
  storage, render, paginate, views, plus ids/packs and boot.
- `docs/play/packs/*.json` — the standards as data.
- `docs/play/web-kit.js`, `docs/play/export-kit.js` — the vendored shared
  runtime and exporter.
- `tests/self-tests.js`, `tests/layout-tests.js` — the no-framework harness and
  the paginator's layout tests.
- `docs/DECISIONS.md` — the nine decisions (programme before level, no 5th
  Edition, packs as data, paraphrase, no eSign, tamper-evident, one script,
  hand-written paginator).
- `docs/REUSE.md` — what was taken from the rest of the estate, and what is
  queued.

## Gotchas

- **The 5th Edition is not built and should not be.** It closed to new and
  renewal applications on 31 December 2024 and to surveillance on 31 March 2025.
- **"Immutable" would be a lie in a browser.** The audit log is tamper-evident;
  the interface says so everywhere it appears.
- **ES modules do not load from `file://`.** That is why the modules are merged
  into one classic script.
- **No `fetch` anywhere.** The standard pack arrives as a script tag, which is
  what makes `file://` work.
- **A heading must never sit alone at the foot of a page**, and a table that
  cannot fit its first row moves with its heading.

## Source projects

- [abhilekh](https://github.com/drsamonline/abhilekh) — offline, print-ready
  accreditation documents for Indian hospitals.
