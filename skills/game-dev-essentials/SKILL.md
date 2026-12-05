---
name: game-dev-essentials
description: One entry point for all 80 game-development skills: detect the engine from project files, then load only the engine, discipline, genre and workflow skills the request needs. Use when starting or resuming game work, when the right skill is not obvious from the wording, or when you want the whole set at a glance.
license: Apache-2.0
metadata:
  title: "Game-dev essentials — the whole gamedev skill set, routed"
  origin: "gamedev-skills/awesome-gamedev-agent-skills"
  upstream-path: "router/references/routing-table.md"
  upstream-commit: "523eb36"
  upstream-version: "2.0.0"
  category: "game-dev"
---

# Game-dev essentials — the whole set, one entry point

All 80 game-development skills from
[gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) at v2.0.0 (commit `523eb36`), refreshed into
this repository and routed from one place: 16 Godot, 9 Unity,
6 Unreal, 1 Ebitengine,
12 other-engine skills, 6 web-engine skills,
15 cross-engine disciplines, 9 genres and
5 workflows, plus the `router`.

## When to use

- Use when starting or resuming game work and you need to know **which** of the game-dev skills to
  load, rather than loading all 80.
- Use when a request touches a game project and the right skill is not obvious from the words
  ("why does my player fall through the floor", "the build is 300 MB", "make it feel better").
- Use when you want the whole set at a glance: this skill is the index, the individual skills carry
  the method.

**When *not* to use:** once you know the skill you need, read that skill and stop using this one.
For the full detection algorithm and the composition rules in detail, read `router`.

## Method

1. **Detect the engine from files, never from the wording.** Exactly one engine per project.
   Scan in this precedence order and stop at the first match.
2. **Detect the version** before using version-sensitive APIs: feature tags in `project.godot`,
   `ProjectSettings/ProjectVersion.txt`, `EngineAssociation` in the `.uproject`, `package.json`
   **and the resolved lockfile**, `go.mod`/`go.work`, `Cargo.lock`, `pyproject.toml`. Preserve the
   detected version unless the user asks to migrate.
3. **Load engine skills first**, then the discipline the request needs, then the genre glue.
   Engine selection is exclusive; disciplines, genres and workflows are additive on top.
4. **Say the gap out loud** when the detected engine has no skill for the concept (see Gotchas).
   Never substitute another engine's API to hide a missing skill.

### Engine fingerprints

| Engine | Primary signal | Skills |
|---|---|---|
| Godot 4.x | `project.godot` | `godot-*` (16 skills) |
| Unreal 5.8 | `*.uproject` | `unreal-*` (6 skills) |
| Unity 6.3 LTS | `Assets/` + `ProjectSettings/ProjectVersion.txt` | `unity-*` (9 skills) |
| Ebitengine v2.10 | `go.mod` requiring `github.com/hajimehoshi/ebiten/v2` | `ebitengine-game` |
| Bevy | `Cargo.toml` with a `bevy` dependency | `bevy-ecs` |
| Phaser 4 | `package.json` dep `phaser` | `phaser-core`, `phaser-arcade-physics` |
| PixiJS 8 | `package.json` dep `pixi.js` | `pixijs-rendering` |
| three.js r187 | `package.json` dep `three` | `threejs-scene-setup`, `threejs-gltf-loading`, `threejs-materials-lighting` |
| Defold | `game.project` | `defold-core` |
| LOVE 11 | `conf.lua` or `main.lua` calling `love.*` | `love2d-core` |
| pygame-ce | `*.py` with `import pygame` | `pygame-core` |
| Roblox | `*.rbxl`/`*.rbxlx` or Rojo `*.project.json` | `roblox-*` (8 skills, `roblox-luau` first) |

### Composition rules

- **Engine** — exactly one: `godot-*`, `unity-*`, `unreal-*`, `roblox-*`, `phaser-*`, `pixijs-*`,
  `threejs-*`, `bevy-ecs`, `defold-core`, `love2d-core`, `pygame-core`, `ebitengine-game`.
