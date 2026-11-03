# dt Substep

Why the Godot layer, never the core, owns the frame-to-Tick mapping, and the bug class this prevents.

## The pattern

Clamp the per-call dt to a fixed maximum step and loop, calling `Tick(step)` repeatedly until the frame's full `delta` is consumed:

```csharp
// Godot layer (e.g. Scripts/Tavern/TavernController.cs)
private const double MaxSimStepMs = 50.0;

public override void _Process(double delta)
{
    double remaining = delta * 1000.0; // seconds -> ms
    while (remaining > 0)
    {
        double step = Math.Min(remaining, MaxSimStepMs);
        _sim.Tick(step);
        remaining -= step;
    }
}
```

This loop lives entirely in the Godot layer. `Scripts/Core/`'s `Tick(dtMs)` itself needs no change — it just needs to be safe to call multiple times per frame with a bounded `dtMs`.

## Alternative: step once per `_PhysicsProcess` tick

When the core's rate is the engine's physics rate, drive it from `_PhysicsProcess` instead. Godot calls `_PhysicsProcess` at a fixed step and catches up after a slow frame itself (bounded by the project setting `physics/common/max_physics_steps_per_frame`), so the substep loop above has nothing left to do. Shooting_001's `Scripts/Gameplay/EnemyCrowd.cs` is the example:

```csharp
public override void _PhysicsProcess(double delta)
{
    // ... feed the core its inputs ...
    Rule.Step((float)delta, ToCore(_player.GlobalPosition));
    Stepped?.Invoke();
}
```

Choose between the two drivers like this:

| Driver | Choose when |
|---|---|
| `_PhysicsProcess`, one `Step(delta)` per tick | The core runs at the physics rate and nothing multiplies its speed. Pair it with `common/physics_interpolation=true` in `project.godot` so rendering stays smooth between ticks (see `godot-core`'s `references/gotchas.md`), and run verification with `--fixed-fps 60` so each frame is exactly one physics tick (see `godot-headless`) |
| `_Process` with the clamp-and-loop above | The core is `_Process`-driven, runs in game-time units independent of the physics rate, or is sped up by a multiplier or fast-forward — a large dt then reaches `Tick` and must be split |

What does not change: the driver is in the Godot layer, never inside Core. Where Core's `Step`/`Tick` accepts a variable dt, keep the large-dt test below — the physics driver bounds dt in normal play, but a skip or a test call can still pass a large one.

## The bug class this prevents

A `Tick(dt)` implementation that does at most one "big" thing per call — e.g. spawns at most one customer, advances at most one cook job — works fine as long as callers pass small, frame-sized dt values. The constraint is invisible until something passes a *large* dt in one call: a speed-multiplier UI (2x/4x), a frame hitch, a fast-forward/skip feature. When that happens, the excess dt is silently discarded rather than reprocessed, and the simulation quietly under-executes — e.g. customer spawns go missing at 4x speed with no error, no exception, just a wrong outcome.

This is exactly the kind of bug that "looks tested" but isn't: unit tests written against small dt values never exercise the multi-item-per-call path, so the bug ships and only surfaces once a speed-multiplier feature is bolted on later.

Because `Tick` is pure C#, everything below is directly testable without the Godot runtime — see `godot-testing` for the link-reference setup that makes `dotnet test` the fast feedback loop for it.

## Checklist

When designing or reviewing a `Tick(dtMs)` method:

- [ ] `Tick` never returns early after handling "one" spawn/job/transition, leaving remaining dt unprocessed
- [ ] The driver lives in the Godot layer, not inside `Tick` itself: either a clamp-and-loop in `_Process`, or one `Step(delta)` per `_PhysicsProcess` tick (`Tick` should be dt-size-agnostic; the driver is what guarantees dt never exceeds the safe step)
- [ ] A `_PhysicsProcess`-driven core runs with physics interpolation on and is verified under `--fixed-fps`, so a frame is one tick
- [ ] Where `Tick` accepts a variable dt, at least one test calls `Tick` with a dt several multiples of the normal per-frame value and asserts nothing was silently dropped compared to the equivalent number of small-step calls
- [ ] The clamp value (`MaxSimStepMs` or equivalent) is the same value the original design assumed for "one unit of simulated time" — not an arbitrary smaller/larger number chosen for the loop
