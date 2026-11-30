---
name: taskmeet-decision-ledger
description: Turn a meeting note into a numbered decision ledger — capture to an inbox, a phrase-matching lens proposes decisions and actions, every decision keeps the follow-ups that hold it up, its supersession chain and a check-in health, and the vault exports as Markdown, CSV, ICS or JSON. Use when building a private decision log, a meeting-to-action tool, or any offline app whose unit is a recorded decision rather than a note.
metadata:
  title: "TaskMeet — the decision ledger"
---

# TaskMeet — the decision ledger

TaskMeet treats a meeting as raw material and a **decision** as the product: a
numbered record with a status, a date, a source note, a body and metadata
(confidence, health, review date, what it supersedes). Actions are not free
floating — each one carries the `decisionId` it holds up, so a decision can be
read together with its follow-through.

## When to use

- You are building a decision log, a meeting-to-action tool, or an ADR-style
  register that has to work offline with no account.
- You want the capture → review → decision/action flow rather than a notes app
  with tags.
- You need one state object that survives undo, cross-tab edits and restore, and
  that exports to formats other tools can read.

## Method

1. **One state object, one write path.** All vault state lives in `app.js` and is
   persisted to `localStorage` under `taskmeet-vault-v1` (mirrored to a legacy
   key). `save()` is the only write path: it invalidates the search index,
   mirrors the legacy key, records the last saved payload and re-renders stats.
   Any new mutation goes through it.
2. **Shape decisions as arrays with fixed positions.** A decision is
   `[id, title, status, recorded, source, body, meta]` — position carries
   meaning, and `meta` is an object holding `confidence`, `health`, `reviewDue`,
   `supersedes`, `supersededBy`, `sourceNoteId` and `alternatives`.
3. **Capture first, decide second.** A capture lands in `inbox` as
   `{id, text, type, date, capturedAt}`. A review sheet then promotes it to a
   decision (status Proposed) and to tasks, with owner and due date parsed out of
   the action sentence (`action-parse.js`).
4. **Keep the chain visible.** A decision shows what it supersedes and what
   superseded it, its follow-through (tasks with that `decisionId`) and a
   check-in (health, review date). Nothing is deleted to "resolve" it.
5. **Snapshot before every destructive change.** Call `remember(label)` before
   mutating; `undo.js` is a serialised, capped snapshot stack. A mutation without
   a snapshot is unrecoverable.
6. **Invalidate the index on save.** The inverted index (`search-index.js`) is
   stored in IndexedDB keyed by a vault fingerprint (`search-store.js`); a stale
   index answers questions about a vault that no longer exists.
7. **Export from the vault, not from a view.** `markdown.js` writes front matter
   plus prose per decision into a ZIP (`vendor/jszip.min.js`), `ics.js` writes
   RFC 5545 reminders both ways, `format.js` writes CSV and the JSON backup, and
   restore diffs before it replaces anything.
8. **Hold the offline invariants.** Nothing loads from another origin (the test
   asserts it), every interpolated string goes through `escapeHTML`, colours come
   from CSS tokens rather than hex, and `sw.js`'s `CACHE` bumps together with
   every `?v=` asset change.

## Key files / entry points

- `docs/play/js/app.js` — state, render, every event handler; the only file that
  owns the vault.
- `docs/play/js/search-index.js`, `search-store.js` — inverted index and its
  IndexedDB persistence.
- `docs/play/js/undo.js`, `vault.js` — snapshot stack; which storage key wins.
- `docs/play/js/markdown.js`, `ics.js`, `format.js` — Markdown/ZIP, ICS read and
  write, CSV/quota/id helpers.
- `docs/play/js/action-parse.js`, `microgpt.js` — owner and due date out of a
  sentence; the phrase-matching lens.
- `tests/test.mjs` — the suite that also checks the service-worker precache list
  against the files on disk.
- `docs/ARCHITECTURE.md` — shape, state table, flows and the invariant table.

## Gotchas

- **`state` may be reassigned, never replaced by reference elsewhere.** Undo and
  cross-tab adoption assign a fresh object; closures read the binding.
- **A new JS/CSS file must be added to the `sw.js` precache list and to the
  test's `onDisk` list** — the test fails when they drift apart.
- **Fixed-position arrays are fragile.** Appending a field to a decision means
  touching every index that reads it; `meta` is where new fields belong.
- **Contrast is per theme.** There are eight themes, five dark: filled surfaces
  take their label from `--color-primary-contrast`, accent surfaces from
  `.on-accent`. A fixed white measures about 1.9:1 on the night accent.
- **The lens is phrase matching, not a model.** `microgpt.js` matches phrases; it
  does not summarise, and the interface should not imply that it does.

## Source projects

- [TaskMeet](https://github.com/drsamonline/TaskMeet) — the decision ledger
  itself: notes in, numbered decisions out, with the follow-ups that hold them up.
