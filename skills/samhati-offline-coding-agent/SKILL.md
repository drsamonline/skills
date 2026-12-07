---
name: samhati-offline-coding-agent
description: Samhati: a zero-dependency Python coding agent whose model is optional and never trusted with execution — a deterministic risk gate runs before every command, verification decides what "done" means, 26 languages are understood, and evals plus a secret store ship in the package. Use when extending Samhati, or when a tool must run model-written commands without trusting them.
metadata:
  title: "Samhati — a coding agent that never trusts its model"
---

# Samhati — a coding agent that never trusts its model

A coding agent whose model is optional, swappable and never trusted with execution. Zero dependencies, one
Python package, Python 3.9 to 3.13, no key, no account, no telemetry, and no network unless you ask for one.

## When to use

- Adding a capability to Samhati — a language, a diagnostic, a delegate, an eval.
- Designing any tool that will execute commands a model wrote: the risk gate and the verification step are the
  pattern to copy.
- Running the agent's own evals before claiming a change is good.

## Method

1. Install with `pip install -e .` (the console script is `samhati = samhati.cli:main`) or run `bin/samhati`.
2. Configure from `samhati.example.json`; the shape is enforced by `samhati.schema.json`. No model and no key
   is a supported configuration.
3. Keep the layers apart: `cli.py` parses, `agent.py` drives the loop, the **risk gate** classifies every
   command before it runs, `context.py` assembles what the model sees, `delegate.py` hands work off,
   `diagnostics.py` reports, `codemode.py` holds the code path, `cost.py` counts, `audit.py` records.
4. Secrets live in `.samhati/known-secrets.json`; a value found there must be redacted from anything the agent
   prints or sends.
5. Run the evals in `evals/` against `evals/baseline.json` before and after a change — the README reports
   8/8 and 433 tests, and the only honest way to keep those true is to run them.
6. `SECURITY.md` states the trust boundary; change it in the same commit as any change to the gate.

## Key files

- `samhati/{cli.py,agent.py,audit.py,context.py,delegate.py,diagnostics.py,codemode.py,cost.py,config.py,evals.py,eval_live.py}`.
- `samhati/data/`, `samhati/vendor/` — shipped inside the wheel.
- `evals/baseline.json`, `samhati.example.json`, `samhati.schema.json`, `pyproject.toml`, `bin/samhati`.
- `.samhati/known-secrets.json`, `SECURITY.md`, `AGENTS.md`, `CHANGELOG.md`.

## Gotchas

- **The package list is `include = ["samhati*"]` on purpose.** A hand-written list silently dropped
  `samhati/vendor` from the wheel once; adding a subpackage must not require remembering to list it.
- **The model is optional and untrusted.** Any feature that needs a model must still work, degraded and honest,
  with no key — and no code path may execute a model's output without the gate.
- **Zero runtime dependencies is a design constraint**, not an accident: Python 3.9 support and a bare install
  are the point.
- **Do not quote the README's test and eval counts as a measurement.** They are what the repo last recorded;
  re-run to make them true today.

## Source projects

- [Samhati](https://github.com/drsamonline/Samhati) — README, `pyproject.toml`, `SECURITY.md`, `samhati/`,
  `evals/baseline.json`.