- **Discipline** — cross-engine concept, load with the engine skill: `game-ai`,
  `ai-behavior-trees-utility-ai`, `camera-systems`, `game-ui-ux`, `game-feel`, `level-design`,
  `physics-tuning`, `procedural-gen`, `save-systems`, `shader-programming`, `input-systems`,
  `audio-design`, `create-game-assets`, `dialogue-systems`, `game-performance-optimization`.
- **Genre** — a whole-game template, load with the engine skill: `platformer`, `fps-shooter`,
  `roguelike`, `rpg`, `puzzle`, `card-game`, `tower-defense`, `survival-crafting`, `visual-novel`.
- **Workflow** — process and shipping, engine-independent: `prototype-fast`, `game-jam`,
  `game-docs`, `itch-publish`, `steam-publish`.

## Task → skill index

The exhaustive lookup, generated from the router's own table. Trigger words and file signals are
the cues that select each skill.

### Godot

| Skill | Pick it when |
|---|---|
| `godot-gdscript` | "GDScript", static typing, "Cannot infer the type", `@export`/`@onready`, `await`, porting 3.x code; `*.gd` |
| `godot-nodes-scenes` | "scene", "instance a scene", spawning bullets/enemies, autoloads, "Node not found", "previously freed instance", broken `res://` paths or uids; `*.tscn` |
| `godot-signals-groups` | "signal", "emit", "connect", "already connected", handler fires twice, groups, `call_group`, event bus, porting `connect("sig", self, "method")` |
| `godot-2d-movement` | "2D movement", `CharacterBody2D`, `move_and_slide`, top-down 8-direction, slopes, one-way platforms, `is_on_floor()` always false |
| `godot-tilemap` | "tilemap", "tileset", terrain autotiling, `TileMapLayer`, "TileSet in code", `tile_map_data`, `set_cell`/`local_to_map`, porting `TileMap`; tileset `*.tres` |
| `godot-physics` | "RigidBody", "Area2D", `body_entered` never fires, "collision layer/mask", "raycast hits itself", Jolt (2D + 3D) |
| `godot-ui-control` | Godot UI, "Control node", anchors, Containers, Theme/StyleBox, focus neighbours, panel swallows clicks (load `game-ui-ux` too) |
| `godot-animation` | `AnimationPlayer`, `AnimationTree`, `travel()` does nothing, `AnimatedSprite2D`, `Tween`, "Animation not found" |
| `godot-shaders` | "Godot shader", "gdshader", `SHADER ERROR`, "headless shader compile", ShaderMaterial uniforms from GDScript; `*.gdshader` |
| `godot-3d-essentials` | "3D", `Camera3D`, `WorldEnvironment`, scene renders black or washed out, invisible mesh, `GridMap`; `Node3D` |
| `godot-resources` | "custom Resource", items/stats as data, `.tres`, editing one enemy changes all (`duplicate_deep()`), `ResourceLoader` |
| `godot-audio` | Godot audio, `AudioStreamPlayer`, audio bus, volume slider in Godot, sound silent/cut off/not looping |
| `godot-multiplayer` | "multiplayer", ENet host/join, `@rpc`, `rpc_id()`, `MultiplayerSpawner`/`MultiplayerSynchronizer`, state not syncing |
| `godot-export` | "export Godot", export presets, "No export template found", blank web build, `SharedArrayBuffer`, export in CI; `export_presets.cfg` |
| `godot-csharp` | "Godot C#", "GodotSharp", `[Export]`/`[Signal]`, porting GDScript to C#; `*.cs` + `*.csproj` in a Godot project |
| `godot-gdscript-headless-testing` | "headless test", Godot tests in CI, GitHub Actions for `.gd` tests, `godot --headless --script`, run exits 0 despite `SCRIPT ERROR` |

### Unity

