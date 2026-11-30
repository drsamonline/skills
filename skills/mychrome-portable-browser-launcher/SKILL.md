---
name: mychrome-portable-browser-launcher
description: A portable Windows browser launcher written in AutoIt — resolve a browser version from its own feed, download it in segments with resume, test the package with 7z, extract and normalise whatever shape the vendor shipped, verify the executable exists, then swap it into place beside the launcher. No installer, no registry, no admin rights; delete the folder to uninstall. Use when a Windows app has to fetch and run a browser without touching the machine it runs on.
metadata:
  title: "MyBrowser — portable browser launcher"
---

# MyBrowser — portable browser launcher

A single AutoIt executable that downloads a browser, unpacks it beside itself and
runs it with its own profile. The value is in the staging: **resolve, download,
extract, normalise, verify, swap** are separate stages because each one fails
differently, and a launcher that reports "the package is corrupt" is worth more
than one that reports "extraction failed".

## When to use

- You need a browser on a machine you cannot install software on: no admin
  rights, no registry writes, nothing left behind after the folder is deleted.
- You are writing a Windows launcher that has to survive vendor packaging
  changes and feed outages.
- You want the portable-app discipline — self-contained folder, own profile,
  offline-capable — applied to a browser rather than an app.

## Method

1. **Resolve the version from the vendor's own feed.** Chrome for Testing's JSON,
   Chromium's `LAST_CHANGE`, Brave's release ZIP, Firefox's
   `download.mozilla.org`, Edge's CDP API. Prefer Chrome for Testing over the
   Omaha installer: a direct ~170 MB ZIP per channel against a 536 MB
   uncompressed installer that has to be unpacked.
2. **Keep a fallback per source.** Chrome falls back to Omaha, Brave to its own
   Omaha endpoint. A vendor feed outage should degrade, not fail.
3. **Download in segments, with resume.** Three threads, resume, proxy-aware,
   writing to `App\~update\installer.exe`.
4. **Test the package before trusting it.** `7z t` for integrity, then `7z x`
   into `App\~update\`.
5. **Normalise whatever shape arrived.** Chrome for Testing ships
   `chrome-win64\`/`chrome-win32\`, Chromium `chrome-win\`, a Brave ZIP puts
   `brave.exe` at the root, installers land as `Chrome-bin\`, `chrome.7z`,
   `MSEDGE.7z` or `core\`. Detect the shape, then normalise into
   `App\~updated\` — `_ZIPBROWSERDIR()` covers any archive with the executable in
   one subfolder.
6. **Verify before the swap.** Refuse to apply an update if
   `App\~updated\<exe>` is missing.
7. **Swap, then clean.** Copy over the browser folder, inject optional
   GreenChrome/Chrome++ (off by default), then remove `~updated`, `~update`,
   `7z.exe` and `7z.dll`.
8. **Keep the GUI responsive without threads.** AutoIt has none:
   `_STARTTHREAD()` relaunches the same executable with
   `child_thread_by <hwnd> <function> <args>` and the parent polls a shared
   `DLInfo` variable; `ENDUPDATE()` and `_KILLTHREAD()` terminate by pid.

## Key files / entry points

- `src/MyBrowser.au3` — `UPDATECHROME()`, `GET_LATEST_CHROME_VER()`,
  `DOWNLOAD_CHROME()`, `INSTALLCHROME()`, `APPLYUPDATE()`.
- `resources/` — `7z.exe`, `7z.dll`, the optional GreenChrome files, `MouseInc`
  and `TabPlus` extras, with their licences in `licenses/`.
- `bucket/mybrowser.json`, `manifests/`, `update.txt` — the update metadata.
- `build/*.ps1` — build, smoke, desktop check, docs check, manifest update,
  release verification, Pages publish.
- `docs/ARCHITECTURE.md`, `docs/CODE-SIGNING.md`, `docs/MIRROR.md`,
  `docs/TRANSLATING.md`.

## Gotchas

- **The extract step is the fragile one.** Vendor packaging changes without
  notice — a ZIP one release, a self-extracting 7z the next. Keep the detection
  chain a list of shapes, never a single assumption.
- **The Omaha installer is not the cheap path any more.** It is much larger and
  needs unpacking; the direct ZIP is both smaller and simpler.
- **A partial tree must never be applied.** Verify the executable before the
  swap, and refuse if the tree is incomplete.
- **AutoIt "threads" are child processes.** State is shared by polling, not by
  memory, so every long operation has to publish its own progress.
- **Binaries are unsigned today.** The signing policy names SignPath Foundation
  as the publisher; do not claim a signature the build does not carry.

## Source projects

- [MyChrome](https://github.com/drsamonline/MyChrome) — the portable browser
  launcher (shipped as MyBrowser): download, unpack, run, delete the folder.
