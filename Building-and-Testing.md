# Building and testing

## Prerequisites

- Windows 10 or 11, x64.
- The **.NET 10 SDK**. [`global.json`](https://github.com/panagiotispsichopedas/aetherium-forge/blob/develop/global.json) pins version `10.0.401` with `rollForward: latestFeature`, so any 10.0.4xx or later 10.0 feature band works; prereleases are not allowed.
- Git. PowerShell 7 or Windows PowerShell 5.1 for the helper scripts.
- An IDE is optional: Visual Studio 2026, JetBrains Rider, or VS Code with C# Dev Kit all open `AetheriumForge.slnx`.
- For GPU work (M2 onward): a DirectX 12 GPU and a current driver.

Check the SDK:

```powershell
dotnet --version
```

## Clone

```powershell
git clone https://github.com/panagiotispsichopedas/aetherium-forge.git
```

```powershell
cd aetherium-forge
```

```powershell
git switch develop
```

Work happens on `develop` and feature branches; `main` holds releases only.

## Fetch the tools

`texconv.exe` (DirectXTex, MIT) is not committed. The fetch script downloads the pinned `may2026` release and verifies its SHA-256; it refuses any other build:

```powershell
.\tools\fetch-tools.ps1
```

Options: `-From <path>` copies an existing `texconv.exe` instead of downloading (the hash must still match); `-Force` replaces an existing copy. The script arrives with the M2 imaging work; the M1 code and tests do not need texconv.

## Build

```powershell
dotnet build AetheriumForge.slnx
```

Build settings that apply to every project (`Directory.Build.props`):

| Setting | Value | Effect |
|---|---|---|
| `TargetFramework` / `RuntimeIdentifier` | `net10.0-windows` / `win-x64` | Windows x64 only |
| `Nullable` | `enable` | Nullable reference types |
| `TreatWarningsAsErrors` | `true` | **Any warning fails the build** |
| `EnforceCodeStyleInBuild` | `true` | `.editorconfig` style rules run at build time |
| `AnalysisLevel` | `latest-recommended` | .NET analysers |
| `GenerateDocumentationFile` | `true` | Missing XML docs on public APIs fail the build |
| MinVer | tag prefix `v` | Version from git tags |

Package versions are central in `Directory.Packages.props`; never put a `Version` on a `PackageReference`.

## Test

```powershell
dotnet test --solution AetheriumForge.slnx
```

The test project uses **xUnit v3**, which builds the tests as an executable, on **Microsoft.Testing.Platform (MTP)**. `global.json` selects MTP (`"test": { "runner": "Microsoft.Testing.Platform" }`), so `dotnet test` takes MTP arguments: note `--solution` instead of a positional path.

Useful variations:

```powershell
dotnet test --solution AetheriumForge.slnx --configuration Release --coverage --coverage-output-format cobertura --results-directory TestResults
```

```powershell
dotnet test --project tests\AetheriumForge.Core.Tests\AetheriumForge.Core.Tests.csproj
```

You can also run the test executable directly from `bin\` and pass MTP options such as `--filter-method`.

### Conventions

- Test method names: `MethodName_StateUnderTest_ExpectedBehavior` (CA1707 is suppressed in the test project for this).
- Arrange-Act-Assert, one behaviour per test.
- Mock only external dependencies. OS access in Core goes through `IRegistryReader`, `IFileSystemProbe` and `IKnownFolderProvider`, which the tests fake.
- No game files in the repository: BSA tests build synthetic archives in memory (`TestBsaBuilder`), and DDS tests use generated headers (`DdsTestData`).

## Gated integration tests

Some tests need things that cannot live in the repository or in CI: the game's archives, the texconv binary, an ONNX model or a GPU. They are **skipped** unless an environment variable points at the resource, so a plain `dotnet test` and CI stay green without them.

| Variable | Points to | Used by | State |
|---|---|---|---|
| `AETHERIUM_SKYRIM_DATA` | The game's `Data` folder, for example `<Skyrim folder>\Data` | `BsaReaderVanillaTests`: reads every vanilla `Skyrim - Textures*.bsa` and asserts **zero** hash mismatches ([BSA Format](BSA-Format#the-round-trip-requirement)) | M1 |
| `AETHERIUM_TEXCONV` | A `texconv.exe` (normally `tools\texconv.exe`) | `TexconvIntegrationTests`: decode and BC7 encode through the real binary | M2 |
| `AETHERIUM_TEST_MODEL` | A real `.onnx` model, for example `models\realesr-general-x4v3.onnx` from `models-v1` | `OnnxModelRunnerTests`: runs the model through `TiledUpscaler` and checks the output (CPU, or GPU with the next variable) | M2 |
| `AETHERIUM_TEST_DIRECTML` | `1` | Runs the DirectML provider test (a generated ×4 nearest-neighbour model; tiled output must be exact) and runs the `AETHERIUM_TEST_MODEL` test on the GPU | M2 |
| `AETHERIUM_TEST_DIRECTML_DEVICE` | An adapter index (default `0`) | Which GPU the DirectML test uses | M2 |

Skipped tests are reported as **skipped** (xUnit v3 `Assert.SkipWhen` / `Assert.SkipUnless`), not as passed.

Set them for the current PowerShell session, then run the tests:

```powershell
$env:AETHERIUM_SKYRIM_DATA = '<Skyrim folder>\Data'
```

```powershell
$env:AETHERIUM_TEXCONV = (Resolve-Path .\tools\texconv.exe).Path
```

```powershell
$env:AETHERIUM_TEST_MODEL = (Resolve-Path .\models\realesr-general-x4v3.onnx).Path
```

```powershell
$env:AETHERIUM_TEST_DIRECTML = '1'
```

```powershell
dotnet test --solution AetheriumForge.slnx
```

Use the compact `realesr-general-x4v3` model for tests: it is small and fast. Download it from the [`models-v1`](https://github.com/panagiotispsichopedas/aetherium-forge/releases/tag/models-v1) release into `models\`, or build it yourself ([Python Model Conversion](Python-Model-Conversion)).

## CI

The CI workflow runs the same restore, build (Release) and test-with-coverage commands on `windows-latest` for every push and pull request on `main` and `develop`, and uploads the results as the `test-results` artifact. The gated variables are not set in CI, so those tests are skipped there. See [Contributing and Releases](Contributing-and-Releases).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `A compatible .NET SDK was not found` | Install a .NET 10 SDK at feature band 10.0.4xx or later |
| `dotnet test` complains about unknown arguments or no tests | You are passing VSTest-style arguments. Use `--solution` / `--project`; MTP is selected by `global.json` |
| Build fails on a warning | Warnings are errors. Fix the warning; do not suppress it without a reason in review |
| MinVer prints `0.0.0-alpha.0.N` | Normal for an untagged commit or a shallow clone |
| `texconv.exe hash mismatch` | The file is not the pinned DirectXTex `may2026` build. Delete it and rerun `.\tools\fetch-tools.ps1` |