| Skill | Pick it when |
|---|---|
| `unity-csharp-scripting` | "Unity script", `MonoBehaviour`, lifecycle, "Missing script", field missing from Inspector, `.meta`/GUID, command-line compile and tests; `*.cs` + `*.asmdef` |
| `unity-input-system` | "Input System", `.inputactions`, action map, `PlayerInput`, `FindAction` returns null, porting `Input.GetAxis` |
| `unity-physics` | "Unity physics", `Rigidbody`, `Rigidbody2D`, `Physics2D`, "2D physics", `OnTriggerEnter`/`OnTriggerEnter2D` never fires, `linearVelocity`, layer collision matrix, raycasts, joints |
| `unity-animation` | "Animator", "Mecanim", transitions, blend tree, Avatar Mask, root motion, humanoid IK; `*.controller` |
| `unity-scriptableobjects` | `ScriptableObject`, `CreateAssetMenu`, event channels, replacing singletons, values persist after Play mode |
| `unity-tilemap-2d` | "Unity tilemap", Tile Palette, Rule Tile, `SetTile`, Tilemap Collider 2D seams, hex/isometric grid |
| `unity-navmesh` | `NavMeshSurface`, `NavMeshAgent`, `NavMeshLink`, "pathfinding in Unity", agent won't move, Bake tab missing |
| `unity-build-pipeline` | "build Unity", Build Profiles, player settings, IL2CPP vs Mono, code stripping, `BuildPipeline.BuildPlayer`, CI/headless builds, Addressables |
| `unity-build-size` | "build too big", "reduce build size", "size limit", APK/AAB/IPA or WebGL build too large, itch/Steam download size, huge `sharedassets*.assets.resS`, glTF/GLB textures in a build |

### Unreal

| Skill | Pick it when |
|---|---|
| `unreal-blueprints` | "Blueprint", Event Graph, Cast, Interfaces, Event Dispatchers, "cast failed", slow Event Tick, Blueprint compile errors |
| `unreal-cpp-gameplay` | "Unreal C++", `UCLASS`/`UPROPERTY`, `GENERATED_BODY`, Live Coding, "unresolved external symbol", UHT errors; `Source/**/*.cpp` + `*.Build.cs` |
| `unreal-enhanced-input` | "Enhanced Input", Input Mapping Context, `ETriggerEvent`, rebind menu, input stops after respawn; `IA_`/`IMC_` |
| `unreal-behavior-trees` | UE Behavior Tree, Blackboard, Observer Aborts, `BTTask`, EQS, StateTree, `UStateTreeAIComponent`, "my AI just stands there", "MoveTo fails"; `BT_`/`BB_`/`EQS_`/`ST_` |
| `unreal-niagara` | "Niagara", Unreal particles, muzzle flash, User parameters, effect vanishes at screen edge (bounds); `NS_`/`NE_` |
| `unreal-packaging` | "package Unreal", Shipping build, cook, pak/IoStore, `RunUAT BuildCookRun`, "black screen in packaged build", "BUILD FAILED", map missing in build |

### Ebitengine

| Skill | Pick it when |
|---|---|
| `ebitengine-game` | "Ebitengine", "Ebiten", "2D game in Go", `Update`/`Draw`/`Layout`, blurry pixel art, missed key presses, stutter after a long frame, text, audio, WASM or mobile builds … |

### Web engines

| Skill | Pick it when |
|---|---|
| `phaser-core` | "Phaser", Game config, Scene lifecycle, loader, assets undefined in `create`, black screen, HUD scene behind the game, Phaser 3 → 4 migration; dep `phaser` |
| `phaser-arcade-physics` | "Arcade Physics", collider vs overlap, `onFloor()` always false, bullet pools, Phaser platformer or top-down controller |
| `pixijs-rendering` | PixiJS **game or playable ad**, async `Application.init`, `Assets`, blank canvas, clicks not firing, drag stops at the sprite edge, v7 → v8 migration … |
| `threejs-scene-setup` | plain three.js, import maps, "Failed to resolve module specifier three", black canvas, `setAnimationLoop`, `OrbitControls`, `WebGPURenderer`, DOM overlay; dep `three` |
| `threejs-gltf-loading` | `GLTFLoader`, DRACO/Meshopt/KTX2 decoder 404, model invisible or tiny, `AnimationMixer`, cloned skeletons, `gltf-transform optimize`; `*.gltf`/`*.glb` |
| `threejs-materials-lighting` | `MeshStandardMaterial`, lights, shadows or shadow acne, HDR environment, tone mapping, EffectComposer darkens the image, context loss |

