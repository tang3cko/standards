# SimEvent Pull-Type Feed

How the Core layer reports what happened, without ever holding a Godot reference.

## The pattern

The core never pushes into Godot objects — it can't, it has no Godot types available. Instead it accumulates a list of plain-data events during `Tick()` and exposes a drain method that clears and returns them:

```csharp
namespace TinyCounter;

public enum SimEventKind
{
    CustomerSpawned,
    SeatAssigned,
    OrderPlaced,
    CookStarted,
    ServeCompleted,
    CustomerLeftAngry,
    CustomerLeft,
    QuestCompleted,
    ClosingStarted,
    DayEnded,
}

// Emitted by the core simulation and drained by the Godot layer each frame.
public sealed class SimEvent
{
    public SimEventKind Kind { get; init; }
    public int CustomerId { get; init; }
    public string ItemKey { get; init; }
    // ... one payload per Kind that needs it; not every field is meaningful for every Kind
}
```

```csharp
// Core: internal accumulation, public drain
private readonly List<SimEvent> _events = new();

public IReadOnlyList<SimEvent> DrainEvents()
{
    var drained = _events.ToArray();
    _events.Clear();
    return drained;
}
```

```csharp
// Godot layer: drain once per frame, fan out to whatever cares
public override void _Process(double delta)
{
    // ... run the dt-substep Tick loop (see dt-substep.md) ...
    foreach (var evt in _sim.DrainEvents())
    {
        switch (evt.Kind)
        {
            case SimEventKind.ServeCompleted:
                _soundDirector.PlayServe(evt.ItemKey);
                _hud.ShowServed(evt.CustomerId);
                break;
            // ...
        }
    }
}
```

A single `SimEvent` can fan out to animation, sound, and HUD simultaneously — the core doesn't know or care how many consumers there are, which is the point.

## Alternative: Core-owned C# events

A drained list is not the only Godot-free feed. The core may instead expose plain C# `event`s whose payloads contain no Godot types, raised synchronously from inside `Tick`/`Step`, and subscribed to only by the Godot layer. Shooting_001 does this: `Scripts/Core/Enemy/Crowd.cs` declares `public event Action<Vector3> Born;`, `Died`, `Departed`, `Hurt`, `Struck`, `ActionChanged`, `Exploded`, `Burned`, `Spat`, `Ignited` (raising them with e.g. `Born?.Invoke(FeetOf(i))`), and the Godot-layer `Scripts/Gameplay/EnemyCrowd.cs` re-exposes them for the views to subscribe.

```csharp
// Core: no Godot type in any payload (Vector3 here is System.Numerics.Vector3)
public event Action<Vector3> Died;
public event Action<int, EnemyActionKind, EnemyActionPhase> ActionChanged;
```

Choose between the two forms like this:

| | Drained `SimEvent` list | Core-owned C# events |
|---|---|---|
| Handlers run | Once per frame/tick, after the step, in the order the core emitted | Synchronously, in the middle of the step |
| Choose when | Consumers want the whole batch ("N things happened this frame"), a single fan-out point, or one ordered stream | Each event is independent, handlers are cheap and do not need the batch, and a typed payload per event reads better than an enum `Kind` with a superset of fields |
| Cost | One enum + superset payload class; a `switch` in the driver | A handler runs while the core's state is only partly updated, so it must not call back into the core mid-step |
| Tests assert on | The drained list after `Tick(...)` | A handler that records into a list, subscribed before the step |

The one rule that holds in both forms: **the core never holds a Godot reference.** Payloads are plain data, and only the Godot layer subscribes. If a handler needs to change core state, use the drained list or queue the work and apply it after the step.

## SimEvent vs EventChannel — which to use

Both are decoupling mechanisms, but they solve different problems and live in different layers. Don't reach for one where the other fits.

| | `SimEvent` (this pattern) | `EventChannel` (Resource, see `godot-core`) |
|---|---|---|
| Direction | Core → Godot layer, one specific consumer (the driver node) that fans out manually | Godot node → Godot node(s), any number of subscribers via `Signal` |
| Delivery model | Pull: batched, drained once per frame/Tick | Push: `Raise()` fires immediately, subscribers react synchronously |
| Producer type | Plain C# class with zero Godot dependency | `Resource` (`.tres` asset), inherently Godot-typed |
| Ordering | Naturally batches everything since the last drain — fine for "N things happened this frame" | One event per `Raise()` call — fine for a single discrete moment |
| Use when | The producer is the Core layer and must stay Godot-free | Both producer and consumer already live in the Godot layer |

In short: if the emitting code is inside `Scripts/Core/`, it must be `SimEvent` or a Core-owned C# event (see "Alternative: Core-owned C# events") — an `EventChannel` is a `Resource` and would violate the Godot-free constraint outright. If both sides are already Godot nodes, prefer `EventChannel` (or a direct node `Signal` per `godot-core`'s dependency priority ladder) over inventing a second drain-based feed inside the Godot layer.

## Design notes

- Keep `SimEvent` a single class with an enum `Kind` plus a superset of optional payload fields, not a class hierarchy — it stays trivially serializable and the Godot layer can `switch` on `Kind` without casting.
- `DrainEvents()` must clear on drain — a forgotten clear silently re-delivers stale events every subsequent frame.
- Because `SimEvent` and `DrainEvents()` are pure C#, they're exactly what an xUnit test of the Core project asserts on directly (`sim.Tick(...); Assert.Contains(events, e => e.Kind == SimEventKind.ServeCompleted)`) — see `godot-testing`.

## Checklist

When writing or reviewing an event feed against this reference:

- [ ] `SimEvent` is a single plain C# class: enum `Kind` plus a superset of optional payload fields — no class hierarchy, no Godot types
- [ ] `DrainEvents()` clears the internal list on drain, so no event is delivered twice
- [ ] If Core-owned C# events are used instead of a drained list, every payload is plain data with no Godot types, only the Godot layer subscribes, and no handler calls back into the core mid-step
- [ ] Exactly one drain site exists (drained-list form): the Godot-layer driver drains once per frame/tick and fans out; no other code calls `DrainEvents()` (a second caller would steal events)
- [ ] Emitters inside `Scripts/Core/` use `SimEvent` or Core-owned C# events, never a Godot `Resource`; Godot-node-to-Godot-node communication uses `EventChannel`/`Signal` instead of a second drain feed
- [ ] At least one Core test asserts directly on drained events after `Tick(...)` (or on events a recording handler collected)
