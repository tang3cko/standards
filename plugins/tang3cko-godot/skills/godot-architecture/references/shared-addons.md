# Shared Addons

Code that is not one game's alone lives in an addon, carried by every game that uses it as the same files. This is where the unit, the layout, what stays with the game, and the check that two games carry the same thing are written down. Everything here was run in Shooting_001 (Godot 4.7.2, .NET 10), and the samples in `tang3cko/GodotAddons` itself; what was not run is marked.

## The unit

One system, one addon: `addons/tang3cko_<system>/`, namespace `Tang3cko.<System>`. A system is what an engine vendor would ship as one package: Unity's Input System, Cinemachine and Localization are one package each, and Unreal's Lyra keeps its settings framework, its user and session layer and its loading screen as one plugin each. Cut along the same lines: `tang3cko_save`, `tang3cko_audio`, `tang3cko_screens`, `tang3cko_display`. Two things that cannot be used apart go in one addon and are separated inside it.

An addon holds the mechanism. The game holds the table. This is the split Lyra's GameSettings plugin makes: the plugin ships the registry and the setting classes, and the game owns the list of settings and their storage. Our rule is stricter than Lyra's on one point: Lyra's plugin also ships a generic panel, and an addon here is a library that puts nothing on screen. It chooses no text, no translation key, no colour, font, theme or style, and it makes no styled control; how anything is shown is the game's (see "Nothing on screen").

