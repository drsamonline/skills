---
name: smlz-browser-archive-tool
description: Pack and unpack ordinary archives in a browser tab — ZIP and TAR write, TAR.GZ, GZIP and DEFLATE, format detection by magic bytes, CRC-32 verification and a SHA-256 manifest — on the platform's CompressionStream, with no upload, no server and no network at run time. Use when a page must read or write archives without an install, or when a browser tool has to say which container it cannot open and where to take it.
metadata:
  title: "smlz — the browser archive front door"
---

# smlz — the browser archive front door

smlz handles the wrappers people actually meet — ZIP, TAR, TAR.GZ, GZIP — on the
platform's own codec, and hands anything stronger to the tool that has it. It
ships none of the CHCE codecs: a browser cannot link them, and a weaker
JavaScript imitation would put a second, worse answer to the same question into
the fleet.

## When to use

- You need ZIP/TAR/GZIP reading or writing inside a page, with no install, no
  upload and no server.
- You are writing a browser file tool and need the rules that keep it honest:
  detect by content, verify digests, name what you cannot open.
- You want the measured limits of `CompressionStream` in front of you before
  promising a ratio.

## Method

1. **Detect by content, never by name.** `detect()` reads magic bytes: ZIP, TAR
   (`ustar` at offset 257), GZIP and the CHCE `CHCE` magic. A `.zip` that is
   really a gzip stream opens as gzip; a renamed `.dr` is still recognised.
2. **Use the platform codec.** ZIP deflate, TAR.GZ and GZIP all run through
   `CompressionStream` / `DecompressionStream`; `vendor/export-kit.js` supplies
   the ZIP writer and CRC-32. There is no level control — that is a property of
   the API, not an omission, and the app has no level selector because of it.
3. **Carry a digest.** Every ZIP entry's CRC-32 is checked on the way out and a
   mismatch aborts that entry; what is unpacked can be described by a SHA-256
   manifest, and that manifest travels inside the unpacked ZIP by default.
4. **Say when it cannot.** 7Z, RAR, XZ, Zstandard, bzip2 and CHCE are named with
   the reason and, where one exists, the tool that can open them.
5. **Contain the unpack.** Unpacked paths are sanitised so `..`, drive prefixes
   and control characters cannot escape the target folder.
6. **Enforce the ceilings.** 100 MB per file, 300 MB per selection, 250 MB
   unpacked.
7. **Test the claim, not the copy.** `browser-test.js` fails if any `script` or
   `link` points off the page's own origin; there is no upload path in the code
   to test.
8. **Measure before you promise.** `node tools/bench.js` builds its own
   deterministic corpus and rewrites the table in `docs/FINDINGS.md`
   (`--write`); the numbers are ratios, and the times are one run, not a
   benchmark.

## Key files / entry points

- `lib.js` — detection, ZIP/TAR/GZIP read and write, CRC-32 and SHA-256 manifest.
- `archive.js`, `app.js` — the pack/unpack surface and the view.
- `vendor/export-kit.js` — the vendored ZIP writer and CRC-32 the app builds on.
- `browser-test.js` — the same-origin assertion; `test-roundtrip.js`,
  `test-interop.js`, `test-fuzz.js` — round trip, third-party interop, fuzzing.
- `tools/bench.js` — the corpus and the generated table in `docs/FINDINGS.md`.
- `PROJECT_OVERVIEW.md` — the boundary table: what it is, is not, never does.

## Gotchas

- **`CompressionStream` has no level.** Text lands at roughly 11–24% of its size
  and noise at 100.0%; warn before packing a `.png`, `.zip` or `.gz`.
- **TAR is a container, not a compressor.** It is always slightly larger than its
  input because of the 512-byte headers.
- **ZIP deflate and GZIP land within a rounding of each other** — the same
  platform deflate; the container costs a header, not a ratio.
- **Never guess a format you do not know.** An unrecognised container is reported
  with its reason, not attempted.
- **The offline claim is tested, not asserted.** A single off-origin `script` or
  `link` fails the browser test.

## Source projects

- [smlz](https://github.com/drsamonline/smlz) — the browser front door of the
  CHCE family: ordinary archives in a tab, and an honest list of what it cannot
  read.
