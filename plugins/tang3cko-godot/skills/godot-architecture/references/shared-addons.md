# Shared Addons

Code that is not one game's alone lives in an addon, carried by every game that uses it as the same files. This is where the unit, the layout, what stays with the game, and the check that two games carry the same thing are written down. Everything here was run in Shooting_001 (Godot 4.7.2, .NET 10); what was not run is marked.

## The unit

One system, one addon: `addons/tang3cko_<system>/`, namespace `Tang3cko.<System>`. A system is what an engine vendor would ship as one package: Unity's Input System, Cinemachine and Localization are one package each, and Unreal's Lyra keeps its settings framework, its user and session layer and its loading screen as one plugin each. Cut along the same lines: `tang3cko_save`, `tang3cko_audio`, `tang3cko_screens`, `tang3cko_display`. Two things that cannot be used apart go in one addon and are separated inside it.

An addon holds the mechanism. The game holds the table. This is the split Lyra's GameSettings plugin makes: the plugin ships the registry, the setting classes and a generic panel, and the game owns the list of settings, their storage and their look.

| The addon has | The game hands in |
|---|---|
| the save file's layout, checksum, generations, the refusal to overwrite a newer build's save | a `SaveFormat` per kind of file: the magic, the version, the migration steps, the variable that moves the files |
| the voice limit, percent to decibels, the board that plays sounds, the bus layout check | the mix through a `MixBuilder`: each bus, each kind of sound, their caps; and which event sounds what |
| the screen stack and its rules | which screens exist and each one's rule |
| a view's shaking: trauma, its decay, the offset along each axis, how kicks combine | a `ShakeProfile` (each axis's reach and wobble, the decay, the falloff) and how hard each event kicks |
| the window mode and frame-rate plans | nothing: these are the same in every game |

