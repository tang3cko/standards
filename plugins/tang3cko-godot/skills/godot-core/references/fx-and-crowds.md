# Effects and Crowds: No Mid-Play Stalls, Baked Crowds, Compositor Effects

Three rendering-side patterns that fail silently or only at quit: an effect that compiles its shader pipeline the first time it plays, a crowd drawn as one mesh per enemy, and a compositor effect whose device resources are freed on the wrong thread. Worked example for the first two: Shooting_001 (`Scripts/Presentation/Fx/`, `Scripts/Presentation/CrowdView.cs`, `docs/03_development/making-effects.md`); for the third: Shooting_001 and Horror_004 (`Scripts/Presentation/SelectionHighlight.cs`, `Scripts/Presentation/StencilOutline/`).

## Compositor effects: GDScript body, C# owner, explicit release

A `CompositorEffect` runs its `_render_callback` on the render thread, and `RenderingDevice.free_rid` fails anywhere else (`ERR_RENDER_THREAD_GUARD`, Godot 4.7.2). An effect written in C# builds managed wrappers in every callback (`RenderSceneBuffersRD`, `RenderSceneDataRD`, `RDUniform`, the uniform arrays), and the garbage collector's finalizer later frees them on its own thread (godot#104263, where a maintainer answers that the rendering resources must be freed by hand). Once the rendering server has finished, `call_on_render_thread` runs the callable at once on the calling thread (`rendering_server_default.h` at 4.7.2-stable, `call_on_render_thread` and `finish`), so freeing from `_ExitTree` during quit or from `NOTIFICATION_PREDELETE` is too late.

Measured in a Horror_001 volumetric fog probe (Godot 4.7.2 mono, Vulkan, macOS): the C# effect logged 116 to 168 "free_rid can only be called from the render thread" errors and aborted at quit with `mutex lock failed: Invalid argument` in three of four runs; releasing before quit and disposing the per-frame wrappers still aborted once in three. With the effect body in GDScript and the owner below, three runs in a row exited 0 with no engine error.

