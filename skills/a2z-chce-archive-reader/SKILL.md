---
name: a2z-chce-archive-reader
description: Read a ziptastic CHCE v8 `.dr` archive in the browser without decoding a payload — parse the header, walk the block offset table, verify every size and SHA-256 field, and report the ratio a user cares about, while saying plainly that decoding still needs the native engine. Use when a static page must inspect a compressed container it cannot decompress, or when a tool has to prove what it did and did not verify.
metadata:
  title: "a2z — the CHCE reader in the browser"
---

# a2z — the CHCE reader in the browser

a2z is the CHCE reader: it opens a `.dr` file, parses the stream, and reports
exactly what it did and did not prove. The encoder is a native C++20 binary with
codecs a browser does not have — rANS, BWT, PPMd, LZMA2, context mixing — and no
WebAssembly build ships, so the app does the half that is exact in JavaScript
and names the command for the other half.

## When to use

- A page has to inspect a binary container written by a tool it cannot run:
  header, block table, integrity fields, and nothing more.
- You want the "verify structure, not payload" pattern: a check that is honest
  about its own limit.
- You are choosing a compression path in a browser and need the three-layer
  rule — platform streams, a vendored library for what they cannot express,
  store as the floor.

## Method

1. **Parse the container from its own spec.** CHCE v8 header: `"CHCE"`,
   version, flags, three layer bytes, `original_size` and `true_size` varints,
   block count, CRC-32. Per block: mode, uncompressed size, compressed size,
   SHA-256, metadata, payload. Trailer: `"ZTIX"`, block count,
   SHA-256 of the manifest, a `u64` offset per block, `"ZTOX"`. Integers are
   unsigned LEB128 unless a fixed width is stated; fixed widths are
   little-endian.
2. **Report the ratio the user cares about.** `original_size` is the size
   *after* Layer 0; `true_size` is what the caller handed in, so the ratio is
   `fileBytes / true_size`.
3. **Check everything structural, decode nothing.** Block reachability, sizes
   adding up, manifest digest against the block headers. Then state the limit:
   whether a payload decodes to the right bytes needs `ziptastic d`.
4. **Choose compression in three layers.** Platform `CompressionStream` for
   gzip/deflate/deflate-raw (same bytes as the rest of the fleet); `fflate`
   vendored where a level, ZIP writing or ZIP reading is needed; store as the
   floor for input that is already compressed.
5. **Check the store rule instead of guessing it.** For an entry on the
   pre-compressed list at or under 4 MiB, compute both outcomes and keep the
   smaller with a 20-byte margin for the entry header. Above that the list
   stands. Record which entries were stored so a test can assert the rule.
6. **Run the work in a worker, with a real fallback.** `worker.js` does one job
   at a time with progress and a cancel that rejects; `engine.js` reports
   `available()` false when `file://` refuses to construct a worker and the same
   code runs on the main thread. The archive must be byte-identical either way —
   assert it.
7. **Keep the honesty surfaces.** No WASM claim, no "decompressed" wording, and
   a link to the commands that do the rest.

## Key files / entry points

- `dr-inspect.js` — the CHCE v8 reader: header, block table, integrity fields.
- `compression.js` — the three-layer engine choice and the measured store rule.
- `worker.js`, `engine.js` — worker protocol, progress, cancellation, fallback.
- `docs/ZIPTASTIC.md` — the byte layout and why the encoder is absent.
- `docs/COMPRESSION.md` — the pre-compressed list, the 4 MiB rule, the measured
  numbers.
- `scripts/measure-store-rule.js`, `scripts/cross-check.js`, `scripts/fuzz.js`,
  `scripts/perf-budget.js` — the checks behind those claims.

## Gotchas

- **A pre-compressed extension list is wrong in both directions.** A `.woff2`
  was being deflated for 0.1%; a PNG was being stored when it deflates by 2–8%
  because its own deflate is per scanline. Measure, do not classify.
- **`file://` refuses a worker.** The main-thread fallback is not optional; a
  slower page beats a page that does not work.
- **Two ratios exist in the format.** Reporting `original_size` as the input
  flatters the number; `true_size` is the one the user gave.
- **Structure verified is not content verified.** Say which one you did.

## Source projects

- [a2z](https://github.com/drsamonline/a2z) — the CHCE browser front end: the
  `.dr` reader, and the file work the tab can do exactly.
- [ziptastic](https://github.com/drsamonline/ziptastic) — the native engine whose
  format this app reads and whose decoder it links to instead of imitating.