### Other engines

| Skill | Pick it when |
|---|---|
| `bevy-ecs` | "Bevy", ECS components/systems/`Query`/`Commands`, schedules, States, observers, B0001 query conflict, pre-0.20 code (`EventReader`, `SpriteBundle`); `Cargo.toml` dep `bevy` |
| `pygame-core` | "pygame", pygame-ce, event-update-draw loop, delta time, Sprite groups, "not responding" window, pygame vs pygame-ce conflict; `import pygame` |
| `love2d-core` | "LÖVE", "love2d", `love.update(dt)`, `conf.lua`, blue error screen, blurry pixel art, speed tied to frame rate; `main.lua`/`conf.lua`/`*.love` |
| `defold-core` | "Defold", collection/game object, `msg.post`, `on_input` never fires, `acquire_input_focus`, `factory.create`, collection proxy never loads, "could not be found when dispatching message" … |
| `roblox-luau` | "Roblox", "Luau", services, Script vs LocalScript vs ModuleScript, LocalScript does not run, `task` library, replacing `wait()`, typed Luau, selene/luau-lsp; `*.luau` + `*.rbxl(x)` / Rojo |
| `roblox-datastores` | "DataStore", lost player data, `UpdateAsync` vs `SetAsync`, session locking, items duplicate after teleport, "too many requests", `OrderedDataStore` leaderboard |
| `roblox-ui` | Roblox HUD/shop/settings menu, `ScreenGui`, `PlayerGui`, `ResetOnSpawn`, `UDim2`, UI clips on phones, StyleSheet, gamepad selection, touch controls (load `game-ui-ux` too) |
| `roblox-networking` | Roblox remotes, replication, server authority, hit validation, hitreg, `RemoteEvent`/`RemoteFunction`/`UnreliableRemoteEvent`, exploiters spam remotes or gain items, rate limits |
| `roblox-characters` | Roblox character, `CharacterAdded`, respawn breaks a script, `Humanoid`, R6/R15, `Animator`, animations not replicating, Tools, sprint fights the Humanoid |
| `roblox-physics` | Roblox assemblies, constraints, collision groups, `Raycast`/`Shapecast` API, ray hits the shooter, unreliable `Touched`, network ownership, replacing BodyMovers |
| `roblox-studio-workflow` | edit/inspect/test an existing place or Rojo project, Studio MCP (`execute_luau`), Server & Clients test … |
| `roblox-simulator-economy` | Roblox simulator/tycoon/clicker/idle economy, upgrade cost curve, `baseCost`, buy max, income per second, rebirth pacing, offline earnings, big-number suffixes, "1000K" display bug … |

### Disciplines

