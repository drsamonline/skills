---
name: build-a-patch-spec
description: Turn "this build works, that build is broken" into a SHA-256-locked patch specification, apply it in two phases so a bad spec cannot half-patch an application, and reverse it from a journal. Use when a byte-level fix is genuinely the smallest one, and when the result has to be auditable and reversible rather than a binary blob someone emailed.
metadata:
  title: "gentool — building and applying a patch spec"
---

# Building and applying a patch spec

Patching bytes is the last resort, not the first. When it is the right answer, the
spec is what makes it reviewable.

## When to use

- You have a working build and a broken one, and the difference is small.
- A compatibility fix needs an instruction changed and nothing else will do.
- You need a fix that can be reviewed in a pull request and reversed later.

If a manifest, an INI clamp or a load-time shim would work, use one of those
instead — they leave the vendor's binary untouched.

## Method

1. **Diff the two builds.**

   ```console
   python -m gentool_cli diff-pe C:\Builds\old.dll C:\Builds\new.dll --out spec.json --name app.dll
   ```

   The spec records the differing regions, **both** SHA-256 locks, and any
   relocation entries that must be cleared so ASLR cannot undo the patch.

2. **Read the spec before applying it.** It is JSON: file, regions
   `[offset, original_hex, replacement_hex]`, `clear_reloc_rvas`,
   `update_checksum`. If you cannot explain each region, do not apply it.

3. **Plan, then apply.**

   ```console
   python -m gentool_cli patch-pe C:\LegacyApp --spec spec.json --dry-run
   python -m gentool_cli patch-pe C:\LegacyApp --spec spec.json --apply
   ```

   Without `--apply` it validates, prints the plan and exits 1.

4. **Undo if it was wrong.**

   ```console
   python -m gentool_cli undo --last 1 --dry-run
   python -m gentool_cli undo --last 1
   ```

   Undo reads the journal, refuses to restore a file that has changed since, and
   never deletes anything.

## Why two phases

Validation is cheap; writing is not reversible by the time you notice. Phase one
checks every file, every hash and every region against what is on disk and
computes the result in memory. Phase two writes. A failure in phase one writes
nothing at all.

A half-patched application is worse than an unpatched one: it will not run, it may
not uninstall, and the vendor's next update may not apply.

## Key files

| File | What it does |
|---|---|
| `src/gentool/diff_pe.py` | Emits the spec from two binaries |
| `src/gentool/pe_patcher.py` | Validates, applies, rolls back, journals |
| `src/gentool/journal.py` | Before/after hash per write; `undo` reverses it |

## Gotchas

- **Both hashes are mandatory.** `orig_sha256` proves the file is the build the
  spec describes; `patched_sha256` proves the spec produces what it claims.
  Without the second, validation can pass and still write the wrong bytes.
- **Clear relocations, or ASLR wins.** A patched absolute address is undone when
  the image rebases. The spec's `clear_reloc_rvas` is not optional decoration.
- **A patched binary fails its signature.** Authenticode covers the bytes you
  changed. Prefer the manifest or the shim; if you must patch, re-sign.
- **Do not hand-edit a spec.** `clear_reloc_rvas` and `update_checksum` are easy to
  get subtly wrong, and the resulting hash mismatch is the guard catching you.

## Source projects

`drsamonline/GENTOOL` — `diff_pe.py`, `pe_patcher.py`, `journal.py`.
