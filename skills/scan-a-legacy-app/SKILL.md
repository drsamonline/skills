---
name: scan-a-legacy-app
description: Diagnose why a legacy Windows 32-bit application misbehaves on Windows 10/11 — classify every binary by header, find the risk imports, dialog templates and off-screen INI keys, then rank the findings so the smallest fix comes first. Use when an old app opens off-screen, freezes on a dialog, or refuses to start, and you need the cause rather than a guess.
metadata:
  title: "gentool — scanning a legacy app"
---

# Scanning a legacy app

A legacy Windows app fails in a small number of repeatable ways. The job is not to
guess which one; it is to make the evidence say it.

## When to use

- A Windows 7-era application misbehaves on Windows 10 or 11 and nobody knows why.
- You need a compatibility report for a ticket, a client, or a migration decision.
- You are about to fix something and want a before-picture to diff against after.

## Method

1. **Scan the folder, not the executable.**

   ```console
   python -m gentool_cli scan C:\LegacyApp --format json > before.json
   ```

   It classifies every binary by header (PE32/PE32+/NE/DOS/LE-VxD), parses
   imports and risk APIs, walks `RT_DIALOG` templates, and reads INI files.

2. **Read the "could not be read" count first.** If it is not zero, those files
   were *not* analysed and a low finding count is not a clean bill of health.
   `--strict` makes the exit code reflect that.

3. **Rank by fix cost, not by severity.** The report's severity is about the
   symptom. The order that matters is:

   | Order | Fix | Touches the binary |
   |---|---|---|
   | 1 | clamp an INI key | no |
   | 2 | write a manifest | no |
   | 3 | registration-free COM | no |
   | 4 | shim at load time | no |
   | 5 | patch bytes | yes |

4. **Confirm the cause, not just the pattern.** An off-screen INI key is a cause.
   An `EnableWindow` import is a *risk* — check it with `verify-ui` before
   claiming it is the cause.

5. **Keep the report.** `scan-diff before.json after.json` later is what proves a
   fix worked, and it is the only honest way to say "fixed".

## Key files

| File | What it does |
|---|---|
| `src/gentool/scanner.py` | Classification, risk imports, dialog templates, INI keys |
| `src/gentool/dep_resolver.py` | Missing VB6/MFC/VC++ runtime table |
| `src/gentool/report.py` | One finding model behind text/JSON/SARIF/MD/HTML |

## Gotchas

- **A key ending in `x` or `y` is not a coordinate.** `Delay=5000`, `Key=7000`,
  `SizeX`, `MaxY` are not window positions. Only known key names are reported.
- **`DOS_MZ` is usually correct, not a parse failure.** It means `MZ` with no
  NE/LE/PE header — a genuine DOS binary that cannot run on 64-bit Windows.
- **`scan` exits 0 when it finds problems.** That is deliberate for scripts. Use
  `--strict` in CI to get exit 1.
- **A clean scan is not a clean app.** The patterns covered are specific. A crash
  with no visible window needs `triage-dmp`.

## Source projects

`drsamonline/GENTOOL` — `scanner.py`, `report.py`, `dep_resolver.py`.