A system only one game has yet is cut the same way when another game will come to use it: with no second copy to diff, take the split from how the engines cut that system. The shake addon was shaped after Unreal's camera shake pattern (an amplitude and a frequency to an axis, a scale handed down by the camera, a modifier that combines the shakes playing) and Cinemachine's impulse (a shape, a listener's gain, signals combined additive or by the largest, strength that dissipates with distance), and the game's own shake became one profile of it. Freeze the old code's outputs in a test first, so the profile is shown to be the old behaviour and not a near miss.

When two games' copies of a file differ, the difference is almost always the table, not the mechanism. Read the diff before designing: in the files this was first cut from, the settings, the mix, the key bindings and the screens each had an identical mechanism and a different table.

## Dependency direction

- An addon never names a game. No `using` of a game's namespace, no game's name in a comment.
- An addon depends only on addons below it, in one direction, and says which.
- A system does not reach into another system for a value it could be handed. Audio takes its volumes as a function from key to percentage; it does not read the settings. The game's start-up code registers each system's rows with the settings and passes changes on. Godot has no automatic discovery of settings objects (Unreal's `UDeveloperSettings` has), so the registration is written somewhere either way; writing it in the game keeps every addon usable alone.

## Layout

```
addons/tang3cko_<system>/
├── Core/
│   ├── Tang3cko.<System>.Core.csproj   # Microsoft.NET.Sdk, no GodotSharp
│   └── *.cs                            # namespace Tang3cko.<System>
├── Tests/
│   ├── Tang3cko.<System>.Tests.csproj  # xUnit, references ../Core
│   └── *Test.cs                        # namespace Tang3cko.<System>.Tests
└── *.cs                                # Godot-side scripts, compiled with the game
```

- **`Core/` is a class library without GodotSharp**, as the game's own Core is (`godot-free-core.md`), so the compiler keeps the engine out and the tests need no engine.
- **Godot-side scripts sit at the addon's root and are compiled by the game's own `.csproj`.** A node script in a second assembly is not supported: Godot registers the scripts of the game's assembly only (godotengine/godot#100949, where a maintainer writes that "using scripts from external assemblies is considered unsupported"). So the files are shared, not an assembly.
- **The addon's projects name no target framework.** The game's `Directory.Build.props` gives it, so the addon's `.csproj` files stay the same when one game moves to a newer .NET before another.
- **Core shows the Godot side only what is `public`.** The Godot-side scripts are in the game's assembly, whose name differs per game, so `InternalsVisibleTo` cannot name it.
- **No `plugin.cfg`** unless the addon has an editor plugin. Godot's docs ask for one only for editor plugins; a runtime addon is files under `addons/`.

The Core project, the same in every addon but for its two names:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <RootNamespace>Tang3cko.Save</RootNamespace>
    <AssemblyName>Tang3cko.Save.Core</AssemblyName>
    <Nullable>disable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
    <!-- Godot exports build ExportDebug and ExportRelease, which the plain SDK does not know. -->
    <Optimize Condition="'$(Configuration)' == 'ExportRelease'">true</Optimize>
    <DefineConstants Condition="'$(Configuration)' == 'ExportDebug'">$(DefineConstants);DEBUG</DefineConstants>
  </PropertyGroup>
</Project>
```

## What the game writes

Once, whatever the number of addons:

```xml
<!-- Directory.Build.props -->
<TargetFramework>net10.0</TargetFramework>
<BuildInParallel>false</BuildInParallel>

<!-- the game's .csproj: an addon's Core and Tests are projects of their own -->
<DefaultItemExcludesInProjectFolder>$(DefaultItemExcludesInProjectFolder);tmp/**;Scripts/Core/**;Tests/**;addons/*/Core/**;addons/*/Tests/**</DefaultItemExcludesInProjectFolder>
```

- `BuildInParallel` is there because a project with more than one project reference never came back from `dotnet build` inside a command sandbox (`godot-headless`, `pitfalls.md`).
- The export presets leave out `addons/*/Core/obj/*`, `addons/*/Core/bin/*` and `addons/*/Tests/*`.
- The test task runs `Tests/Tests.csproj` and then every `addons/*/Tests/*.csproj`.
- The lint scans `addons/` and reads the addons' own rules (below).

Per addon: a `ProjectReference` to its Core from the project that uses it (usually the game's Core). Nothing else. In particular an addon's Core assembly needs no entry among the export's trimmer roots: with `TrimMode` `partial`, only assemblies marked trimmable are trimmed, and an addon's Core came out of an export whole without one. Do not set `IsTrimmable` in an addon's Core.

## The same files in every game

Sharing is by copy until there is a reason to do more, and a copy drifts unless something fails when it does.

- `addons/tang3cko_rules/` belongs to no system: it holds the lint rules every addon answers to and `list-files`, which prints the SHA-256 and path of every addon file (not `bin/`, `obj/` or the `.uid` files Godot writes beside scripts, which no game tracks).
- `addons/tang3cko.sha256` is that list as kept in the repository. The lint fails when the addons differ from it. A game carries the addons it uses, so two games' lists differ as wholes; an addon is the same in both when its lines are the same in both lists. An addon is carried whole: a part of it one game does not use yet (the audio addon's music player, in a game with no music) comes along.
- A change to an addon is made in one game, the list is written again, and the addon and the list are carried to the others; there the lint passing is the proof.
- The first lint rule: a `using` in `addons/tang3cko_*/**/*.cs` names only `System`, `Godot`, `Tang3cko` or `Xunit`. It does not see a game's type written out in full.

## Cutting an addon out of a game

1. Diff the two games' copies. Sort each difference: a table (stays with the game), an improvement one game has (the addon takes it), or two different mechanisms (decide before cutting).
2. Give the addon a way to be handed the tables: a format object, a builder, a constructor argument. A `static` class with the game's constants in it cannot be shared.
3. Move the mechanism's files and their tests with `git mv`, change the namespaces, and take the game's name out of every comment.
4. Where the addon takes a behaviour the game did not have, write that test first and see it fail against the game's old code.
5. Freeze what the old code wrote. For a save format, bytes written by the code as it was before the move, loaded by the new code in a test.
6. Run the game's whole gate, then export and boot the export.

## In a second game

Five addons (display, save, screens, audio, rules) were copied from Shooting_001 into RPG_002 unchanged. `list-files` run from the first game against the second game's tree printed the first game's kept list, byte for byte. RPG_002 then built with them and passed its own unit tests, its lint, its boot and its flow cases, with its game code moved onto the addons' types; that run was made in RPG_002's own work, not repeated from the first game.

## What was not run

- An export of the second game with the addons.
- An addon's sounds, saves or screens inside an export beyond a headless boot: a release export template takes no scene path, so no harness scene runs in an export.

## Checklist

- [ ] The addon is one system, named `tang3cko_<system>` with namespace `Tang3cko.<System>`
- [ ] Nothing in the addon names a game: no `using`, no fully qualified name, no comment
- [ ] What differs between games reaches the addon as something handed in, never as an edit to the addon
- [ ] `Core/` has no GodotSharp and no target framework; Godot-side scripts are at the addon's root and compile with the game
- [ ] The addon's tests are in its `Tests/`, and the game's test task ran them
- [ ] `addons/tang3cko.sha256` was written again after the change, and the lint passed against it
- [ ] The export was made and booted after the cut
