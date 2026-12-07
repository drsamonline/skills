---
name: apex-webgpu-open-world
description: APEX: a browser open-world superpower simulation whose terrain is generated in Rust and streamed from a seed, whose physics runs in a Web Worker on Rapier, and whose shaders are written once in TSL and compiled to both WGSL and GLSL. Use when adding a system to APEX, or when a Three.js project needs the seeded-world, worker-physics and renderer-fallback pattern.
metadata:
  title: "APEX — seeded open world on WebGPU, Rust/WASM and a worker"
---

# APEX — seeded open world on WebGPU, Rust/WASM and a worker

Batch 1 of 7 is playable. Terrain is seeded fBm in Rust behind a quadtree with LOD skirts and a floating origin
at 4 km; physics runs in a worker on Rapier; one TSL shader compiles to WGSL and GLSL; audio is synthesised at
runtime with no samples.

## When to use

- Adding a system (mission, power, NPC behaviour, weather) to APEX.
- Building a browser world that must be reproducible from a seed and reconcile against a second copy of itself.
- Choosing a renderer path: WebGPU node, WebGL2 node fallback, or classic WebGL as a last resort.

## Method

1. `npm run dev` (Vite) for the dev server; `npm run build` is `tsc --noEmit && vite build`, so a type error
   stops the build.
2. `npm run build:wasm` compiles `crates/` to WASM before a browser run that needs terrain, AI or netcode.
3. Keep the split: `crates/apex-core`, `apex-terrain`, `apex-ai`, `apex-net` own the deterministic logic;
   the TypeScript side renders and drives.
4. Test at four levels: `npm test` (TypeScript), `npm run test:browser` (Chrome), `npm run test:progression`,
   `npm run test:resilience` (blocked storage, missing WASM, no WebGL), and `cargo test --manifest-path
   crates/Cargo.toml` for Rust.
5. Measure with the scripts, not by eye: `bench-ocean.sh`, `bench-chunk.sh`, `bench-ai.sh`, `smoke.mjs`,
   `stream-test.mjs`. `docs/METRICS.md` holds the numbers and how each one is reproduced.
6. Record a decision in `docs/DECISIONS.md` before changing an architecture choice; `docs/STATE.md` is the
   one-page state of the build and is the first thing to update.

## Key files

- `crates/{apex-core,apex-terrain,apex-ai,apex-net}/` — the Rust half, one crate per concern.
- `index.html`, `play.html` — landing page and the game.
- `scripts/` — `build-wasm.sh`, `test-browser.mjs`, `test-progression.mjs`, `test-resilience.mjs`,
  `bench-ocean.sh`, `bench-chunk.sh`, `bench-ai.sh`, `smoke.mjs`, `stream-test.mjs`.
- `docs/` — `STATE.md`, `METRICS.md`, `DECISIONS.md`, `ABI.md`, `BLUEPRINT.md`, `PROGRESS.md`, `MINING.md`.
- `package.json` — every test and bench entry point.

## Gotchas

- **There is no GPU in the build environment.** Every run reports `No available adapters` and renders through
  SwiftShader, a software rasteriser, so frame rate on real hardware is not measured — the repo says so
  plainly rather than quoting a number it cannot check.
- **GPU compute ocean is not done.** A compute path cannot be executed or compared in that environment, so it
  was left unwritten rather than shipped unverified.
- **Per-instance culling was dropped on purpose.** `@three.ez/instanced-mesh` throws under the node renderer;
  stock `InstancedMesh` submits 630 instances for nothing, which is cheaper than the workaround.
- **The netcode is a loopback harness**, not a hosted shard: two cores in one process with simulated latency,
  and a transport interface with one implementation. No delta world sync exists.
- **Rust and TypeScript must agree numerically.** `__APEX.parity()` in the console is the check; the terrain
  and physics agreement is `feetError` from the stream test.

## Source projects

- [APEX](https://github.com/drsamonline/APEX) — every fact above is from its README, `docs/STATE.md`,
  `docs/METRICS.md` and `package.json`.
