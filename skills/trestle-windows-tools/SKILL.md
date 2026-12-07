---
name: trestle-windows-tools
description: trestle: twelve Windows system-maintenance tools in one Rust workspace, sharing a single Win32 layer, two binaries per tool (CLI and GUI), no runtime, no installer and no telemetry, with every command documented in a capability matrix. Use when adding or auditing a Windows tool, or when a Rust project needs the workspace-plus-shared-UI layout.
metadata:
  title: "trestle — twelve Windows tools in one Rust workspace"
---

# trestle — twelve Windows tools in one Rust workspace

Twelve Windows maintenance tools in one Rust workspace. Two binaries each, no runtime, no installer, no
telemetry. One shared Win32 layer, one shared UI.

## When to use

- Adding a thirteenth tool, or a command to an existing one.
- Auditing what a tool actually does before running it — `docs/CAPABILITY-MATRIX.md` is the table.
- Reusing the layout for another Rust desktop toolkit: `common_ui` plus one crate per tool.

## Method

1. The workspace is `Cargo.toml` with members `common_ui`, `frame`, and one crate per tool (`ignite`, `medix`,
   `purge`, `servant`, `sonar`, `swift`, `titan`, `trim`, `unveil`, `uproot`, `vanish`), plus `trestle` and
   `trestle-gui` as the launchers. `rust-version` is 1.75, edition 2021.
2. Each tool crate carries `src/`, a `README.md` and its own `LICENSE`; the GUI is built on `common_ui`.
3. Every command gets a row in `docs/CAPABILITY-MATRIX.md` — what it changes and whether it is reversible.
   A command without a row is undocumented and does not ship.
4. `DISCLAIMER.md` and `PRIVACY.md` travel with the binaries; the landing page is `index.html` and the
   interface demo is `demo/index.html`.
5. `cargo build --release` in the workspace builds every tool; CI runs the same.
6. Record the change in `CHANGELOG.md` with the workspace version from `[workspace.package]`.

## Key files

- `Cargo.toml` (members, `[workspace.package]` version), `Cargo.lock`.
- `common_ui/src`, `frame/src` — the shared layer and the frame every tool sits in.
- `<tool>/src`, `<tool>/README.md`, `<tool>/LICENSE` — one crate per tool.
- `docs/{CAPABILITY-MATRIX.md,AUDIT.md,PLAN.md}`, `DISCLAIMER.md`, `PRIVACY.md`, `SECURITY.md`.
- `index.html`, `demo/index.html`, `databases/`.

## Gotchas

- **Windows x64 only.** `rust-version = 1.75` and Win32 calls throughout: nothing here builds or runs on Linux
  or macOS, so a CI matrix that tries is a false red.
- **The capability matrix is the trust surface.** The whole claim is "every command labelled with what it
  actually does"; a tool that changes something without a matrix row breaks the one promise the README makes.
- **Two binaries per tool is the shape** — a CLI for scripting and a GUI for the person at the machine. Adding
  a tool with only one of them makes it the odd one out.
- **No installer, no registry writes, no telemetry** — a new feature that wants any of the three is a change of
  product, not a change of code.

## Source projects

- [trestle](https://github.com/drsamonline/trestle) — `Cargo.toml`, README, `docs/CAPABILITY-MATRIX.md`,
  `DISCLAIMER.md`.
