---
name: godot-headless
description: Run Godot 4.x + .NET (C#) tests and CLI verification without the Editor open — mono-enabled Godot batchmode asset import, --build-solutions compile checks, dotnet test (xUnit + GdUnit4Net E2E), headless boot smoke tests and verify-scene runs, offscreen PNG render harnesses for visual verification, and Windows export from macOS. Use when setting up or debugging CLI/CI-driven Godot test, import, render, or export execution.
when_to_use: Triggers on "godot headless", "godot-mono", "batchmode", "--headless", "--import", "--build-solutions", "--quit-after", "--fixed-fps", "--export-release", "export_presets", "GODOT_BIN", "GdUnit4Net", "run-tests.sh", "rendering-driver", "offscreen render", "PNG render", "no-mouse-capture", "スクリーンショット検証", "ヘッドレス", "ビルド検証", "エクスポート".
allowed-tools: Read Glob Grep Bash(bash:*) Bash(godot-mono:*) Bash(dotnet:*) Write Edit TaskCreate TaskUpdate TaskList
---

# Godot Headless Operations

Set up and debug Editor-non-resident (CLI/CI) Godot 4.x + .NET execution, following Tang3cko standards proven across three internal Godot projects. Generalized for any godot-mono project — not a specific project's build.

This skill covers **CLI execution mechanics**: what to invoke, in what order, and the traps that make output silently wrong. It does not cover how to *write* tests (see `godot-testing`) or how to structure `Scripts/Core` (see `godot-core`/`godot-architecture`).

**This skill ships working scripts — invoke them, don't reimplement their logic.** `scripts/run-tests.sh` already handles the unit/e2e/all layer selection and exit-code aggregation that every project reinvents. The only things you write per-project are the pieces that are inherently project-specific: the visual-verification harness's scene path and controller lookup (`assets/VerifyRender.cs.template`).

## Phase Tracking

**At workflow start, create tasks for each phase:**

```
TaskCreate: "Phase 1: Identify task   | import/compile check, dotnet test, or offscreen PNG render"
TaskCreate: "Phase 2: Prepare inputs  | project path + (render only) harness scene/entry point in place"
TaskCreate: "Phase 3: Run command     | scripts/run-tests.sh or the direct godot-mono invocation via Bash"
TaskCreate: "Phase 4: Verify result   | read command output + Self-Check"
```

Update status as you progress: `in_progress` when starting, `completed` when done. Pure troubleshooting questions (pitfall lookup) skip Phase Tracking.

**Execution checklist (verify at end):**

| Phase | Must Execute | Condition |
|-------|-------------|-----------|
| 2 | For a PNG render task: confirm a harness node exists under `Tools/`; copy from `assets/VerifyRender.cs.template` and fill in TODOs (scene path, controller class, injected-input hook) if missing | Render tasks |
| 3 | `dotnet test` runs go through `scripts/run-tests.sh <unit\|e2e\|all>` — do not hand-roll parallel `dotnet test` invocations | dotnet test tasks |
| 3 | A real screenshot render never passes `--headless` — see Core Rule 2 | Render tasks |
| 4 | Read the command's own summary/exit path; don't declare success from Bash exit status alone when the tool prints failure detail (dotnet test) or produces a file to inspect (PNG render) | Always |

## Core Rules (always apply)

1. **The CLI is the project's mono-enabled (.NET) Godot binary — never vanilla Godot or the `.app` bundle directly.** The examples below call it `godot-mono`; a version manager or task runner may expose the same binary under another name (Shooting_001 calls `Godot` from mise through its task files), and the rule is about which build it is, not its name. The mono/.NET build is a separate binary from vanilla Godot; using the wrong one either fails outright or silently runs without C# support. Key invocations:
   - `godot-mono --headless --path . --import` — asset (re)import, no window, no C#
   - `godot-mono --headless --path . --build-solutions --quit` — compiles the C# solution and exits; the cheapest way to catch a compile error without opening the Editor
   - `dotnet test Tests/Tests.csproj` — link-referenced pure C# unit tests, no Godot runtime at all
   - `dotnet test Tests.E2E/Tests.E2E.csproj --settings Tests.E2E/.runsettings` — GdUnit4Net SceneRunner E2E tests; this spawns `godot-mono` itself per `GODOT_BIN` in the `.runsettings` (see `references/commands.md`)

2. **`--headless` forces the dummy rendering driver — it cannot produce a real screenshot.** On Godot 4.6.x, `--headless` selects the "headless" display driver, which only ever backs the "dummy" rendering driver regardless of any `--rendering-driver` flag also passed. `GetViewport().GetTexture().GetImage()` then either throws (null texture) or silently returns black — no error tells you the render never happened. For an actual pixel-backed screenshot, **omit `--headless`** and instead pass `--rendering-driver <driver> --audio-driver Dummy`, where the driver matches the renderer the project ships (`vulkan` for a Forward+ project, `opengl3` only for a Compatibility one) — this opens a real window and gets a real graphics context. See `references/rendering.md` for the driver choice and the full harness pattern (fast-forward, input injection, `--out=`, drawn-frame check).

3. **Verification is layered, not single-shot.** For anything touching pose, layout, or visual behavior, use the three-gate progression: numeric/behavior checks → offscreen PNG render (Core Rule 2's invocation) → in-game screenshot from the real running scene. Each gate catches what the one before it structurally cannot — "the value changed" never proves "the value is now correct" (a limb can be numerically non-rest and still be twisted into an impossible pose). Don't skip straight to numeric-only sign-off on a visual change, and don't accept a sub-agent's "looks right" report without an attached rendered image.

4. **What may run together is decided by what each run writes, not by one project-wide lock.** Shooting_001 measured this (reasons in its `caim.toml`), and the table is the rule:

   | Runs | Write | Rule |
   |---|---|---|
   | `--import`, the Editor | `.godot/` (`uid_cache.bin`, `global_script_class_cache.cfg`), rewritten on every run | Exclusive per checkout: run alone |
   | `dotnet build`, `dotnet test` (and `--build-solutions`) | the same `obj/` and `bin/`; together they fail with MSB3026 "being used by another process" | Exclusive per checkout: take turns |
   | Headless game runs (boot smoke test, verify-scene cases) | nothing in `.godot/`; eleven ran together cleanly | May run side by side in one checkout |
   | Anything that writes `user://` (a normal play run, a render run that does not redirect it) | `user://` is named after `config/name`, so every worktree of the project shares it | Exclusive per project; headless runs avoid it with `--log-file` and a save-directory env var |

   Each git worktree has its own `.godot/`, so worktrees do not wait on each other for it; `user://` is the one thing they share. Import and the Editor take turns with a real-window play run; when in doubt, sequence. GdUnit4Net's own E2E layer still serializes itself (`.runsettings` sets `MaxCpuCount=1` — see `references/pitfalls.md`). The earlier blanket rule ("a second Godot process against the same project will not start") was not what these runs showed; a held Editor or a crashed process can still block a start, and `references/pitfalls.md` covers diagnosing it.

5. **Never put a lowercase `scripts/` runner next to `Scripts/` source.** macOS's default case-insensitive filesystem merges the two, so this skill's `run-tests.sh` equivalent belongs in `Tools/` (or another name distinct from `Scripts/`) in every consuming project — see `godot-core`'s `references/gotchas.md` for the general case-insensitive-filesystem gotcha this follows from.

6. **Never take the person's screen, cursor or fullscreen state.** Every verify or render run that starts a game passes a `--no-mouse-capture`-style user argument (after `--`) that the game's cursor policy honours, and runs headless wherever pixels are not needed. Fullscreen in a game under verification is a borderless screen-sized window, never native or exclusive fullscreen (macOS drops resizes during a Space transition). Shooting_001: `Scripts/App/App.cs` (`NoMouseCaptureArg = "--no-mouse-capture"`), `Scripts/Core/App/CursorPolicy.cs`, `Scripts/Core/Display/DisplayModePlan.cs`; details in `references/rendering.md`.
7. **A run that did not finish is void, and nothing is driven by elapsed time.** Count frames (`--fixed-fps`, `--quit-after`) or end on a state or event; a time or frame limit is only a hang guard. A dead process and a broken feature look identical from outside, so report them differently (see `godot-testing`'s `references/verify-scene.md`).

## Workflow

Identify the task type and follow the matching path. The workflow steps below name reference files at the point they become load-bearing — Read them there, not from memory: each holds material (`.runsettings` fields, harness anatomy, symptom→cause diagnosis) that exists nowhere in this file.

### Verifying assets import / C# compiles cleanly (no test run)

1. Run: `godot-mono --headless --path <project> --import`
2. Run: `godot-mono --headless --path <project> --build-solutions --quit`
3. A nonzero exit or `SCRIPT ERROR`/`Cannot open file` output in either step is the failure signal — read the printed error, don't just check the exit code (import warnings about unrelated missing files are common and not necessarily fatal; match the error to the file you actually changed)

### Booting the game headless (smoke test) or running verify-scene cases

1. Boot smoke test: `Godot --headless --path <project> --log-file <log> --quit-after <frames>` (a counted number of frames, not a duration), then `grep -a -E 'ERROR|SCRIPT ERROR|Unhandled exception|WARNING' <log>`; any hit fails the run (full recipe in `references/commands.md`)
2. Verify-scene cases: one process per case with `--fixed-fps 60 --log-file <log>` and a `-- --verify=<case> --no-mouse-capture` user-argument tail; the wrapper reads the `<PREFIX>_VERDICT` line (pattern and rules in `godot-testing`'s `references/verify-scene.md`)
3. Run them side by side if they write nothing shared (Core Rule 4); a game run that writes `user://` takes turns

### Running dotnet test (xUnit unit + GdUnit4Net E2E)

1. Run: `bash ${CLAUDE_SKILL_DIR}/scripts/run-tests.sh <project_path> [unit|e2e|all]`
2. Read the printed per-layer summary and overall PASS/FAIL
3. If the E2E layer fails to start (no `GODOT_BIN`, compile timeout, project lock), load `references/pitfalls.md`
4. Run the Self-Check below

### Rendering an offscreen PNG for visual verification

1. Confirm the target project has a render harness node. If not, copy `assets/VerifyRender.cs.template` into `<project>/Tools/<Domain>/VerifyRender.cs` (+ a matching minimal `.tscn` with this node as root) and resolve every `TODO` (scene path to load, entry-point node lookup, any input-injection hook the scene needs)
2. Run (note: no `--headless`, per Core Rule 2; the driver is the one the project ships, `vulkan` for Forward+, and the run keeps off the person's cursor, per Core Rule 6):
   `godot-mono --path <project> --rendering-driver vulkan --audio-driver Dummy res://Tools/<Domain>/VerifyRender.tscn -- --out=<abs_path>.png --no-mouse-capture [harness-specific args]`
3. Load `references/rendering.md` if the harness needs frame-count tuning, input injection, or a `--fast-forward-ms`-style time skip
4. Open/inspect the produced PNG — a script exiting 0 does not confirm the image shows what was intended; this is gate (b) of Core Rule 3, not a replacement for gate (c) (in-game screenshot)
5. Run the Self-Check below

### Exporting a build (for example Windows from macOS)

1. Load `references/export.md` (prerequisites, `global.json` SDK redirect, the export command, the log check)
2. Run the export with `--log-file`, grep the log for errors, and check that the executable and the game assembly exist
3. Run the Self-Check below

### Debugging a headless run that fails or hangs

1. Load `references/pitfalls.md` and match the symptom (project lock, GdUnit4Net compile timeout, black/null screenshot, orphaned `godot-mono` process)
2. Apply the fix; re-run the same command
3. If the failure only reproduces with the Editor open/closed unexpectedly, re-check Core Rule 4

## Self-Check (before presenting results)

Verify every run you report on, and any project-specific file you wrote or changed. If any check fails, fix it first — do not present a result that violates these.

- [ ] Used the project's mono-enabled Godot binary (`godot-mono` here), never vanilla Godot or a `.app` bundle, in every invocation shown
- [ ] `dotnet test` runs went through `scripts/run-tests.sh`, not a hand-rolled parallel invocation
- [ ] Any screenshot/render command omits `--headless` and passes `--rendering-driver` matching the shipped renderer (`vulkan` for Forward+) plus `--audio-driver Dummy`
- [ ] Every run that starts a game passes `--no-mouse-capture` (or the project's equivalent) and nothing took the person's screen, cursor or fullscreen state
- [ ] A boot or verify-scene run was judged by its counted-frame end, its verdict line, and a grep of its `--log-file` for `ERROR`/`SCRIPT ERROR`/`Unhandled exception`/`WARNING`; a run that printed no verdict or hit the hang guard was reported as void
- [ ] An export was checked by its log and by the existence of the executable and game assembly, not by exit code alone
- [ ] Reported the tool's own summary (Total/Passed/Failed for tests; the actual PNG contents for renders), not just "exit code was 0"
- [ ] A visual-verification claim is backed by an inspected rendered image, not a numeric-only pass
- [ ] Any customized `VerifyRender.cs` has no leftover `TODO` markers
- [ ] Only runs the Core Rule 4 table allows were run concurrently: import/Editor alone, build and test taking turns, headless game runs side by side, `user://` writers one at a time
- [ ] Every reference file named by the workflow path taken was actually Read this session — the details they carry (`.runsettings` fields, harness anatomy, symptom→cause table) are not summarized here, so skipping them means working from guesses
- [ ] Each loaded reference's final `## Checklist` was run against the work it covers — those items encode failure modes that look like success (black PNG, exit 0 with failures) and won't surface on their own

## Reference Files

Each file is the only place its listed content exists — the table rows are load triggers, not summaries.

| File | Load When |
|------|-----------|
| references/commands.md | Any direct `godot-mono`/`dotnet test` invocation beyond the Core Rule 1 one-liners. Sole home of: the per-command reasoning and flags (why `--quit`, when `--import` first), the headless boot smoke test (`--quit-after`, `--fixed-fps`, `--log-file`, the log grep), and the `.runsettings` field table (`GODOT_BIN`, `Parameters`, `MaxCpuCount`, `CompileProcessTimeout`, `TestSessionTimeout`, env-var sandboxing) |
| references/export.md | Exporting a build from the CLI (Windows from macOS especially), or an export that fails. Sole home of: the three export prerequisites (`.sln`, runtime packs, matching export templates), the `global.json` `paths` redirect for the SDK, the export command, and the log-and-artifact failure check |
| references/rendering.md | Any PNG render task — before writing or tuning a harness. Sole home of: the dummy-driver trap in full, matching the render driver to the shipped renderer, the drawn-frame check for covered windows, `--disable-render-loop` for GPU measurements, the keep-off-the-screen rules, the harness anatomy (parse args → load real scene → advance frames → inject input mid-run → `SavePng` → deferred quit), and verification-argument design (`--out`, `--frames`, the `--fast-forward-ms` substep-safety rule) |
| references/pitfalls.md | A headless run fails, hangs, or produces silently-wrong output. Sole home of: the symptom→cause table, lock diagnosis command, cold-cache timeout rationale, `.gdignore` scope (editor scan only), `export_presets.cfg` tracking, and the `Tools/` vs `scripts/` case-folding mechanism |

## Bundled Scripts

| File | Purpose |
|------|---------|
| scripts/run-tests.sh | Run both dotnet test layers end-to-end: layer selector (`unit`/`e2e`/`all`), exit-code aggregation |
| assets/VerifyRender.cs.template | Offscreen PNG render harness node to copy into the target project and customize |
