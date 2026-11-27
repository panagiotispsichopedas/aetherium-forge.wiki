# Tech stack

Every technology Aetherium Forge uses, and **how** and **why** it is used. Versions are pinned in [`Directory.Packages.props`](https://github.com/panagiotispsichopedas/aetherium-forge/blob/develop/Directory.Packages.props) (central package management) and the SDK in [`global.json`](https://github.com/panagiotispsichopedas/aetherium-forge/blob/develop/global.json).

> Legend: **in use** = referenced by code on `develop` · **M2** = built on `feature/m2-imaging`, arriving with the M2 merge · **planned** = designed, not added yet.

| Concern | Technology | State |
|---|---|---|
| Language and runtime | .NET 10 (LTS), C# (latest) | in use |
| GPU inference | ONNX Runtime + DirectML (`Microsoft.ML.OnnxRuntime.DirectML` 1.24.x) | M2 |
| DDS decode / BC7 encode | texconv (DirectXTex), pinned `may2026` | M2 |
| BSA decompression | `K4os.Compression.LZ4.Streams` | in use |
| Job store | `Microsoft.Data.Sqlite` (WAL mode) | in use |
| Rules persistence | `System.Text.Json` with source generation | in use |
| Logging | `Microsoft.Extensions.Logging` (source-generated `LoggerMessage`); Serilog file sink planned | in use / planned |
| Versioning | MinVer (from git tags) | in use |
| Tests | xUnit v3 on Microsoft.Testing.Platform, code coverage extension | in use |
| CI / releases | GitHub Actions on `windows-latest` | in use |
| GPU interop | `AetheriumForge.Native` with `LibraryImport` (DXGI) | planned (M2b) |
| UI | Avalonia 11 + CommunityToolkit.Mvvm | planned (M4) |
| Model conversion (developer-only) | Python, PyTorch, `onnx`, `onnxscript`, `onnxruntime` | M2 |

---

## .NET 10 and C#

- **Target:** `net10.0-windows`, runtime identifier `win-x64`, set once in `Directory.Build.props` for every project. DirectML only exists on Windows, so there is no cross-platform target.
- **Strictness:** `Nullable` enabled, `TreatWarningsAsErrors`, `EnforceCodeStyleInBuild`, `AnalysisLevel` `latest-recommended`, and `GenerateDocumentationFile` (every public API needs XML docs or the build fails). Builds are `Deterministic`.
- **Language features in use:** records for immutable data (`BsaEntry`, `GapEntry`, `GroupRule`, `ForgeRules`), collection expressions, `Span<T>` and `stackalloc` for header parsing, `RandomAccess` positional reads on a `SafeFileHandle` (lock-free concurrent archive reads), `[GeneratedRegex]` for the CrashLogger parser, `IAsyncEnumerable<T>` for streaming jobs out of SQLite, `TimeProvider` for testable timestamps.
- **Async:** all I/O is async with `ConfigureAwait(false)` in library code. CPU-bound header reads use `Parallel.For` with a per-thread buffer.

## ONNX Runtime + DirectML

**What:** ONNX Runtime runs the upscaling model; the DirectML execution provider runs it on any DirectX 12 GPU (NVIDIA, AMD, Intel) without CUDA.

**How it is used (M2):**

```csharp
var so = new SessionOptions();
so.AppendExecutionProvider_DML(deviceId);          // DXGI adapter index
so.EnableMemoryPattern = false;                    // required by DirectML
so.ExecutionMode = ExecutionMode.ORT_SEQUENTIAL;   // required by DirectML
so.GraphOptimizationLevel = GraphOptimizationLevel.ORT_ENABLE_ALL;
using var session = new InferenceSession(modelPath, so);
```

- One session per model, created lazily and reused for the whole run; one GPU worker per adapter.
- Input is an NCHW RGB tensor with values 0–1, `float32` or `float16` depending on the model; `OnnxModelRunner` detects the tensor types and converts at the boundary. The image is processed in overlapping tiles (`TiledUpscaler`, default 384 px with 24 px overlap, never below 64 px) so video memory stays bounded and Pause/Stop act between tiles.
- The scale factor comes from the model's `scale` metadata entry, or from a probe (run a 16×16 input and compare the output size).
- An out-of-memory exception from ORT halves the tile size and retries the image.

**Why DirectML is pinned at 1.24.x:** the DirectML builds of ONNX Runtime are in sustained engineering and lag the CPU package (1.24.x vs 1.32.x at the time of pinning). `Microsoft.ML.OnnxRuntime.DirectML` 1.24.4 is the newest DirectML build, so the version is pinned there on purpose rather than following the CPU package. Do not "upgrade" it to a CPU-only version number; that package does not exist for DirectML.

**Alternatives rejected:** CUDA/TensorRT (NVIDIA only, large redistributables), ncnn/Vulkan (what the Python prototype used; no first-class .NET binding), Python at runtime (see [FAQ](FAQ)).

## texconv / DirectXTex

**What:** Microsoft's command-line texture converter from DirectXTex (MIT). It reads every DDS format Skyrim uses (BC1–BC7, legacy and DX10 headers) and encodes BC7 on the GPU.

**How it is used (M2):**

- **Pinned and verified.** `tools\fetch-tools.ps1` downloads `texconv.exe` from the DirectXTex `may2026` GitHub release and checks its SHA-256 before installing it into `tools\`. `-From <path>` copies an existing copy instead, but the hash must still match, so only the exact pinned build is accepted. The binary is never committed.
- **Decode to raw, uncompressed DDS, not PNG.** `Imaging/Texconv` decodes the top mip of the source to an uncompressed DX10 DDS: `-nologo -y -ft dds -f R8G8B8A8_UNORM -dx10 -m 1 -tu -o <folder>`. That file is a fixed header followed by raw RGBA bytes, so `Imaging/RawDds` reads the pixels straight into memory with no image library. There is no zlib compression or decompression as in a PNG round trip (twice per texture), so it is faster, and it is exact.
- **No accidental gamma change.** texconv converts gamma whenever the input and output formats differ in sRGB-ness. So sRGB sources (for example `BC7_UNORM_SRGB`) decode to `R8G8B8A8_UNORM_SRGB`, the intermediate file is tagged with the same sRGB-ness as the BC7 target when encoding, and neither `-srgbi` nor `-srgbo` is passed. Pixel values pass through unchanged.
- **Encode BC7 with mipmaps.** After post-processing, the image is written as an uncompressed RGBA DDS and encoded with `-f BC7_UNORM` (or `BC7_UNORM_SRGB`) `-m 0` (full mip chain). The GPU encoder is tried first; on failure the encode is retried once with `-nogpu`. The result is written in the work folder and then moved into place.
- texconv accepts many files per call, which amortises process start-up across a batch.

## K4os LZ4 (BSA)

**What:** `K4os.Compression.LZ4.Streams`, a managed LZ4 implementation.

**How it is used:** Skyrim SE archives store each compressed file as a `u32` original size followed by an **LZ4 frame**. `BsaReader` wraps the file's byte range in an `ArchiveRegionStream` (positional reads on the shared handle), buffers it, and decodes it with `LZ4Stream.Decode`. Because LZ4 frames decode as a stream, `BsaReader.ReadPrefix` decodes only the first 148 bytes of each texture to read its DDS header, which makes scanning thousands of textures fast. The planned BSA writer (M6) uses the same library to compress with the default level.

## Microsoft.Data.Sqlite (job store)

**What:** the ADO.NET provider for SQLite.

**How it is used:** `JobStore` keeps one database per project with three tables: `project` (key/value settings), `job` (one row per texture: path, source archive, source size, format, kind, group, target, model, state, attempts, error, seconds, finished time) and `run` (run history).

- **WAL mode** (`PRAGMA journal_mode=WAL`) so readers (the UI) never block the writer (the pipeline).
- **One pooled connection per operation**, so the store is safe to call from several pipeline workers at once. SQLite serialises writers; the provider retries while the database is busy.
- **Upserts** keep a `Done` job's state, error and timing, so a rescan never throws away finished work; other jobs take the new state.
- **Rescan** loads the new gap set into a temporary table and marks every job outside it `Skipped` with the error `now provided by a mod`.
- **Crash recovery** (`RequeueInterruptedAsync`) returns interrupted jobs to `Queued`.
- `GetJobsAsync` streams rows with `IAsyncEnumerable<JobRecord>`, so thousands of jobs never sit in memory at once.

## System.Text.Json (rules)

**What:** the built-in JSON serializer, used with a **source-generated** context (`ForgeRulesJsonContext`).

**How it is used:** the rules file is camelCase JSON with enums as strings (`"kinds": ["Normal"]`), comments and trailing commas allowed, nulls omitted when writing, indented output. Reading goes through mutable document classes so omitted properties keep their defaults, then maps to immutable records and validates them (non-empty names and patterns, positive caps, `maxFactor ≥ 1`, and so on). Saving writes a temporary file and moves it into place, so a crash never leaves a half-written rules file. Source generation means no reflection at run time (trimming-safe). See [Rules and Texture Kinds](Rules-and-Texture-Kinds).

## MinVer

**What:** a build-time package that computes the version from git tags.

**How it is used:** `MinVerTagPrefix` is `v`, so a tag `v0.1.0` produces version `0.1.0`. Untagged commits get a pre-release such as `0.0.0-alpha.0.N` (`MinVerDefaultPreReleaseIdentifiers` = `alpha.0`). Never hard-code `<Version>`. CI checks out with `fetch-depth: 0` because MinVer needs the tags and history. See [Contributing and Releases](Contributing-and-Releases).

## xUnit v3 on Microsoft.Testing.Platform

**What:** xUnit v3 test projects are standalone executables (`OutputType` `Exe`) that run on **Microsoft.Testing.Platform (MTP)** instead of VSTest.

**How it is used:** `global.json` selects the runner (`"test": { "runner": "Microsoft.Testing.Platform" }`), so `dotnet test` uses the MTP command line: `dotnet test --solution AetheriumForge.slnx`. Coverage comes from `Microsoft.Testing.Extensions.CodeCoverage` (`--coverage --coverage-output-format cobertura`). Test names follow `MethodName_StateUnderTest_ExpectedBehavior` with Arrange-Act-Assert. Integration tests that need the game or a GPU are gated by environment variables; see [Building and Testing](Building-and-Testing).

## GitHub Actions

Two workflows, both on `windows-latest`, both using `actions/setup-dotnet` with `global-json-file: global.json`:

- **CI** (`ci.yml`): on every push and pull request to `main` and `develop` (and manually). Restore → build (Release) → test with coverage → upload test results. Produces no packages. Concurrent runs for the same ref cancel each other.
- **Release** (`release.yml`): only on a `vX.Y.Z` tag. It first checks that the tagged commit is on `main` and fails otherwise. Then build, test, `dotnet publish` the app, zip it as `AetheriumForge-vX.Y.Z-win-x64.zip`, and create a **draft** GitHub release with generated notes. Until the app project exists, the packaging step is skipped with a notice.

## Planned components

- **`AetheriumForge.Native` (M2b):** DXGI interop through `LibraryImport` (source-generated P/Invoke) with `AllowUnsafeBlocks`: `IDXGIFactory6::EnumAdapterByGpuPreference` to list adapters and `IDXGIAdapter3::QueryVideoMemoryInfo` for the memory budget. Keeping it separate keeps Core free of unsafe code. See [GPU Auto Profile](GPU-Auto-Profile).
- **Avalonia 11 (M4):** cross-platform XAML UI framework, used here on Windows only, with the Fluent theme, the `DataGrid` package for the virtualised queue, and CommunityToolkit.Mvvm for view models. SkiaSharp comes with Avalonia and is available for image display and CPU-side image operations.
- **Serilog:** a structured file sink behind `Microsoft.Extensions.Logging`, also streamed to the UI log panel.
- **Microsoft.Extensions.Hosting:** dependency injection, options and the background pipeline service.

## Python (developer-side only)

Python is used **only** by contributors to convert PyTorch `.pth` weights to ONNX (`tools/convert_model.py`). The app never runs Python and end users never install it. See [Python Model Conversion](Python-Model-Conversion).
