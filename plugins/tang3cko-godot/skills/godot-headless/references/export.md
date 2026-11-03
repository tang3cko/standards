# Exporting from the CLI (Windows from macOS)

Exporting a Godot 4.x + .NET project headless, without the Editor. Worked example: Shooting_001's `tasks/export-windows/run` and the "Exporting for Windows" section of its `docs/03_development/README.md`. The C# build step is what makes a .NET export differ from a plain one: Godot runs `dotnet publish` for the target runtime, and that is where most failures come from.

## Prerequisites

All three must hold before the first export; each one fails in its own confusing way when missing.

1. **A `.sln` beside the project.** `dotnet publish` during a .NET export needs `<Name>.sln` next to `project.godot` and the game `.csproj`.
2. **Runtime packs for the target.** Publishing for `win-x64` downloads the Windows runtime packs into `~/.nuget` on the first export, so that export needs network access and must run outside a command sandbox that blocks it.
3. **Export templates of the engine's exact version.** The preset in `export_presets.cfg` names the release template file; Shooting_001's preset points at `tmp/export-templates/windows_release_x86_64.exe`, taken from `Godot_v<version>-stable_mono_export_templates.tpz` of the same engine version. After an engine upgrade, extract the matching templates again. Templates of another version fail or produce a build that does not match the engine.

`export_presets.cfg` must be tracked (see `pitfalls.md`) or the preset does not exist on a fresh clone.

## The SDK redirect: `global.json` `paths`

Godot's export runs the `dotnet` at `/usr/local/share/dotnet/dotnet` when that file exists and does not use `PATH`. When the project's SDK comes from a version manager instead, the export then uses the wrong SDK. Shooting_001's remedy, from its `caim.toml` comment: pin the SDK in `global.json` and add a `paths` list so any `dotnet` muxer looks in a project-local `.dotnet` first.

```json
{
  "sdk": {
    "version": "10.0.300",
    "rollForward": "disable",
    "paths": [".dotnet", "$host$"]
  }
}
```

`.dotnet` is a symlink to the version manager's SDK root, created by the project's setup step (`ln -sfn "$DOTNET_ROOT" .dotnet`). This is an observation from one project and one machine setup, not Godot documentation; if the export picks up the right SDK without it, it is not needed.

Shooting_001's `build` task also passes `-p:UseSharedCompilation=false` to `dotnet build`; the project does not record why, so treat it as that project's choice, not a rule.

## The export command and its check

```bash
Godot --headless --path "$ROOT" --log-file "$LOG" --export-release "Windows Desktop" "$OUT/$NAME.exe"
```

The exit code does not tell whether the export worked. Check the log and the outputs, and fail on either:

```bash
errors="$(grep -a -E 'ERROR|SCRIPT ERROR|Unhandled exception' "$LOG" || true)"
[[ -n "$errors" ]] && { printf '%s\n' "$errors"; echo "FAIL: the export log has errors"; exit 1; }
for need in "$OUT/$NAME.exe" "$OUT/data_${NAME}_windows_x86_64/$NAME.dll"; do
  [[ -f "$need" ]] || { echo "FAIL: the export did not write $need"; exit 1; }
done
```

- The game assembly sits in a `data_<Name>_windows_x86_64/` folder beside the exe; a missing `<Name>.dll` means the C# publish step did not run or failed.
- Zip the output folder only after the check passes.
- The export holds `.godot/` and the `obj/` and `bin/` trees, so it takes turns with import, the Editor, build and test (see `SKILL.md` Core Rule 4).
- An export does not prove the build runs. Starting it needs a Windows machine.

## Checklist

- [ ] `<Name>.sln` exists beside the project, the Windows runtime packs are available, and export templates of the engine's exact version are in the path the preset names
- [ ] `export_presets.cfg` is tracked, and the SDK the export uses is the one the project pins (`global.json`, and a `paths` redirect if a version manager provides it)
- [ ] The export ran with `--log-file`, the log has no `ERROR`/`SCRIPT ERROR`/`Unhandled exception` line, and the executable and the game assembly exist
- [ ] The export did not run concurrently with import, the Editor, build, or test in the same checkout
- [ ] The result is reported as exported, not as working: nothing ran the build on the target platform
