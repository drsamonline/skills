---
name: nidhi-private-record-vault
description: A private record vault in the browser — records with folders, tags and [[links]] between them, sealed records encrypted with the fleet's crypto-kit envelope, offline search, and optional sync between two devices on your own Wi-Fi. The domain layer is pure functions over plain objects, so every rule is testable in Node with no browser, no storage and no server. Use when building a local-first notes or records store where the data has to stay a plain JSON object the user can export.
metadata:
  title: "NIDHI — the private record vault"
---

# NIDHI — the private record vault

NIDHI stores records: a title, a body, a folder, tags, two timestamps, and an
optional sealed envelope. `[[Title]]` in a body makes a link. Everything is a
plain JSON object — an export is the same object you would read out of storage —
so nothing is hidden in a binary format and nothing needs a server.

## When to use

- You are building a local-first notes, records or vault app where the record is
  the unit and the export must be readable JSON.
- You want a layered app whose rules are pure and fast to test, with a single
  view layer that touches the DOM.
- You need optional device-to-device sync without a cloud service, and a working
  export/import path when there is no host at all.

## Method

1. **Five layers, each talking only to the one below.** View (`src/app.js`, the
   only file that touches `document`), domain (`nidhi.js`, `suggest.js`,
   `cards.js`, `timeline.js`, `ledger.js`, `sync.js`), kits (`kits/*.js`),
   storage (web-kit's `Loom.storage`), transport (lan-kit, optional).
2. **Keep the domain pure.** No clock reads, no unrequested ids, no argument
   mutation: time and randomness arrive as parameters —
   `Nidhi.newRecord({title}, {id, clock})` — which is what makes the tests
   deterministic and lets the same merge function serve a file import and a LAN
   sync.
3. **Validate on the way in.** Title required, trimmed, capped at 200
   characters; body capped at 200 000; folder falls back to `inbox`; tags
   lowercased, de-duplicated, `#` stripped, at most 32 of 40 characters;
   `created` set once and never moved, `updated` rewritten on every save.
4. **Seal what should be sealed.** A sealed record keeps `body` empty and holds
   crypto-kit's base64 envelope in `cipher` (version, iterations, salt, iv,
   ciphertext).
5. **Ship two forms of the same page.** `play/index.html` is the readable form
   with one tag per module; `dist/index.html` is the same page with those files
   inlined by `tools/build.py`, for handing to someone as a single artefact.
   Edit `src/` or `play/`, then build — never hand-edit `dist/`.
6. **Make sync optional.** A browser cannot accept an incoming connection, so
   `tools/sync-host.js` is the listener: about 120 lines, no dependencies, stores
   nothing, started with a PIN. Export on one device and import on the other
   still works with no host at all; it is slower and asks per conflict.
7. **Test the rules, not the DOM.** `tests/` runs in Node against `src/`, with
   `tools/` holding build, integrity, snapshot, sync host and the test runner.

## Key files / entry points

- `src/nidhi.js` — record creation, validation, `touch()`, merge rules.
- `src/app.js` — the view layer and the four views.
- `kits/search-kit.js`, `srs-kit.js`, `case-kit.js`, `crypto-kit.js`,
  `lan-kit.js`, `lan-host.js`, `ml-kit.js`, `lm-kit/`, `web-kit.js` — the
  vendored fleet kits, unmodified, each with its own `LICENSE.*` in `kits/`.
- `tools/build.py` — inlines `play/` into `dist/index.html`.
- `tools/sync-host.js` — the LAN listener.
- `docs/ARCHITECTURE.md`, `docs/DATA.md`, `docs/SYNC.md`, `docs/DEVELOPING.md`.

## Gotchas

- **`dist/index.html` is generated.** Edit `src/` or `play/index.html` and run
  the build; a hand edit is lost on the next run.
- **Kits are vendored unmodified.** A fix belongs in the kit repo, not in the
  copy — otherwise the copy drifts from every other app that uses it.
- **`created` is set once.** `touch()` refuses to change it; a merge must respect
  the earlier of the two.
- **A record that fails `isDoc()` is counted, not silently dropped** on import.
- **Sync needs a listener.** Two browsers cannot open a socket to each other;
  without the host, use export/import.

## Source projects

- [NIDHI](https://github.com/drsamonline/NIDHI) — the private record vault:
  records, folders, tags and links, offline, with optional LAN sync.