| Skill | Pick it when |
|---|---|
| `create-game-assets` | art direction, style guide, sprite/sprite sheet, pixel art, tileset art, texture, icon, AI-generated art, fake transparency, Steam AI disclosure | engine importer/rendering skill … |
| `game-ai` | enemy/NPC AI, FSM/state machine, patrol and chase, steering, A* pathfinding, perception ("sees through walls"), stuck on corners … |
| `ai-behavior-trees-utility-ai` | behavior tree code (engine-neutral), blackboard, reactive composites, selector/sequence/parallel, decorator, utility AI, response curve, consideration … |
| `procedural-gen` | procedural generation, seeded RNG, dungeon generator, rooms and corridors, BSP, cellular caves, wave function collapse (WFC), Perlin/simplex noise terrain, loot tables … |
| `dialogue-systems` | dialogue system, branching dialogue, Yarn Spinner, Ink, conversation tree, barks, dialogue dead-ends; `*.yarn`/`*.ink` | engine UI: `godot-ui-control` / Unity UI |
| `save-systems` | save/load (route here first), save slots, continue button, autosave, atomic writes, corrupt saves after a crash, saves broken after a patch, versioned migration … |
| `audio-design` | mixing, bus layout, volume sliders in decibels, loudness, ducking, adaptive music, repetitive footsteps, beat sync design, mix clips or pumps | `godot-audio` / Unity AudioMixer / FMOD/Wwise |
| `shader-programming` | how an effect works (dissolve, outline, fresnel rim, post effects), GLSL ↔ HLSL porting, specks or mobile shimmer … |
| `physics-tuning` | jitter, tunnelling, "objects pass through walls", fixed timestep and interpolation, CCD, damping, solver iterations, collision layer matrix … |
| `level-design` | level layout, greybox/blockout a level, player metrics, key and ability gating, soft-lock check, metroidvania gates, pacing … |
| `input-systems` | input mapping, named actions, rebind menu with conflict checks, controller support, stick deadzone/drift, WASD on AZERTY, dropped press … |
| `game-feel` | game feel, juice, trauma screen shake, hit-stop, eased tweens, squash & stretch, knockback, "flat", "weightless" … |
| `camera-systems` | camera follow, deadzone, look-ahead, camera bounds, third-person orbit, first-person look, split-screen, Cinemachine 3, camera lag/jitter … |
| `game-ui-ux` | HUD, health bar, main/pause/settings menu, inventory screen layout, anchors, UI scaling, ultrawide/phone breakage, safe area, gamepad focus, event-driven HUD … |
| `game-performance-optimization` | low/dropping FPS, stutter, "stutter the first time an effect appears", "phone slows after minutes", CPU- vs GPU-bound, draw calls, pooling, GC spikes … |

### Genres

| Skill | Pick it when |
|---|---|
| `platformer` | platformer, Mario- or Celeste-like, jump feel, **coyote time, jump buffer, variable jump height** (owner), fall gravity, corner correction, wall jump, one-way platforms, checkpoints … |
| `roguelike` | roguelike, roguelite, NetHack- or Hades-style, run structure, permadeath, meta-progression, seeded/daily runs, turn order, field of view … |
| `rpg` | RPG, JRPG, Diablo-style looter, stats with modifiers, XP curve, damage formula, items, equipment slots, rarity, affixes, quests … |
| `fps-shooter` | FPS, Doom- or Counter-Strike-like, hitscan vs projectiles, time-to-kill, damage falloff, recoil, ADS sensitivity, lag-compensated hits, guns feel weak … |
| `tower-defense` | tower defense, Bloons- or Kingdom Rush-like, lane/maze pathing, wave pacing, targeting priority, armoured/flying counters, gold economy … |
| `card-game` | card game, deckbuilder, **roguelike deckbuilder** (owner), Slay the Spire- or Balatro-like, TCG, effect interpreter, trigger stack, seeded shuffle … |
| `visual-novel` | visual novel, VN, dating sim, routes and endings, save-anywhere, backlog, skip read-only, typewriter text, Ren'Py; `*.rpy` | `dialogue-systems` + `save-systems` + `game-ui-ux` |
| `survival-crafting` | survival game, Minecraft-, Valheim- or Don't Starve-like, gathering, crafting recipes, tech tree, carry weight, spoilage, hunger, temperature … |
| `puzzle` | puzzle game, match-3 cascades, Sokoban, nonogram/Picross, Sudoku, unique solution, exact undo, solver-checked levels … |

### Workflows

