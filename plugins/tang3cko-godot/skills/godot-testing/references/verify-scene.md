# Verify Scene (in-process cases with verdict lines)

A Layer 2 alternative to GdUnit4Net (`e2e-harness.md`). One harness scene drives the real game through its real input path, one case per Godot process, and prints exactly one verdict line. A wrapper script turns that line, plus the engine log, into pass or fail. Shooting_001 uses this form for its whole Layer 2: `Tools/Verify/FlowVerify.cs` and `Tools/Verify/UiVerify.cs`, run by `tasks/flow/run`.

## When to choose it over GdUnit4Net

| | Verify scene | GdUnit4Net `SceneRunner` |
|---|---|---|
| Isolation | One fresh Godot process per case | One Godot process per test session |
| Test adapter | None — a script and `grep` | Needs the adapter, `.runsettings`, `CompileProcessTimeout`, and `MaxCpuCount=1` |
| Parallelism | Cases are independent processes and may run side by side if they write nothing shared | Serialized |
| Assertions | Written by hand in the harness; the verdict line is the contract | Test framework assertions and runner helpers |
| Fits | A game that is driven by real input and game state, with many cases that each need a fresh start | A project that wants the xUnit-style test explorer and `ISceneRunner` helpers |

Pick one per project. Both catch wiring bugs Layer 1 cannot see; neither replaces Layer 1.

## The pattern

- **One harness scene per area** (`Tools/Verify/FlowVerify.tscn`), whose root node instantiates the real scene under test (`res://Scenes/Main.tscn`), not a stand-in.
- **The case is a command-line user argument.** The harness reads `OS.GetCmdlineUserArgs()` for `--verify=<case>`; an unknown case finishes VOID, never PASS.
- **Input goes through the real path.** Push events into the viewport (`GetViewport().PushInput(...)`) or the input system (`Input.ParseInputEvent(new InputEventAction { ... })`), so the case proves the input reached the running game, not that a method works when called directly.
- **Every wait ends on a state or an event**, never on elapsed time. A case waits for "the enemy count reached N" or "the screen opened", then asserts.
- **A frame cap is only a hang guard.** The harness counts frames in `_PhysicsProcess` (`private const int HangGuardFrames = 600;`) and, when the cap is reached, finishes **VOID**. A run the cap stopped is not a verdict about the feature.
- **One line out.** Every case ends through one `Finish` that prints `<PREFIX>_VERDICT PASS|FAIL|VOID case=<name> key=value ...` once and quits. Shooting_001's prefix is `FLOW_VERDICT`:

```csharp
private enum Verdict { Pass, Fail, Void }

private void Finish(Verdict verdict, string detail, bool quit = true)
{
    if (_done)
        return;
    _done = true;
    GD.Print($"FLOW_VERDICT {verdict.ToString().ToUpperInvariant()} case={_case} {detail}");
    if (quit)
        GetTree().Quit(verdict == Verdict.Pass ? 0 : 1);
}
```

- **Put measured values in the detail** (`hidden_travel=0.00m interpolation_reset=True`), so a FAIL line is readable without opening the log.

## PASS, FAIL, VOID

| Verdict | Means |
|---|---|
| `PASS` | The case reached its question and the answer was right |
| `FAIL` | The case reached its question and the answer was wrong |
| `VOID` | The case did not reach its question: hang guard stopped it, an unknown case name, a precondition such as the save sandbox env var unset (the harness refuses to write into the real profile), or a needed window was not available |

A VOID run is neither a pass nor a fail. A dead process and a broken feature look identical from outside, so report them differently and never count a VOID as a pass.

## The wrapper script

Run each case in its own process, read the log it wrote, and fail on anything but a clean PASS. Condensed from Shooting_001's `tasks/flow/run`:

```bash
export SHOOTING_SAVE_DIR="$ROOT/tmp/save-sandbox"       # saves go here, never into the real user://
for case in sortie quit move; do
  rm -rf "$SHOOTING_SAVE_DIR"
  log="$ROOT/tmp/flow-$case.log"
  : > "$log"
  Godot --headless --fixed-fps 60 --path "$ROOT" --log-file "$log" \
    res://Tools/Verify/FlowVerify.tscn -- --verify="$case" --no-mouse-capture || true
  verdict="$(grep -a -m1 '^FLOW_VERDICT' "$log" || true)"
  problems="$(grep -a -E 'ERROR|SCRIPT ERROR|Unhandled exception|WARNING' "$log" || true)"
  if [[ -z "$verdict" ]]; then
    echo "FAIL: case=$case printed no verdict ($log)"; status=1
  elif [[ "$verdict" != *" PASS "* ]]; then
    echo "$verdict"; status=1
  elif [[ -n "$problems" ]]; then
    printf '%s\n' "$problems"
    echo "FAIL: case=$case logged engine errors or warnings ($log)"; status=1
  else
    echo "$verdict"
  fi
done
exit "${status:-0}"
```

Rules the script encodes:

- **A missing verdict is a failure.** A crash before `Finish` prints nothing; the script must not read that as success.
- **Engine `ERROR`, `SCRIPT ERROR`, `Unhandled exception` and `WARNING` lines fail the case even when the verdict is PASS.** A `GD.PushError` or `GD.PushWarning` that nothing asserted on is still a real bug (the non-GdUnit equivalent of `e2e-harness.md`'s engine-errors-fail rule). Triage a warning once, fix it at the source, and never filter the grep to hide it.
- **`--log-file` per case** keeps the verdict and the log of one process together and keeps the run away from `user://logs`.
- **`--fixed-fps 60`** makes each frame one physics tick, so a hang guard counted in `_PhysicsProcess` frames is counted in ticks.
- **Pass an argument that keeps the harness off the person's mouse** (Shooting_001 uses `--no-mouse-capture`, honoured by its cursor policy); see `godot-headless`.
- **Sandbox persistence** with an env var the game's save path reads, wiped per case, as in `e2e-harness.md`. A harness that finds the variable unset finishes VOID.
- **Headless is enough when the case asserts on state**; a case that reads pixels needs a real window and a rendering driver (see `godot-headless`'s `references/rendering.md`).

## Waiting in the harness

```csharp
public override void _PhysicsProcess(double delta)
{
    if (_done)
        return;
    if (++_frame >= HangGuardFrames)
    {
        Finish(Verdict.Void, "hang guard: the case never reached its question");
        return;
    }
    // ... advance the case: act, or check the state the case is waiting for ...
}
```

The same shape applies to a Layer 1 helper (`testing.md`, "Waiting in a unit test").

## Checklist

- [ ] The harness instantiates the real scene and drives it through the viewport or input system, not through direct method calls
- [ ] Every case ends through a single `Finish` that prints one `<PREFIX>_VERDICT PASS|FAIL|VOID case=... key=value` line
- [ ] Every wait ends on a state or an event; the frame cap is only a hang guard, and the case it stops is VOID
- [ ] An unknown case name, an unset sandbox variable, or a missing window finishes VOID, not FAIL and not PASS
- [ ] The wrapper runs one process per case, fails on a missing verdict, and fails on any `ERROR`, `SCRIPT ERROR`, `Unhandled exception` or `WARNING` log line even after a PASS
- [ ] Persistence is redirected to a throwaway directory and wiped per case
- [ ] The run keeps off the person's screen and cursor (`godot-headless`)
