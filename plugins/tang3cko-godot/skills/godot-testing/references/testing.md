# Testing Strategy

xUnit-based testing strategy using the Humble Object pattern. Only pure C# logic that does not depend on Godot nodes is tested.

## Policy

- **Framework**: xUnit (v2 packages: `xunit` + `xunit.runner.visualstudio`). xUnit v3 ships as a separate `xunit.v3` package and turns test projects into standalone executables — the link-reference pattern below works with either, but existing projects stay on v2 (security-fix-only upstream) until a deliberate migration
- **In scope**: Godot-independent pure C# logic (calculation, data transformation, validation)
- **Out of scope**: Node-based implementations, UI, scene behavior (manual verification, or future integration tests)
- **Placement**: `Tests/` as a peer directory, excluded from the main `.csproj` through `DefaultItemExcludesInProjectFolder` (the Godot SDK globs every `.cs` under the project folder; see "Excluding Tests from the game build" below)
- **Reaching the code under test**: preferred is a `ProjectReference` to a GodotSharp-free Core project (`Scripts/Core/<Name>.Core.csproj`, see `godot-architecture`'s `references/godot-free-core.md`); link references (below) are the fallback for a project that cannot split Core

## Project Structure

```
ProjectRoot/
├── {Project}.csproj           # Main project (excludes Tests)
├── Scripts/
│   └── ...
└── Tests/
    ├── Tests.csproj           # Separate project
    └── {Feature}Test.cs       # PascalCase + "Test" suffix
```

### Tests.csproj pattern (preferred): project reference to a split Core

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <RootNamespace>MyGame.Tests</RootNamespace>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>disable</Nullable>
    <IsPackable>false</IsPackable>
    <IsTestProject>true</IsTestProject>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="18.*" />
    <PackageReference Include="xunit" Version="2.*" />
    <PackageReference Include="xunit.runner.visualstudio" Version="3.*" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="../Scripts/Core/MyGame.Core.csproj" />
  </ItemGroup>
</Project>
```

The whole Core assembly is visible to the tests: no link list to maintain and no `internal` dependency to chase. This is how Shooting_001's `Tests/Tests.csproj` is built.

### Excluding Tests from the game build

`Godot.NET.Sdk` compiles every `.cs` under the project folder, so the game `.csproj` must exclude the test tree (and Core, when it is its own project, and any scratch or worktree directory inside the project folder). `<Compile Remove="Tests/**" />` is not the form to use; exclude at glob time:

```xml
<PropertyGroup>
  <DefaultItemExcludesInProjectFolder>$(DefaultItemExcludesInProjectFolder);tmp/**;Scripts/Core/**;Tests/**</DefaultItemExcludesInProjectFolder>
</PropertyGroup>
```

Without the exclusions the same types compile twice and the build fails with CS0101.

### Tests.csproj pattern (fallback): link references

Use this only when Core cannot be split into its own project.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <RootNamespace>MyGame.Tests</RootNamespace>
    <IsPackable>false</IsPackable>
    <IsTestProject>true</IsTestProject>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="18.*" />
    <PackageReference Include="xunit" Version="2.*" />
    <PackageReference Include="xunit.runner.visualstudio" Version="3.*" />
    <!-- Only needed when linked files use Godot value types (Vector2, Color, ...);
         a fully engine-free logic layer can drop this reference entirely -->
    <PackageReference Include="GodotSharp" Version="4.6.*" />
  </ItemGroup>
  <ItemGroup>
    <Compile Include="../Scripts/Inventory/InventoryStack.cs" Link="InventoryStack.cs" />
    <!-- Link only the pure-logic files that are needed -->
  </ItemGroup>
</Project>
```

`<Compile Include="../Scripts/.../*.cs" Link="..." />` **link-references** only the pure C# files from the main `Scripts/`. Files that depend on Godot nodes are never linked.

## Humble Object Pattern

Logic lives in pure C# classes separated from Godot nodes, which keeps it testable.

### Example: CraftingRecipe

```csharp
namespace MyGame;

public class CraftingRecipe
{
    public string Id { get; set; }
    public List<RecipeIngredient> Ingredients { get; set; }

    public bool Matches(IEnumerable<InventoryStack> available)
    {
        return Ingredients.All(ing =>
            available.Any(s => s.ItemId == ing.ItemId && s.Count >= ing.Count));
    }
}
```

```csharp
namespace MyGame.Tests;

public class RecipeApplierTest
{
    [Fact]
    public void Matches_ReturnsTrueWhenAllIngredientsPresent()
    {
        var recipe = new CraftingRecipe { /* ... */ };
        var inventory = new[] { new InventoryStack("iron", 2) };

        Assert.True(recipe.Matches(inventory));
    }
}
```

## Choosing What to Test

| Target | Test? |
|--------|-------|
| Pure data transformation / calculation (CraftingRecipe, InventoryLayoutCalculator) | ◎ Unit test |
| Data registry consistency (Items, Recipes) | ◎ Integrity test |
| Godot Node lifecycle | × Manual verification |
| Scene transitions / UI display | × Manual verification (future: integration test) |
| Input handling | × Manual verification |

## Running Tests

```bash
# In the Tests/ directory
dotnet test
```

## Waiting in a unit test

A test that steps a simulation until something happens ends on the **state**, never on elapsed time or a fixed number of steps. A step cap exists only as a hang guard, and running out of steps fails with a message that says so, so a stuck simulation is never mistaken for a wrong answer. Shooting_001's `Tests/Enemy/CrowdTest.cs`:

```csharp
// A hang guard only: every loop below ends on a state, and running out of ticks fails the test.
private const int HangGuard = 100000;

