# Architecture

This page describes how the code is organised today, how data flows through the modules that exist, and how the processing pipeline is planned. The authoritative design is [`IMPLEMENTATION_GUIDE.md`](https://github.com/panagiotispsichopedas/aetherium-forge/blob/develop/IMPLEMENTATION_GUIDE.md); section numbers (§) below refer to it.

> Legend: **(M1)** merged into `develop` · **(M2)** built on `feature/m2-imaging`, not yet merged · **(planned)** designed, not started.

## Solution layout

The solution file is `AetheriumForge.slnx` (the XML solution format). Shared build settings live in `Directory.Build.props` and package versions in `Directory.Packages.props` (central package management).

```
AetheriumForge.slnx
global.json                    SDK pin + Microsoft.Testing.Platform test runner
Directory.Build.props          net10.0-windows, win-x64, nullable, warnings as errors, MinVer
Directory.Packages.props       central package versions
src/
  AetheriumForge.Core/         all logic, no UI, unit-testable
  AetheriumForge.Native/       (planned, M2b) DXGI interop via LibraryImport
  AetheriumForge.App/          (planned, M4) Avalonia desktop UI
tests/
  AetheriumForge.Core.Tests/   xUnit v3 on Microsoft.Testing.Platform
tools/                         fetch-tools.ps1 (texconv), convert_model.py (.pth → ONNX) (M2)
assets/                        icon sources
```

Every project targets `net10.0-windows` with runtime identifier `win-x64`. DirectML is Windows-only, so there is no cross-platform build.

### Why Core has no UI and no P/Invoke

`AetheriumForge.Core` holds every algorithm so it can be tested without a window, a GPU, or the game. Operating-system access goes through small interfaces (`IRegistryReader`, `IFileSystemProbe`, `IKnownFolderProvider`) with Windows implementations, so tests substitute fakes. Native interop that needs unsafe code (DXGI, optionally NVML) is kept out of Core in a separate `AetheriumForge.Native` project (§4.2, §9).

## Core modules

| Folder | State | Types | Responsibility |
|---|---|---|---|
| `Common/` | M1 | `GamePath` | Canonical resource paths: lowercase, backslash separators, and the comparer used everywhere |
| `Discovery/` | M1 | `GameLocator`, `ProfileLocator`, `DriveAdvisor`, `VdfParser`, `GameInstall`, `GameStore` | Find the game (Steam, Bethesda key, GOG, Epic), the profile files, and the best working drive |
| `Game/` | M1 | `GameProfileLoader`, `IniArchiveList`, `PluginListParser`, `LoadOrderBuilder`, `PluginArchives`, `ResourceGraph`, `GapEntry` | Work out what the game loads and from where; compute the gap set |
| `Archives/` | M1 | `BsaReader`, `BsaEntry`, `TesHash`, `ArchiveRegionStream` | Read SSE v105 BSA archives; the TES4 path hash |
| `Textures/` | M1 | `TextureScanner`, `DdsHeader`, `TextureClassifier`, `TextureKind`, `ScanResult` | Run the scan end to end; parse DDS headers; classify by suffix |
| `Rules/` | M1 | `ForgeRules`, `GroupRule`, `RuleEvaluator`, `SkipReason`, `TextureDecision` | Editable rules (JSON), and the per-texture decision: skip, or group + model + target size |
| `Jobs/` | M1 | `JobStore`, `JobRecord`, `JobState`, `ScanImporter` | SQLite job store, crash recovery, rescan |
| `Imaging/` | M2 | `Texconv`, `RawDds`, `ImageOps`, `ResizeFilter`, `PlanarImage`, `RgbaImage`, `IUpscaler` | texconv runner, raw DDS read/write, channel split/merge, Pillow-compatible Lanczos/bicubic resize, normal renormalisation |
| `Imaging/Upscaling/` | M2 | `OnnxModelRunner`, `TiledUpscaler`, `TileGrid`, `ModelCatalog`, `ModelSidecar`, `UpscalerFactory` | ONNX Runtime session (DirectML or CPU, FP32 or FP16 tensors), tiling with out-of-memory fallback, model folder and sidecars |
| `Pipeline/` | M2/M3 | `PauseTokenSource` (+ `ForgePipeline`, `PipelineProgress` in M3) | Async pause gate; bounded channel pipeline |
| `Archives/` writer, `Plugins/`, `Packaging/` | planned (M6) | `BsaWriter`, `EslPluginWriter`, `ArchivePlanner`, `ModPackager`, `FomodWriter` | Build the output mod |

## Data flow of a scan (M1, working today)

```
GameLocator.FindAllAsync() ──► GameInstall (game folder, store, version)
        │
ProfileLocator.Locate(store) ──► GameProfilePaths (INI folder, plugins.txt)
        │
GameProfileLoader.LoadAsync(...) ──► GameProfile
        │   reads Skyrim_Default.ini → Skyrim.ini → SkyrimCustom.ini   (IniArchiveList)
        │   reads plugins.txt (or a CrashLogger log as fallback)        (PluginListParser)
        │   reads Skyrim.ccc                                            (PluginListParser)
        │   builds the load order                                       (LoadOrderBuilder)
        │   lists the archives of each plugin                           (PluginArchives)
        ▼
TextureScanner.ScanAsync(profile, rules) ──► ScanResult
        │   1. enumerate loose Data\textures\**\*.dds
        │   2. split archives into base (INI + implicit masters + CC) and mod archives
        │   3. read mod archive directories        → "provided by a mod" set
        │   4. read base archive directories       → path → winning base archive
        │   5. ResourceGraph.ComputeGapSet(rules.IsExcluded)
        │   6. in parallel: read each gap's DDS header (partial LZ4 decode), RuleEvaluator.Evaluate
        ▼
ScanImporter.ImportAsync(store, result) ──► JobStore (SQLite)
            upsert jobs (Done jobs keep their state), then mark jobs
            that left the gap set as Skipped "now provided by a mod"
```

The scan opens each archive once. `BsaReader` parses the directory up front and reads file data with positional reads on a shared handle, so header reads run in parallel from many threads without locks. Reading a DDS header decompresses only the first 148 bytes of the LZ4 frame (`BsaReader.ReadPrefix`).

On the reference install, the scan reproduces the 3,433 vanilla textures of the earlier prototype with identical targets, plus the Creation Club and `_ResourcePack.bsa` textures.

See [Skyrim Resource Loading](Skyrim-Resource-Loading) for the tiers and [Rules and Texture Kinds](Rules-and-Texture-Kinds) for the decision logic.

## Per-texture processing (M2, in progress)

Each queued job goes through these steps (§10):

1. **Extract** the DDS from its source archive into the work folder.
2. **Decode** with texconv to uncompressed `R8G8B8A8_UNORM` (or `_SRGB` for sRGB sources, so no gamma change). Aetherium Forge uses a raw, uncompressed DDS as the interchange format instead of PNG (see [Tech Stack](Tech-Stack#texconv--directxtex)).
3. **Split** RGB from alpha. Alpha is kept only if some pixel is below 255.
4. **Upscale** RGB with the group's model: tiled ONNX inference on the GPU through DirectML.
5. **Resize** to the target size, keeping the aspect ratio.
6. **Normal maps:** convert to vectors (`v = rgb / 127.5 − 1`), multiply X and Y by the group's normal strength, clamp Z to at least 0.05, normalise, convert back. Alpha (specular) never goes through the AI; it is resized with bicubic filtering.
7. **Merge alpha** back if it was kept.
8. **Encode** with texconv to `BC7_UNORM` with a full mip chain (GPU-accelerated).
9. **Commit atomically:** move the finished DDS into the output tree, then mark the job `Done`. Only this step makes a job count as finished.

### Tiled inference

The upscaler (`IUpscaler`, implemented by `TiledUpscaler` over an `OnnxModelRunner`) takes a three-channel planar float image (values 0–1) and returns one `Scale` times larger. Internally it cuts the image into overlapping tiles (default 384 px, overlap 24 px), runs each tile, crops the overlap from the output, and writes it into the result. Between tiles it checks the pause gate and the cancellation token, so Pause takes effect within about one tile and Stop never leaves a half-written file. On an out-of-video-memory error it halves the tile size (not below 64 px) and retries the image; the reduced size sticks for later images. The [GPU Auto Profile](GPU-Auto-Profile) picks the starting tile size.

## Pipeline plan (M3)

```
[Scan] → JobStore (SQLite)
          │
          ▼
 Producer ─► Channel<Job>(8) ─► Decode (CPU, N workers)
                              ─► Channel(4) ─► Upscale (GPU, 1 worker per adapter, tiled)
                              ─► Channel(4) ─► Post-process (CPU, N workers)
                              ─► Channel(4) ─► Encode (texconv, 2 workers) ─► Commit
```

- **Bounded channels** (`System.Threading.Channels`) keep memory flat and keep the GPU fed.
- **One GPU worker per adapter**: DirectML sessions are not designed for parallel runs on one adapter. One ONNX session per model, created lazily and reused for the whole run.
- **Pause:** `PauseTokenSource`, an async manual-reset gate, checked by the producer, by every stage before each item, and by the upscaler between tiles.
- **Stop:** cancel the token; each stage finishes or abandons its item; abandoned items return to `Queued`.
- **Crash or power loss:** on start, `JobStore.RequeueInterruptedAsync` (M1) returns every job that is not `Done`, `Failed`, `Skipped` or `Queued` (that is, `Running`) to `Queued`, and the work folder is wiped.
- **ETA:** an exponential moving average of seconds per source megapixel, per model, times the remaining megapixels. Texture sizes range from 128² to 2048², so a per-item average would be useless.

## Packaging plan (M6)

1. Sort finished textures by path and fill archives up to about 1.9 GB each (offsets are 32-bit; about 2 GB is the community-safe limit).
2. Two archives per plugin: `AetheriumForge - Textures NN.bsa` and `AetheriumForge - Textures NN - Textures.bsa`.
3. One ESL-flagged plugin per archive pair (`AetheriumForge - Textures NN.esp`): a `TES4` header record only (flag `0x200`, `HEDR` version 1.70, no masters, no records). The game loads both archives for it.
4. Validate each archive by reopening it with `BsaReader` and byte-comparing a sample.
5. FOMOD `fomod\info.xml`, a readme with load-order guidance, and a zip of everything.

## UI plan (M4–M5)

An Avalonia 11 app with MVVM (CommunityToolkit.Mvvm): **Scan**, **Rules**, **Queue** (virtualised `DataGrid`), **Run** (Start/Pause/Resume/Stop, per-stage lanes, ETA, GPU memory), **Compare** (before/after slider), **Package**, and **Settings** (GPU profile, models, paths). The pipeline lives in a singleton service; the UI consumes throttled progress (about 10 Hz).

## Milestones

| # | Deliverable | State |
|---|---|---|
| M1 | Discovery, plugin/INI parsing, BSA reader + hash, scanner, classifier, SQLite store | Merged |
| M2 | texconv wrapper, ONNX DirectML tiled upscaler, post-processing | In progress |
| M2b | GPU auto profile, model manifest and download service | Next |
| M3 | Channels pipeline, Pause/Resume/Stop, ETA, crash recovery | Planned |
| M4 | UI: Scan, Queue, Run | Planned |
| M5 | Rules editor + Compare | Planned |
| M6 | Packaging: BSA, ESL, FOMOD, zip | Planned |
| M7 | Prototype import, rescan UX, settings, polish | Planned |
