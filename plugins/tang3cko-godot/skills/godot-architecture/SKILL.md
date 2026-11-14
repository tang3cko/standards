---
name: godot-architecture
description: Design Godot 4.x + .NET simulation architecture following Tang3cko standards — Godot-free Core layer, SimEvent pull feeds, external notify APIs, dt substep loops, and addons shared between games as the same files. Use when layering a simulation/game-logic system, deciding what belongs in Scripts/Core, cutting code shared by several games into an addon, or reviewing Godot simulation architecture.
when_to_use: Triggers on "Godot architecture", "SimEvent", "Godot-free", "シミュレーション設計", "dt", "サブステップ", "Scripts/Core", "座標レス", "リンク参照テスト", "Tick", "addon", "addons", "アドオン", "共有コード", "shared code", "tang3cko_".
allowed-tools: Read Glob Grep Edit Write TaskCreate TaskUpdate TaskList
---

# Godot Architecture

Tang3cko's layering for a Godot 4.x + .NET simulation — where the game-logic core lives, how it
feeds the Godot layer, and how it survives large dt without silently under-executing.

The failure this layering exists to prevent is silent. A core that quietly reaches for a Godot type
still compiles and still runs; you only find out when the test project cannot link it, or when a
frame hitch makes a one-Tick-per-frame loop under-execute and nothing reports an error.

This skill covers whole-simulation layering (Core vs Godot layer, event feed, tick loop). For individual Resource/EventChannel/interaction patterns inside the Godot layer, see `godot-core`. For the test project that proves the Core layer is decoupled, see `godot-testing`.

## Phase Tracking

**At workflow start (designing or reviewing path), create tasks for each phase:**

```
TaskCreate: "Phase 1: Load foundations    | godot-free-core.md"
TaskCreate: "Phase 2: Judge core shape    | coordinateless vs spatial decision"
TaskCreate: "Phase 3: Wire the event feed | sim-events.md + dt-substep.md"
TaskCreate: "Phase 4: Write/review code   | follow Core Rules"
TaskCreate: "Phase 5: Self-Check          | MUST pass every item before presenting"
```

Update status as you progress: `in_progress` when starting, `completed` when done. Design-question-only paths skip Phase Tracking.

**Execution checklist (verify at end):**

| Phase | Must Execute | Condition |
|-------|-------------|-----------|
| 1 | Read `references/godot-free-core.md` | Always |
| 2 | Apply the coordinateless-vs-spatial decision criterion | Designing |
| 3 | Read `references/sim-events.md` + `references/dt-substep.md` | Designing or reviewing the tick/event loop |
| 5 | Self-Check every written/edited file | Code was written or edited |

## Core Rules (always apply)

