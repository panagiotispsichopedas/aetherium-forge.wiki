# Aetherium Forge wiki

**Aetherium Forge** is a Windows desktop tool for *The Elder Scrolls V: Skyrim* Special Edition / Anniversary Edition. It finds every texture that the game still loads from its original archives, upscales it on the GPU with an ONNX model, and packages the result as a self-contained mod that any mod manager can install.

It **fills gaps only**: a texture that any installed mod already provides (as a loose file or in the mod's own archive) is never touched.

> **Status:** early development. Milestone M1 (discovery, BSA reader, gap-set scan, rules, SQLite job store) is merged into `develop`. M2 (imaging: texconv wrapper, tiled DirectML upscaler, model conversion) is in progress on `feature/m2-imaging`, and the converted models are published as the [`models-v1`](https://github.com/panagiotispsichopedas/aetherium-forge/releases/tag/models-v1) release. M2b (GPU auto profile and in-app model downloads) is next. There is no UI or release yet.

## The pipeline in one picture

```
Scan ──► Rules ──► Upscale ──► Package
 │         │          │           │
 │         │          │           └─ ESL plugins + SSE BSA + FOMOD, zipped
 │         │          └─ texconv decode → tiled ONNX (DirectML) → post-process → BC7 encode
 │         └─ kind (diffuse/normal/…), exclusions, group, model, target size
 └─ resource graph: INI archives → plugin archives → loose files ⇒ gap set
```

## Pages

### Understanding the project

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Solution layout, the Core modules, data flow, and the processing pipeline plan |
| [Tech Stack](Tech-Stack) | Every technology in use and how it is used (.NET 10, ONNX Runtime + DirectML, texconv, LZ4, SQLite, …) |
| [Skyrim Resource Loading](Skyrim-Resource-Loading) | How the game decides which file wins, and how the gap set is computed |
| [BSA Format](BSA-Format) | The Skyrim SE (v105) archive format, with facts verified against the vanilla archives |
| [Rules and Texture Kinds](Rules-and-Texture-Kinds) | Texture classification by suffix, exclusions, groups, target sizes and the rules JSON |

### Models and GPU

| Page | What it covers |
|---|---|
| [Models](Models) | The default models, FP32 vs FP16, the `models-vN` release and `models.json`, sidecars, custom models |
| [Python Model Conversion](Python-Model-Conversion) | Step-by-step for contributors: `.pth` → ONNX on Windows, and validation |
| [GPU Auto Profile](GPU-Auto-Profile) | The planned M2b calibration: adapter, memory budget, precision, tile size, default model tier |

### Working on the code

| Page | What it covers |
|---|---|
| [Building and Testing](Building-and-Testing) | SDK pin, build and test commands, gated integration tests and their environment variables |
| [Contributing and Releases](Contributing-and-Releases) | Branch model, merge commits only, branch protection, CI, tags and versioning |
| [FAQ](FAQ) | Python? Mod overrides? Sharing the output? |

## Key links

- Repository: <https://github.com/panagiotispsichopedas/aetherium-forge>
- Design document: [`IMPLEMENTATION_GUIDE.md`](https://github.com/panagiotispsichopedas/aetherium-forge/blob/develop/IMPLEMENTATION_GUIDE.md)
- Contributing: [`CONTRIBUTING.md`](https://github.com/panagiotispsichopedas/aetherium-forge/blob/develop/CONTRIBUTING.md)
- Third-party notices: [`THIRD-PARTY-NOTICES.md`](https://github.com/panagiotispsichopedas/aetherium-forge/blob/develop/THIRD-PARTY-NOTICES.md)

## Legal in brief

The source code is MIT-licensed. The **output** is derived from Bethesda's textures (and your load order) and is for **personal use only**: do not redistribute generated textures or packaged mods. Aetherium Forge is not affiliated with or endorsed by Bethesda Softworks, ZeniMax Media or Microsoft. *The Elder Scrolls* and *Skyrim* are trademarks of their respective owners.