| Skill | Pick it when |
|---|---|
| `game-jam` | game jam, 48-hour game, Ludum Dare, GMTK, Global Game Jam, Brackeys, itch.io jam, jam rules, "we're behind, what do we cut" |
| `prototype-fast` | "prototype this", "just get something playable", "rough it in", "is this fun", greybox a mechanic, keep or kill the prototype |
| `steam-publish` | publish on Steam, SteamPipe, depots, `app_build` `.vdf`, `steamcmd` upload, ContentBuilder, beta branch, SetLive, store review, Coming Soon, Steam Deck Verified … |
| `itch-publish` | upload to itch, `butler push`, channels, HTML5 game downloads instead of playing, blank or 403 web build, "invalid target", `--userversion`; `.itch.toml` |
| `game-docs` | GDD, game design doc, spec out / write up a feature, update or sync the GDD or design docs, record a design decision, split a GDD into features … |

## Load order for this estate's stack

The projects here are **single-file browser games** (vanilla JS / canvas, three.js), **Godot 4**
and **C / raylib** — plus in-house JS engines. Start from the matching line.

| Building | Load, in this order |
|---|---|
| A browser game in one HTML file (canvas 2D) | `prototype-fast` → `game-feel` → the genre skill → `save-systems` → `itch-publish` |
| A three.js / WebGL browser game | `threejs-scene-setup` → `threejs-materials-lighting` → `threejs-gltf-loading` → `game-performance-optimization` → `game-ui-ux` |
| A Godot 4 game | `godot-nodes-scenes` → `godot-gdscript` → `godot-signals-groups` → `godot-2d-movement` or `godot-3d-essentials` → the genre skill → `godot-export` |
| A raylib / C game | no engine skill exists — use `game-kit-fixed-timestep` for the loop, `level-design`, `game-feel`, `save-systems`, and the genre skill; bind them to raylib's own API |
| An in-house JS engine (Aethelgard, Saga, Neon) | `router`'s `references/custom-engines.md` → the discipline skills → the genre skill |
| Any engine, "it feels flat" | `game-feel` → `camera-systems` → `audio-design` → `game-ui-ux` |
| Any engine, "it's slow" | `game-performance-optimization` → the engine's rendering skill → `physics-tuning` |

## Gotchas

- **The engine is a file fact, not a word.** A `.csproj` alone is not Unity (`project.godot` wins),
  a `go.mod` alone is not Ebitengine, a `game.project` means Defold even with a `main.lua` present.
- **Descriptions are the router's, and they are long on purpose.** Each one names its neighbours so
  two skills never both claim a request. Do not paraphrase them into a shorter list when installing.
- **Engine-specific gaps are real.** There is no Unity 2D-movement skill (use `unity-physics` +
  `unity-csharp-scripting`), no 3D-essentials for Unity, no tilemap skill outside Godot and Unity,
  no Godot particles skill, no engine-specific save skill except `roblox-datastores`, and no raylib
  skill at all. State the gap; do not fabricate a binding.
- **`steam-publish` is uploads only.** Steamworks SDK calls in game code belong to the engine's
  Steam binding (GodotSteam, Steamworks.NET, Facepunch, Online Subsystem Steam).
- **Upstream's `performance-optimization` is imported here as `game-performance-optimization`.** This repository
  already owns that id for the addyosmani engineering skill, so the game-dev discipline sits under a
  distinct id. Read `game-performance-optimization` for frame budgets, draw calls and profiling.
- **One skill per job.** If two skills match, the ownership tables in the individual descriptions
  decide; loading both and merging their advice is how contradictory code gets written.
- **Skills are version-pinned.** Godot 4.7/4.8, Unity 6.3 LTS, Unreal 5.8, Phaser 4, three.js r187,
  PixiJS 8.23, Ebitengine 2.10.6, Luau 0.748. A project on an older release needs the version check
  in the engine skill first.

## Source

Imported from [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) at commit `523eb36`
(upstream v2.0.0), Apache-2.0. Every skill it indexes is in this repository under its own
folder with its own `LICENSE`, `NOTICE` and `meta.json`.