1. **Write the effect in GDScript** and make it from C# with `GD.Load<GDScript>(path).New().As<CompositorEffect>()`. Set its values with `Set` and read them with `Get`; those names are strings, so cover them with a check (a test that loads the script and finds every name in `get_property_list()`).
2. **Give the effect a `release()`** that frees its RIDs inside `RenderingServer.call_on_render_thread` and then calls `RenderingServer.force_sync()` to wait; keep a `NOTIFICATION_PREDELETE` branch that frees whatever `release()` did not, without waiting.
3. **The owner releases while the game runs**, in this order: set the camera's `Compositor` to null, `Dispose()` the `Compositor`, call `release()`. Do it outside a draw callback (`Callable.CallDeferred` from `FramePostDraw`), and in a verification harness before `Quit()`.
4. **Keep the textures that follow the view on `RenderSceneBuffersRD.CreateTexture`** (a context of the effect's own), so they are freed with the viewport's buffers; free only the effect's own shaders, samplers, buffers and fixed textures.

Two traps found on the way: `RenderingDevice.get_captured_timestamp_gpu_time` returns nanoseconds on Vulkan (`drivers/vulkan/rendering_device_driver_vulkan.cpp`, `timestamp_query_result_to_time`), although the class reference says microseconds; and a `#[compute]` `.glsl` (`RDShaderFile`) keeps its old SPIR-V until the project is imported again.

## No mid-play pipeline compilation

Godot compiles a scene's shader pipelines when its nodes enter the tree, visible or not (Godot docs, "Reducing stutter from shader (pipeline) compilations"), and the compiled cache outlives the nodes. An effect instanced for the first time at the moment of an event therefore stalls that frame. Four rules prevent it:

1. **Warm every effect scene once at start.** A throwaway node puts each effect scene in the tree, rests it, and frees itself after the first drawn frame. Shooting_001's `Scripts/Presentation/Fx/FxWarmup.cs`:

```csharp
public override void _Ready()
{
    foreach (var path in Scenes)
    {
        var fx = GD.Load<PackedScene>(path).Instantiate();
        AddChild(fx);
        if (fx is IPooledFx pooled)
            pooled.Rest();
    }
    RenderingServer.FramePostDraw += Done;   // Done() unsubscribes and calls QueueFree()
}
```

   A new effect scene must be added to the warm-up list; one that is missing stalls on its first play.

2. **Pool instead of instancing at the event.** Instances are made once, kept in the tree, and played again. Shooting_001's `FxPool<T> where T : Node3D, IPooledFx`, with `IPooledFx { bool Busy { get; } void Rest(); }`: `Take(at)` returns the first instance that is not `Busy` (or grows the pool and counts it in `Grown`), moves it, and calls `ResetPhysicsInterpolation()` (see `gotchas.md`). A pool that grows in play is a sizing bug worth a counter.

3. **Per-instance values are `instance uniform`s.** A value that differs between instances (age, amount, pattern) is declared `instance uniform` in the shader and set with `SetInstanceShaderParameter`, never by duplicating the material or setting a `MaterialOverride`, whose pipelines are not precompiled by the warm-up.

4. **Gate it with a counter.** Read `Performance.Monitor.PipelineCompilationsSurface` and `PipelineCompilationsDraw` before and after a play and fail if the sum rose. Shooting_001's `Tools/Verify/UiVerify.cs` does this for its effects capture and prints `compiled_during_shot=<n>`; the shot fails when `n > 0`.

Keep the cost of a *resting* effect near zero as well: hide lights, large planes, and screen-texture effects while it rests, since a screen-texture copy runs whenever the material is drawn even at zero opacity (`docs/03_development/making-effects.md`).

## Baked (vertex-animated) crowds

For hundreds of animated enemies, draw each type as a `MultiMesh` whose vertex shader plays a baked animation from a texture, instead of a skeleton per enemy. The split of responsibility that worked in Shooting_001:

| Piece | Owner | Where |
|---|---|---|
| Which clip and frame each enemy is in, loop and blend maths, when a pose must snap | Godot-free Core | `Scripts/Core/Enemy/BakedBody.cs` (`Clip`, `Frame`, `Previous`, `PreviousFrame`, `Blend`, `Snapped`), tested by `Tests/Enemy/BakedBodyTest.cs` |
| Type-to-files table (mesh scene, animation texture, albedo, emission) | Godot layer data | `Scripts/Presentation/BakedLooks.cs` (`BakedLook` record, one entry per type) |
| Writing per-instance data each frame | Godot layer view | `Scripts/Presentation/CrowdView.cs`: `SetInstanceCustomData(instance, new Color(shown.Frame, shown.Packed, shown.PreviousFrame, shown.Blend))` |
| Reading the animation texture | Shader | `Shaders/EnemyVat.gdshader`: one texture row per baked frame, one column per vertex (column index in `UV2.x`); `INSTANCE_CUSTOM` carries the frame in the current clip, the packed current and previous clip ids, the frame in the previous clip, and the blend |

Rules:

- **Core decides frame and clip; the view only writes `INSTANCE_CUSTOM`.** The Core stays testable without the engine and the view has no animation logic.
- **Keep the data continuous across ticks, or reset.** Physics interpolation blends `INSTANCE_CUSTOM` linearly between two ticks (`gotchas.md`). Hand the shader frames that keep counting across a loop's end (it wraps them), and mark a change of clip or a jump inside one as `Snapped` so the view resets that instance.
- **The import must keep float precision.** An animation texture holds positions, not colours. If the import compresses it, the vertices land in the wrong place with no error. Shooting_001 stores it as an `.exr` and its import file sets `compress/mode=3` (VRAM Uncompressed).
- **Verify the bake numerically after import.** Compare the first texel of the imported texture with the first vertex of the first frame in the bake source, within a tolerance, and check that the mesh carries the column index in `UV2` and that every vertex reads a column inside the texture. Shooting_001's flow cases (`gaki`, `wolf`, `wanyudo`, `basan`, `tsuchigumo`, `kogumo`, `textures` in `tasks/flow/run`) do this with `Tools/Verify/FlowVerify.cs` (`GakiFirstTexel`, `GakiTexelTolerance`) and read the image with `GD.Load<Texture2D>(path).GetImage()` and `GetPixel(0, 0)`, requiring a float image format.
- **Measure, with no verdict.** Crowd cost is a measurement, not a pass/fail: a headless run prints CPU frame-time `MEASURE` lines, and GPU time and primitive counts need a real window under the shipped renderer (see `godot-headless`'s `references/rendering.md`). A run that printed no measurement is VOID.

## Checklist

- [ ] A compositor effect's body is GDScript made from C#; its owner takes it off the camera, disposes the `Compositor` and calls `release()` (render-thread free plus `force_sync`) while the game still runs, outside a draw callback; the string names used with `Set`/`Get` are covered by a check
- [ ] Every effect scene is in the start-up warm-up list, pooled instances are made once and reused, and nothing instances an effect scene at the moment of an event
- [ ] Per-instance shader values are `instance uniform`s set with `SetInstanceShaderParameter`; no duplicated material and no `MaterialOverride` on an effect
- [ ] A verification run reads `PipelineCompilationsSurface` + `PipelineCompilationsDraw` around an effect and fails when they rise
- [ ] A baked crowd's frame/clip maths is in Godot-free Core and the view only writes `INSTANCE_CUSTOM` and per-instance transforms
- [ ] Per-instance custom data stays continuous across physics ticks; clip changes and jumps reset the instance's interpolation
- [ ] The animation texture is imported without compression and its first texel was compared with the bake source after import
