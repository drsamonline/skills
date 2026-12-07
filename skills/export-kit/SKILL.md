---
name: export-kit
description: One zero-dependency file that turns bytes into a download, a Blob, a CSV, a store-only ZIP or a deflated one, working from file:// as well as Pages — and, from 2.0.0, carries the gzip/deflate names `compress-kit` used to export, so no app hand-rolls a save dialog, a ZIP writer or a compressor again.
metadata:
  title: "Export kit — getting files off the device"
---

# Export kit — getting files off the device

Every single-file app was re-implementing the same thing: `Blob` → `URL.createObjectURL` → a hidden anchor → click. And one app hand-wrote a ZIP. This kit is that code once: `save()` for a download, `toBlob()`/`blobUrl()` for the primitives, a store-only `zip()` with `crc32`, a compressing `zipCompressed()` (2.0.0), and a CSV writer that unions the columns it is given. Version 2.0.0 absorbed `compress-kit`: `gzip`, `gunzip`, `deflate`, `inflate`, `deflateRaw`, `inflateRaw`, `compressString`, `decompressString`, `compressionAvailable`, `compressionRatio`, `human`, `toBase64` and `fromBase64` are all `Export.*` names now.

## When to use

- An app needs to save text, JSON, CSV or binary to the user's device.
- You need a ZIP without a dependency and without compression.
- You are writing a table export and want one header row across heterogeneous rows.

## Method

1. Load `export-kit.js` as a plain script; it attaches `Export` to the global and also exports for Node (`module.exports`).
2. Use `Export.save(data, filename, mime)` for a download, or `toBlob()`/`blobUrl()` when you need the primitive.
3. Use `Export.zip(files)` for a store-only archive — it writes the central directory and CRC32 itself, so there is nothing to install. When size matters, use `Export.zipCompressed(files)` / `Export.saveZipCompressed(name, files)`: method 8 (deflate-raw) per entry, keeping whichever of stored/deflated is smaller so a tiny file never grows. It is async, because deflate is.
4. Use the CSV helper for tabular export; it builds the header from the union of keys, so a sparse row does not shift the columns.
5. Test with `node test-node.js` and keep the worked demo at `demo/index.html`; the README's "Verified" section records what was actually exercised.

## Key files / entry points

- `export-kit.js` — the whole kit.
- `demo/index.html` — the worked example.
- `test-node.js` — the Node-side tests.

## Gotchas

- `URL.createObjectURL` leaks until revoked; a long-lived page that exports repeatedly must revoke.
- `zip()` is still store-only, and it stays synchronous. Compression lives in `zipCompressed()`/`saveZipCompressed()`, which are async — say which one you used, or someone will wonder why the file is large.
- **Compression needs Compression Streams.** `Export.compressionAvailable()` is the check; when it is false the compressor names are still exported and the store-only path still works, which is the behaviour an offline app has to survive.
- **Most vendored copies are a generation behind.** Measured 2026-12-07: `export-kit.js` is vendored in 53 repos in two builds, and 49 of them are the same `1.0.0` copy — which has neither `zipCompressed` nor any of the absorbed `compress-kit` names. The kit repository is at `2.0.0`.
- CSV cells containing a quote, comma or newline need escaping; a naive join produces a file that opens wrong.
- A download triggered without a user gesture is blocked by some browsers; keep the call inside the click handler.

## Source projects

- [export-kit](https://github.com/drsamonline/export-kit) — the save/zip/csv primitives and the store-only ZIP writer.