private static void StepUntil(Crowd crowd, Func<bool> done, Vector3 player)
{
    for (int i = 0; i < HangGuard; i++)
    {
        if (done())
            return;
        crowd.Step(Tick, player);
    }
    Assert.Fail("hang guard: the state was never reached");
}
```

A test must not read the wall clock, call `Thread.Sleep`, or assert on how many steps a state took when that count is not the behaviour under test. (In a verify scene the same guard finishes VOID instead of failing; see `verify-scene.md`.)

## Testing Classes That Reference `internal` Helpers (link-reference fallback)

This section applies only to the link-reference fallback; a `ProjectReference` to a split Core has no such constraint. When the pure logic under test depends on an `internal` class, that dependency must also be linked in `Tests.csproj` via `<Compile Include="..." Link="..." />`.

```xml
<ItemGroup>
  <Compile Include="../Scripts/Voxel/Core/MarchingCubesMesher.cs" Link="MarchingCubesMesher.cs" />
  <Compile Include="../Scripts/Voxel/Core/MarchingCubesTables.cs" Link="MarchingCubesTables.cs" />
</ItemGroup>
```

Example: `MarchingCubesMesher` references `internal MarchingCubesTables`, so linking only `MarchingCubesMesher.cs` fails to compile.

`InternalsVisibleTo` would also work, but the link approach is preferred because `Tests.csproj` then explicitly documents which pure-logic files depend on which supporting implementations.

## Checklist

- [ ] The code under test is reached by a `ProjectReference` to a GodotSharp-free Core project; if Core could not be split, every linked file is pure C# — no Godot node dependency anywhere in the link list (Godot value types are acceptable only with the `GodotSharp` package reference in place)
- [ ] With link references: every `internal` dependency of a linked file is itself linked in `Tests.csproj`, or the build breaks
- [ ] The game `.csproj` excludes `Tests/**` (and Core, when it is its own project, and any scratch directory) through `DefaultItemExcludesInProjectFolder`
- [ ] Every wait in a test ends on a state; the step cap is only a hang guard whose exhaustion fails with a distinct message, and nothing reads the clock
- [ ] Test files are `{Feature}Test.cs`, methods are `Method_Condition_ExpectedResult`, namespace is `{Project}.Tests`
- [ ] Each test reads as Arrange / Act / Assert and asserts one behavior
- [ ] `dotnet test Tests/Tests.csproj` was run (or the user was told it was not, and why)