1. **Godot-free core, not coordinate-free core** — `Scripts/Core/` has zero Godot dependency (no `using Godot;`, no node/scene/Resource types). That contract says nothing about coordinates: judge coordinateless vs spatial by whether spatial reasoning is core game logic or presentation — never assume "no Godot" implies "no coordinates." Decision table in `references/godot-free-core.md`.
2. **External notify API for anything the Godot layer owns** — when movement/navigation lives in the Godot layer, the core never self-detects completion by interpolating state. It exposes narrow `NotifyX(id)` methods the Godot layer calls once its own animation/nav finishes. API shape rules in `references/godot-free-core.md`.
3. **SimEvent pull-type feed (or plain C# events)** — the core never pushes into Godot objects or holds Godot references. By default it appends to an internal event list and exposes `DrainEvents()`; the Godot layer drains once per frame/tick and fans events out. Core-owned plain C# `event`s with Godot-free payloads are an accepted alternative when handlers need no batching — when to choose which is in `references/sim-events.md`. Distinct from `EventChannel` (Godot-side Signal push, see `godot-core`).
4. **dt substep, never an unbounded one-Tick-per-frame** — for a `_Process`-driven core, clamp per-call dt to a fixed step and loop `Tick(step)` in the Godot layer. The frame's raw `delta` never maps to exactly one `Tick` call; speed multipliers and frame hitches otherwise cause silent under-execution. A core stepped once per `_PhysicsProcess` tick at the engine's fixed rate is the accepted alternative: the engine does the catch-up, so no loop is needed. Both forms and when to choose each are in `references/dt-substep.md`.
5. **Testability is the acceptance criterion** — this whole layering earns its keep only if `Scripts/Core/` is reachable from `Tests/Tests.csproj` and `dotnet test` runs without the Godot runtime (see `godot-testing`). Preferred form: `Scripts/Core/` is its own `<Name>.Core.csproj` without GodotSharp, so the compiler enforces the boundary; link references are the fallback. Layout in `references/godot-free-core.md`. If a design can't be exercised that way, it isn't actually Godot-free.

6. **Code shared between games is an addon carried as the same files** — one system to an addon (`addons/tang3cko_<system>/`, namespace `Tang3cko.<System>`). The addon holds the mechanism and names no game; what differs between games (a table, a format, a list) is handed in by the game. Its `Core/` is a GodotSharp-free project, its Godot-side scripts compile with the game (Godot registers scripts of the game's assembly only), and a kept list of file hashes fails the lint when one game's copy drifts. Layout, the game-side wiring and the cutting steps are in `references/shared-addons.md`.

## Workflow

Identify the task type and follow the matching path.

### Sharing code between games

1. Load `references/shared-addons.md`
2. Diff the games' copies and sort each difference into table, improvement, or a different mechanism
3. Cut by its "Cutting an addon out of a game" steps; run its Checklist

### Designing a new simulation

1. Load `references/godot-free-core.md` and judge coordinateless vs spatial for this game's core logic
2. Load `references/sim-events.md`; choose between the `SimEvent` enum + `DrainEvents()` shape and Core-owned C# events, and decide what stays Godot-side `EventChannel` instead
3. Load `references/dt-substep.md` and choose the driver: a clamp/loop in the Godot-layer `_Process`, or a fixed `_PhysicsProcess` step; either way the driver is in the Godot layer, never inside Core
4. Generate code following the Core Rules above
5. Run the Self-Check below before presenting

### Reviewing simulation architecture

1. Load `references/godot-free-core.md`; confirm `Scripts/Core/` has no `using Godot;` and no node/scene references
2. Check the coordinateless-vs-spatial call was made deliberately (not accidentally coupled to presentation, not accidentally missing needed spatial logic)
3. Check the Tick loop for implicit "processes at most N items" assumptions that would under-execute under a large or multiplied dt (`references/dt-substep.md`)
4. Note issues with priority (must fix, should fix, nice to have)

### A layering question

1. Load `references/godot-free-core.md` for the decision criterion
2. Load `references/sim-events.md` and/or `references/dt-substep.md` as the question requires
3. Explain with the coordinateless (management sim) vs spatial (stealth guidance) contrast where useful

## Self-Check (before presenting generated/edited code)

Verify every file you wrote or changed. If any check fails, fix it first — do not present non-compliant code.

- [ ] The reference files named by the chosen workflow path were actually Read this session. SKILL.md is only the index — the decision tables, API shape rules, and the under-execution bug class live in references/, and several items below cannot be judged from this file alone
- [ ] The `## Checklist` at the end of every reference loaded this session was run against the code you wrote or reviewed — those checklists are the per-pattern acceptance criteria this Self-Check delegates to
- [ ] `Scripts/Core/` has zero Godot dependency — no `using Godot;`, no node/scene/Resource types anywhere in the linked files
- [ ] The coordinateless-vs-spatial choice was made deliberately, matching whether spatial reasoning is game logic or presentation
- [ ] Anything the Godot layer owns (movement, nav, animation) reaches the core only through a narrow `NotifyX(id)`-style API, never by the core polling geometry
- [ ] The core reports through `DrainEvents()` (pull) or through Core-owned C# events with Godot-free payloads, never by pushing into Godot objects or holding Godot references
- [ ] The Godot-layer driver either clamps dt and loops `Tick(step)` in `_Process`, or steps the core once per `_PhysicsProcess` tick at the fixed rate; no `_Process` path assumes one unbounded `Tick` per frame
- [ ] `Scripts/Core/` is a separate GodotSharp-free `<Name>.Core.csproj` (or, as a fallback, link-referenced into `Tests/Tests.csproj`), and `dotnet test` passes without the Godot runtime
- [ ] Anything under `addons/tang3cko_*/` names no game, and after a change there the hash list was written again and the lint passed against it

## Reference Files

Each row lists the trigger for loading and what exists only in that file — skipping a triggered file means designing without its acceptance criteria.

| File | Load When |
|------|-----------|
| references/godot-free-core.md | Starting any design, review, or layering question. Only place with the coordinateless-vs-spatial decision table, the external notify API shape rules and code, the layer layout table, the split-Core-project layout (and the link-reference fallback), and the production-verified payoff record (including the cross-engine port evidence) |
| references/sim-events.md | Designing or reviewing the Core→Godot feed. Only place with the full `SimEvent`/`DrainEvents()` implementation, the drained-list-vs-C#-events choice, the SimEvent-vs-EventChannel selection table, and the single-class/enum-Kind design notes |
| references/shared-addons.md | Cutting code that more than one game uses into an addon, adding to one, or wiring a game to carry one. Only place with the addon's unit and layout, the mechanism-versus-table split with examples, the dependency direction between systems, the game-side wiring (target framework, excludes, tests, export), the hash list that keeps two games' copies the same, the cutting steps, and what was not run |
| references/dt-substep.md | Designing or reviewing the Tick loop. Only place with the clamp+loop driver code, the `_PhysicsProcess` fixed-step alternative and when to choose it, the silent under-execution bug class explained, and the large-dt test requirement |