| The addon has | The game hands in |
|---|---|
| the save file's layout, checksum, generations, the refusal to overwrite a newer build's save | a `SaveFormat` per kind of file: the magic, the version, the migration steps, the variable that moves the files |
| the voice limit, percent to decibels, the board that plays sounds, the bus layout check | the mix through a `MixBuilder`: each bus, each kind of sound, their caps; and which event sounds what |
| the screen stack and its rules | which screens exist and each one's rule |
| a view's shaking: trauma, its decay, the offset along each axis, how kicks combine | a `ShakeProfile` (each axis's reach and wobble, the decay, the falloff) and how hard each event kicks |
| the window mode, frame-rate and graphics plans, and the applier that puts a `DisplayState` of plain integers on the window and its viewport, redoing the parts a `DisplayChange` names | the `DisplayState` built from the game's own settings and which part changed; the scale of the 3D frame when the game's differs |
| settings as data: `SettingId`, `SettingDef`, `SettingsRegistry`, `SettingsModel`, conditions that decide whether a setting shows and can change, `SettingsLayout`, `SettingsSnapshot`, and a `SettingsService` that loads, saves and announces them | the defs (each row's range, the format of its value, what it drives and depends on), the extra keys, what each setting does to the engine, and the screen |
| key bindings, capture, the bindings put on the `InputMap` and kept saved, `KeyName` and `KeyNames.Describe`, `KeyBindingService.Hint`, the rumble scale | a `KeyBindingRow` table with the default keys and a `SaveFormat`; the buttons, labels and words |
| a camera as a `CameraState` moved between prioritised `CameraShot`s by a `CameraDirector`, the stage functions (`EyeBody`, `OrbitBody`, `PanTiltAim`, `LookAtAim`, `OrbitRig`) and a `TangCamera` that writes the result to a `Camera3D` | the shots it raises, each with a goal that gives the state it wants each frame, and the correction (the shake) it hands in |

A system only one game has yet is cut the same way when another game will come to use it: with no second copy to diff, take the split from how the engines cut that system. The shake addon was shaped after Unreal's camera shake pattern (an amplitude and a frequency to an axis, a scale handed down by the camera, a modifier that combines the shakes playing) and Cinemachine's impulse (a shape, a listener's gain, signals combined additive or by the largest, strength that dissipates with distance), and the game's own shake became one profile of it. Freeze the old code's outputs in a test first, so the profile is shown to be the old behaviour and not a near miss.

When two games' copies of a file differ, the difference is almost always the table, not the mechanism. Read the diff before designing: in the files this was first cut from, the settings, the mix, the key bindings and the screens each had an identical mechanism and a different table.

## Nothing on screen

An addon is a library: it holds rules, plans, state and services, and the game decides how any of it is shown. No addon file holds text it chose to show, a translation key, a `Color`, a `Font`, a `Theme*` or `StyleBox*`, an `AddTheme*Override` call or a control it styles. What an addon knows leaves it as data (a value, an enum, a record, a state), and the game turns that into words and looks. Per addon:

- `tang3cko_settings` is headless: the data, the registry, the model and the service. `SettingDef.Format` has no default and `SettingsRegistry.Add` throws `ArgumentException` for a def without one; the addon keeps only the `SettingFormat` delegate type, and the formats (numbers, percentages, on and off, keyed words) are the game's.
- `tang3cko_input` returns binding names as data. `KeyNames.Describe(name)` gives a `KeyName` (a `KeyNameKind` of `None`, `Key`, `Mouse`, `JoyButton` or `JoyAxis`, the id and, for an axis, its sign), and `KeyBindingService.Hint(action)` gives the `KeyHint`, the action's keyboard and gamepad names. The game makes its labels and hints with its own translation keys, and its binding buttons are its own.
- `tang3cko_screens` decides which views show, not how they look: `ScreenRule.CoversBelow` (true by default) and `ScreenStack.Shown`, the top screen and every one under it down to the first that covers what is below. `ScreenHost` shows those views; the menus' colours, fonts and sizes are the game's.
- `tang3cko_display` and `tang3cko_audio` ship no counter and no placeholder content: the frame-rate label and the tunes the addon composed are not in them.
- Two ast-grep rules in `tang3cko_rules` keep it so, each with valid and invalid cases in `rule-tests/`. `addon-translates-a-literal` fails a string literal or an interpolated string passed to a call named `translate`, `Translate` or `Tr` in addon code (a variable, a field or a parameter is fine: the text then comes from the game). `addon-draws-nothing` fails the names `Color`, `Font`, `Theme*` and `StyleBox*` and any `AddTheme*Override` call in addon code; it also reports a member that merely has such a name.

## Dependency direction

- An addon never names a game. No `using` of a game's namespace, no game's name in a comment.
- An addon depends only on addons below it, in one direction, and says which in its `package.cfg` `[dependencies]`; `check-references` fails a reference the file does not list.
- A system does not reach into another system for a value it could be handed. Audio takes its volumes as a function from key to percentage; it does not read the settings. The game's start-up code registers each system's rows with the settings and passes changes on. Godot has no automatic discovery of settings objects (Unreal's `UDeveloperSettings` has), so the registration is written somewhere either way; writing it in the game keeps every addon usable alone.

## Layout

```
addons/tang3cko_<system>/
├── package.cfg                         # [package] name, display_name, version, description; [dependencies]
├── README.md
├── LICENSE
├── CHANGELOG.md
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
- **`package.cfg` is the addon's own manifest** (it is not Godot's `plugin.cfg`), an INI file that Godot's `ConfigFile` reads: `[package]` with `name`, `display_name`, `version` (major.minor.patch) and a one-sentence `description` that names no game, and `[dependencies]` with one `<name>="<minimum version>"` line for each addon it refers to, by short name (`save="0.1.0"`). It has no Godot or .NET keys.
- **`README.md`** says what the addon is for, its public surface by type, how a game wires it, what stays the game's and what its tests cover. **`LICENSE`** says all rights reserved, for use in tang3cko projects only. **`CHANGELOG.md`** starts with the entry of the version in `package.cfg`.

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

The addons are shared as copies of source files, not as an assembly: Godot registers the scripts of the game's own assembly only, and a game must build from its own committed files alone, with no network and no sibling checkout, for its export and CI. A copy drifts unless something fails when it does, so one repository holds the source and the games check what they carry.

- **One source.** `tang3cko/GodotAddons` holds every addon as the folder a game carries, `addons/tang3cko_<x>/`, with `addons/tang3cko.sha256`, the list of every addon file's hash. It checks itself with `caim test` (every addon's tests) and `caim lint`, which runs the ast-grep rules of `tang3cko_rules` from the repository's own `sgconfig.yml` (`ast-grep test` on the rule tests, then `ast-grep scan` of `addons/`) ahead of `check-references`, `check-game-names` and the list. A game finds its local clone at `../GodotAddons`, or where `TANG3CKO_ADDONS` points.
- **Releases.** The whole repository has one version: every addon's `package.cfg` carries it, a release is one tag `v<version>` on the commit that holds it, and every addon's `CHANGELOG.md` gains a line for it, even an addon that did not change (its line says so). A game takes any addons it uses at the same tag. Tags of the form `tang3cko_<x>/v<version>` were used up to 0.2.2 and stay for the games that still take from them. Between releases a changed addon's `CHANGELOG.md` starts with `Unreleased`.
- **`addons.lock`** at the game's root has one line per carried addon: `tang3cko_<x> <version> <commit> <digest>`, where the digest is the sha256 of that addon's lines of `list-files`, or `tang3cko_<x> dev` for an addon being changed in this game. `#` starts a comment.
- **`caim addons-take --addon <x> --version <v>`** takes the addon at the tag's commit. It refuses an addon that is `dev` here or whose files no longer hash to its lock digest, unless `--overwrite yes`, and an addon whose `[dependencies]` this game does not carry at the stated minimum (it names what to take first). It extracts with `git archive` into a temporary folder and checks every file against the source's list before it removes or writes anything, so a take that fails changes nothing; then it removes exactly the files of the addon's list (never `*.uid`, `bin/` or `obj/`; the `.uid` of a file that left the addon goes), copies the verified files, and writes the lock line and the list. With no arguments it reports which pinned addons differ from their lock line and re-takes only those; `dev` is left alone. `--dry yes` checks and prints without changing anything.
- **`caim addons-give --addon <x>`** hands an addon changed here back to the clone, and refuses unless its lock line says `dev`. It stages and verifies the files before it touches the clone, and refuses a clone with uncommitted changes in the addon's folder unless `--overwrite yes`. It commits and tags nothing: whoever releases bumps the version and the changelog, writes the clone's list and commits and tags there.
- **What the lint checks in a game, from its own files:** the addons against `addons/tang3cko.sha256`; each carried addon against its lock digest (an addon with no line, a line with no addon, or a digest that differs fails; `dev` is reported and not compared); `check-references`, which holds every `Tang3cko.<Name>` token and project reference to the addon's `package.cfg` `[dependencies]` (an unlisted reference, a stale or missing dependency, a malformed or missing version and a dependency needing a higher version than the one carried fail); `check-game-names`, which fails a game's name in any `.cs`, `.csproj`, `.cfg`, `.md` or `.gd` file of an addon; and the ast-grep rules of `tang3cko_rules`: `addon-names-a-game` (a `using` in `addons/tang3cko_*/**/*.cs` names only `System`, `Godot`, `Tang3cko` or `Xunit`; it does not see a game's type written out in full) and the two of "Nothing on screen".
- **`addons/tang3cko_rules/`** belongs to no system: it holds those rules and checks and `list-files`, which prints the SHA-256 and path of every addon file (not `bin/`, `obj/` or the `.uid` files Godot writes beside scripts, which each game keeps for itself).
- A game carries the addons it uses, so two games' lists differ as wholes; an addon is the same in both when its lines are the same in both lists. An addon is carried whole: a part of it one game does not use yet (the audio addon's music player, in a game with no music) comes along.
- **A change to an addon** is made in a game, because a game is where its use is proven: mark the addon `dev` in `addons.lock`, change it and prove it in the game, give it to the clone, run the clone's samples of it (see "Samples"), bump its version and changelog there, tag it, and have every game take the tag. A sample itself is changed in the clone.

## Samples

`tang3cko/GodotAddons` carries `Samples/`, a Godot project that shows addons working, so a result judged by looking (a camera's cut, a blend, a depth of field) is seen and checked in the shared repository and not only inside a game. It was first run with a cutscene on the sequence and camera addons.

- **The addons through a link.** `Samples/addons` is a symbolic link to `../addons`, so a sample runs the same files every game carries.
- **Only what it shows is compiled.** The samples' `.csproj` leaves every other addon, and every addon's `Core/` and `Tests/`, out through `DefaultItemExcludesInProjectFolder`, and references the `Core` projects of the addons it shows.
- **The repository's analyzers stay on the addons' Core projects.** `Samples/` keeps its own `Directory.Build.props` and an empty `Directory.Build.targets`, so the root's analyzers do not reach a sample's scenes, while the referenced `Core` projects still read the root's files.
- **The `.csproj` states its target framework.** On Godot 4.7.2 the import added `<TargetFramework>net8.0</TargetFramework>` to a samples `.csproj` that took its framework from `Directory.Build.props`, and kept the old file as `.csproj.old` (seen once); the `.csproj` now names `net10.0` itself, and `.gitignore` leaves out `*.csproj.old*`.
- **Checked as a game is.** `caim samples` builds and imports the project and runs each case of `Tools/SampleCheck.tscn` headless in its own launch, one verdict line each, failing on a missing verdict and on any engine `ERROR` or `WARNING` in the case's log; `caim samples-capture` saves the samples' moments as pictures in one windowed launch. Godot is pinned in the repository's `mise.toml`, as in a game.
- **A sample is not an addon.** It may name scenes, colours, text and keys of its own; the addon rules ("Nothing on screen", no game names) hold the addons, not the samples.

## Cutting an addon out of a game

1. Diff the two games' copies. Sort each difference: a table (stays with the game), an improvement one game has (the addon takes it), or two different mechanisms (decide before cutting).
2. Give the addon a way to be handed the tables: a format object, a builder, a constructor argument. A `static` class with the game's constants in it cannot be shared.
3. Move the mechanism's files and their tests with `git mv`, change the namespaces, and take the game's name out of every comment.
4. Where the addon takes a behaviour the game did not have, write that test first and see it fail against the game's old code.
5. Freeze what the old code wrote. For a save format, bytes written by the code as it was before the move, loaded by the new code in a test.
6. Run the game's whole gate, then export and boot the export.

## In a second game

Two games now carry the shared addons, taken from the tags of `tang3cko/GodotAddons`. What the sources here show is the first game's side: its `addons.lock` pins the 0.1.0 set at the first commit of the repository and audio, display, input, rules, screens and settings at 0.2.0 at the commit that moved presentation out of the addons. The second game's takes and runs of those tags are not in the sources, so they are unverified here. The first game's lint, tests, boot and flow ran after the presentation moved out of the addons (80 flow cases passed, none failed, none void), and the cases that read shown text (the settings screens, the language and the text of the HUD, the pause screen and others) gave the same values as before.

Before the shared repository existed, five addons (display, save, screens, audio, rules) were copied from Shooting_001 into RPG_002 unchanged. `list-files` run from the first game against the second game's tree printed the first game's kept list, byte for byte. RPG_002 then built with them and passed its own unit tests, its lint, its boot and its flow cases, with its game code moved onto the addons' types; that run was made in RPG_002's own work, not repeated from the first game.

## What was not run

- An export of the second game with the addons.
- An addon's sounds, saves or screens inside an export beyond a headless boot: a release export template takes no scene path, so no harness scene runs in an export.
- The second game's own gate with the 0.2.0 addons, and a take there: the sources show no run of them.

## Checklist

- [ ] The addon is one system, named `tang3cko_<system>` with namespace `Tang3cko.<System>`
- [ ] Nothing in the addon names a game: no `using`, no fully qualified name, no comment
- [ ] What differs between games reaches the addon as something handed in, never as an edit to the addon
- [ ] `Core/` has no GodotSharp and no target framework; Godot-side scripts are at the addon's root and compile with the game
- [ ] The addon's tests are in its `Tests/`, and the game's test task ran them
- [ ] Nothing in the addon is shown on screen: no text or translation key of its own, no `Color`, `Font`, `Theme*` or `StyleBox*`, no styled control; the two lint rules pass
- [ ] `package.cfg` has the version and every addon it refers to under `[dependencies]`, `README.md`, `LICENSE` and `CHANGELOG.md` are there, and the changelog starts with that version (or with `Unreleased` between releases)
- [ ] `addons/tang3cko.sha256` was written again after the change, and the lint passed against it
- [ ] An addon that has a sample passes `caim samples` in the clone after the change is given, and the pictures from `caim samples-capture` were opened
- [ ] The change was given to `GodotAddons` and released in a `v<version>` tag of the whole repository, and the games' `addons.lock` lines for it are not `dev` at release
- [ ] The export was made and booted after the cut
