# Offscreen PNG Rendering

The single most important trap in headless Godot work, and the harness pattern that works around
it. Verified on Godot 4.6.x across multiple internal projects.

## The trap: `--headless` forces the dummy rendering driver

`--headless` selects the "headless" **display** driver. On Godot 4.6.x, that display driver only
ever backs the "dummy" **rendering** driver — regardless of any `--rendering-driver opengl3` (or
similar) flag also passed on the same command line. `godot-mono --help`'s own doc string for
`--display-driver headless` says as much ("headless" ("dummy")).

The consequence: `GetViewport().GetTexture().GetImage()` either throws (null texture) or silently
produces a black/empty image. **Nothing in the exit code or logs flags this as an error** — the
process can exit 0, print "saved screenshot", and still have written a useless black PNG. This is
worse than a crash because it looks like success.

An older recipe of `--headless --rendering-driver opengl3` may be found in older project notes or
online examples; treat it as stale for 4.6.x. It has been directly observed to fail (null texture)
in practice.

### The fix

Omit `--headless` entirely. Pass `--audio-driver Dummy` directly instead (no need to route audio
through anything real for a screenshot-only run):

```
godot-mono --path <project> --rendering-driver <driver> --audio-driver Dummy <scene> -- <args>
```

This opens an actual window — but in a CI runner or a dev machine without bringing it to the
foreground, it is effectively offscreen in practice, while still getting a real graphics context.
This is the invocation `VerifyRender.cs.template` (and the SKILL.md workflow) always assumes.

### Pick the driver the project ships

`<driver>` must match the renderer the project ships. A Forward+ project is rendered with `vulkan`
(Shooting_001's `tasks/effects-look/run`, `tasks/bestiary-look/run` and `tasks/measure-render/run`
all pass `--rendering-driver vulkan`); `opengl3` is correct only for a project that ships the
Compatibility renderer. Rendering a Forward+ project with `opengl3` draws it through a different
pipeline from the one that ships, so the capture is not evidence about the shipped look. GPU time
and primitive counts need the real driver for the same reason.

A render run opens a real window, so it cannot run inside a command sandbox that blocks windows;
run it outside the sandbox and say so.

### Hold a capture while nothing is drawn

macOS stops drawing a window that is covered while the game keeps stepping, so a capture would keep
reading the last picture that was drawn and label it with a later moment. A harness that captures
over time counts drawn frames and takes a shot only when a new frame was drawn:

```csharp
// Frames the window has actually drawn.
RenderingServer.FramePostDraw += () => _drawn++;

// In the capture loop: hold while nothing new was drawn
if (_drawn == _drawnSeen)
{
    _held++;           // reported in the verdict line, e.g. held_undrawn=<n>
    return;
}
_drawnSeen = _drawn;
```

Shooting_001's `Tools/Verify/UiVerify.cs` does this (and pauses the previewed node while holding,
so the picture and its label stay in step). Report the held count with the result so a reader can
see how often the window was not drawn.

### GPU measurements: `--disable-render-loop`

A GPU-time or primitive-count measurement adds `--disable-render-loop` to the real-window command
(`tasks/measure-ofuda/run`, `tasks/render-info/run`, `tasks/measure-render/run` in Shooting_001).
A measurement prints `MEASURE` lines and has no verdict; a run that printed none is VOID. A
measurement whose every GPU sample is the same value did not render frames and is VOID too
(`tasks/measure-render/run` checks `distinct_gpu_samples`). Headless runs render nothing, so a
headless measurement is CPU time only.

### Keep off the person's screen and cursor

- Every render or verify run that starts a game passes a `--no-mouse-capture`-style user argument
  (after `--`) that the game honours, so the run never grabs the person's cursor. In Shooting_001
  `Scripts/App/App.cs` defines `NoMouseCaptureArg = "--no-mouse-capture"` and reads it with
  `OS.GetCmdlineUserArgs()`, and the decision itself is the pure function
  `CursorPolicy.Resolve(phase, windowFocused, screenOpen)` in `Scripts/Core/App/CursorPolicy.cs`
  (tested in `Tests/App/CursorPolicyTest.cs`), so the rule is unit-testable.
- Fullscreen is a borderless screen-sized window, never native or exclusive fullscreen: on macOS
  the native mode creates a Space whose exit animation silently drops resize requests
  (`Scripts/Core/Display/DisplayModePlan.cs`, tested in `Tests/Display/DisplayModePlanTest.cs`).
- Compress any image taken for review (Shooting_001 halves captures to JPEG with `sips`) before it
  is read.
