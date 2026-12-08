---
name: extract-an-is6-installer
description: Unpack an InstallShield 5/6 installer from its data1.hdr + data1.cab volumes, verifying every file against the MD5 recorded in the header, and refusing the two things that bite — a header that lies about how far an entry expands, and an entry path that escapes the output folder. Use when an old installer will not run on modern Windows and you need its payload rather than its setup program.
metadata:
  title: "gentool — extracting an InstallShield 6 installer"
---

# Extracting an InstallShield 6 installer

The setup program will not run, but the payload is intact. Reading the cabinet
directly gets you the files without executing anything.

## When to use

- An InstallShield 5/6 installer fails on Windows 10/11 with a 16-bit loader error.
- You need to repackage the payload as an x64 installer that does run.
- You want to prove an installer's contents before trusting it.

## Method

1. **List before extracting.**

   ```console
   python -m gentool_cli is6-list D:\Setup\Disk1
   ```

   Reads `data1.hdr`, walks the directory table and file descriptors, and reports
   each entry with its volume, sizes and recorded MD5.

2. **Verify without writing.**

   ```console
   python -m gentool_cli is6-extract D:\Setup\Disk1 --out C:\Extracted --dry-run
   ```

   A dry run decompresses and MD5-checks every entry. It writes nothing — not even
   the output folder.

3. **Extract.**

   ```console
   python -m gentool_cli is6-extract D:\Setup\Disk1 --out C:\Extracted --apply
   ```

   Without `--apply` it plans and exits 1. That gate exists because this
   overwrites files in a folder you named.

4. **Check the count.** The result reports extracted, verified and skipped. A
   mismatch between verified and extracted is a corrupt cabinet set, not a bug —
   copy the media again.

## The format, in one paragraph

`data1.hdr` starts with `ISc(`, then a cabinet descriptor of 20 little-endian
DWORDs at a recorded offset. Descriptor slot 3 points at the file table; slots 7,
9 and 10 are directory count, directory-table size and file count. Each file
descriptor is `0x57` bytes: flags (bit 2 = deflate), expanded size, compressed
size, data offset, then an MD5 at `+0x1A`, a name offset and a directory index.
Compressed entries are a sequence of `<uint16 length><raw deflate>` chunks.

## Key files

| File | What it does |
|---|---|
| `src/gentool/is6_cab.py` | Header parse, chunked inflate, MD5 verify, safe extract |
| `src/gentool/recipes.py` | `wincompat.ini` rendering for the rebuilt app |

## Gotchas

- **A header can lie about its size.** Decompress with `max_length` bounded by the
  declared expanded size. Without that cap, a few KB of deflate can expand to
  gigabytes before the size check runs. This was a real vulnerability here.
- **A header can lie about its counts.** Sanity-check `file_count` and
  `dir_count` against what the file can hold before walking anything.
- **An entry path can escape.** Resolve the destination and check
  `is_relative_to(out_root)` before writing. Check the *resolved* path, so a
  pre-existing symlink inside the output folder is caught too.
- **`data1.hdr` alone is not enough.** The volumes (`data1.cab`, `data2.cab`, …)
  are named by volume id in each descriptor; a partially-copied Disk1 folder
  produces confusing MD5 mismatches.

## Source projects

`drsamonline/GENTOOL` — `is6_cab.py`. The same guards are used by `unpackers.py`
for ZIP and SFX archives.