- Run headless wherever pixels are not needed.

## Harness anatomy

The proven pattern (see `assets/VerifyRender.cs.template`) is a one-shot `Node` that:

1. **Parses `OS.GetCmdlineUserArgs()`** for `--out=`, `--frames=`, and any project-specific
   arguments (input to inject, a camera/view to switch to, a time-skip amount)
2. **Loads and instantiates the real scene under verification** — `res://Scenes/Main/Main.tscn`
   or equivalent, not a stripped-down stand-in. The whole point of this gate (the second of the
   three visual gates in `SKILL.md` Core Rule 3) is to catch integration issues a numeric-only
   test structurally cannot: a value can be numerically correct while the actual rendered pose is
   twisted or the actual rendered layout is broken.
3. **Advances a fixed number of frames** in `_Process(double delta)`, optionally injecting input
   or switching views at a specific frame (not at `_Ready()`) — this proves the input *propagated
   through the running scene*, not merely that the scene booted with some baked-in state.
4. **Captures and quits** at the target frame: `GetViewport().GetTexture().GetImage().SavePng(path)`,
   then `GetTree().Quit(0)` a couple of frames later (not immediately — leaving a small buffer
   avoids racing the save against the process teardown).

## Designing verification arguments

Follow the target project's actual verification need rather than adding options speculatively.
Patterns observed to be useful:

- `--out=<path>` — always required; where the PNG lands. No sane default (a per-project scratch
  location invites stale-file confusion across runs).
- `--frames=N` — how many real frames to advance before capture. Defaults to a value long enough
  for one visible cycle of whatever's under test (an idle animation loop, a camera settle, etc).
- Input-injection args (e.g. `--pin=Name:x:z`, `--select=ID`) — parsed at `_Ready()`, but *applied*
  partway through the frame run (e.g. at `_frames / 2`), not immediately, so the render proves the
  input reached the running scene rather than being pre-baked into initial state.
- View-switch args (e.g. `--cam=N`, a mutually-exclusive set of "look through this instead") — if
  the harness supports several mutually exclusive views, document the priority order explicitly in
  the class doc comment (which one wins if two are passed) rather than leaving it to argument-parse
  order to decide silently.
- `--fast-forward-ms=MS` — only add this if the target project's simulation loop is *substep-safe*
  (a dt-clamped internal loop such that one large `Tick(MS)` call is equivalent to many small
  frame-driven ticks — see `godot-architecture` for this pattern). This lets a render prove a
  long-run behavior (e.g. a timeout path many real seconds out) without waiting thousands of real
  headless frames. If the project's Tick has no such guarantee, don't add this parameter — a large
  single-step call would produce a different result than normal play and the render would prove
  nothing about actual behavior.

## Gate 3: don't stop at the offscreen render

The offscreen PNG (gate 2) proves the scene renders and reacts to injected input in isolation. It
does not prove the scene behaves correctly when reached through the real game flow (menus, state
transitions, other systems running concurrently). Gate 3 — an in-game screenshot taken by actually
playing to the relevant state through the real UI/flow — is not optional for anything shipping;
see `SKILL.md` Core Rule 3. A sub-agent's textual claim that "the pose looks right" or "values
differ from rest, so it's working" is not a substitute for an attached image at either gate.

## References

- [../SKILL.md](../SKILL.md) - Core Rules 2 and 3
- [commands.md](commands.md) - Full CLI invocation reference
- [pitfalls.md](pitfalls.md) - Diagnosing a black/null screenshot after the fact

## Checklist

- [ ] The render invocation omits `--headless` and passes `--audio-driver Dummy` and a `--rendering-driver` that matches the shipped renderer (`vulkan` for Forward+, `opengl3` only for Compatibility)
- [ ] A capture over time counts drawn frames (`RenderingServer.FramePostDraw`) and holds while nothing is drawn; GPU measurements add `--disable-render-loop`, and a measurement that printed nothing or only one distinct sample is reported as void
- [ ] The run passes `--no-mouse-capture` (or the project's equivalent) and never uses native or exclusive fullscreen
- [ ] The harness loads the real scene under verification, not a stripped-down stand-in
- [ ] Injected input is applied partway through the frame run (not at `_Ready()`), so the render proves propagation through the running scene
- [ ] `Quit()` is deferred a couple of frames after `SavePng` — quitting immediately races the save against teardown
- [ ] `--fast-forward-ms` exists only if the project's simulation `Tick` is substep-safe; otherwise it was left out
- [ ] The produced PNG was actually opened and inspected, and gate 3 (in-game screenshot through real flow) remains planned for anything shipping
