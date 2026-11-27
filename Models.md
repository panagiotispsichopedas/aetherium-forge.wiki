# Models

Aetherium Forge upscales with **ONNX** super-resolution models, run by ONNX Runtime on the GPU through DirectML. Models are **never bundled** with the source or the app download: the app downloads them on request from the project's **`models-vN`** GitHub release, or you add your own.

> **State:** the [`models-v1`](https://github.com/panagiotispsichopedas/aetherium-forge/releases/tag/models-v1) release is published. The model runner and catalog (`Imaging/Upscaling/`) are on `feature/m2-imaging` (M2). The in-app download service is M2b.

## Default models

Both come from the [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) project (Xintao Wang et al.), licensed **BSD-3-Clause**, which allows redistribution of the converted weights together with the licence.

| Name | Source weights | Architecture | Parameters | Scale | Tier | Use |
|---|---|---|---|---|---|---|
| `realesrgan-x4plus` | `RealESRGAN_x4plus.pth` ([v0.1.0](https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.1.0)) | **RRDBNet**: 23 residual-in-residual dense blocks, 64 features, growth 32 | 16.7 M | ×4 | `standard` | Default. Best quality; needs a discrete GPU. |
| `realesr-general-x4v3` | `realesr-general-x4v3.pth` ([v0.2.5.0](https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.2.5.0)) | **SRVGGNetCompact**: 32 convolutions with PReLU and a pixel-shuffle head | 1.2 M | ×4 | `low` | Compact. Much faster and lighter; for integrated or low-VRAM GPUs. Softer detail. |

Each rules group names its model (`"model": "realesrgan-x4plus"`), so you can mix them: for example the compact model for small clutter and x4plus for large surfaces. See [Rules and Texture Kinds](Rules-and-Texture-Kinds). The [GPU Auto Profile](GPU-Auto-Profile) only picks the first-run default from the tier.

## FP32 vs FP16

Each model is published in both precisions:

| | FP32 (`<name>.onnx`) | FP16 (`<name>-fp16.onnx`) |
|---|---|---|
| Weights **and** tensors | 32-bit float | 16-bit float |
| Input / output type | `float32` | `float16` |
| File size, video memory | Baseline | About half |
| Speed | Baseline | Usually faster on NVIDIA RTX-class and recent AMD/Intel GPUs |
| Pascal (GTX 10xx) | **Faster** | Slower (Pascal consumer cards run FP16 arithmetic far slower than FP32) |
| Difference vs PyTorch FP32 | ~2e-6 to 5e-6 | ~1.5e-3 to 1.9e-3 |

The FP16 variants take and return **`float16`** tensors. `OnnxModelRunner` reads the input and output element types from the model and converts at the boundary, so the rest of the pipeline always works in `float32` (0–1) whatever the precision.

FP32 is the default. When both variants are installed, the GPU auto profile benchmarks them at the same tile size and keeps the faster one per adapter.

## The `models-v1` release

<https://github.com/panagiotispsichopedas/aetherium-forge/releases/tag/models-v1>

| Asset | Size | SHA-256 |
|---|---|---|
| `realesrgan-x4plus.onnx` | 67,051,654 bytes (64 MiB) | `74d926c49227ed9f0fc896aaaf8eb63f517717b1e11b638909268d245cbe8334` |
| `realesrgan-x4plus-fp16.onnx` | 33,654,944 bytes (32 MiB) | `e506f271da95a324b699c26c0ea7e14e47aaa686551a48bac039511cf12aa24c` |
| `realesr-general-x4v3.onnx` | 4,866,432 bytes (4.6 MiB) | `e1e123120ab5c6e31ccb2bea951a3c2c815b5a6c88e316d6f0aa7370def26abb` |
| `realesr-general-x4v3-fp16.onnx` | 2,439,838 bytes (2.3 MiB) | `367122aa26da53ba314e6c7b1a19e53c18e2534c28acf71fddf673221c95338f` |
| `<name>.json` (one per model) | | sidecars |
| `models.json` | | the manifest |
| `LICENSE-Real-ESRGAN.txt` | | BSD-3-Clause licence text |

All four models were converted with `tools/convert_model.py`, validated against PyTorch with ONNX Runtime on the CPU, and also run with ONNX Runtime DirectML on a GTX 1080.

**Published assets are never replaced.** A SHA-256 therefore always identifies exactly one file. New or rebuilt models go into a new release (`models-v2`, …).

### Model format (contract)

| Property | Value |
|---|---|
| Input | one tensor named **`input`**, shape `[1, 3, height, width]`, NCHW, RGB, values 0–1 |
| Output | one tensor named **`output`**, shape `[1, 3, out_height, out_width]`, values 0–1 |
| Dynamic axes | height and width (batch is fixed at 1; the upscaler runs one tile at a time) |
| Element type | `float32` (FP32 variant) or `float16` (FP16 variant), for both input and output |
| Opset | **17** |
| Metadata | custom entry **`scale`** = `"4"` |

## Discovery contract

How the app finds and downloads models (`IMPLEMENTATION_GUIDE.md` §9, "Discovery contract"):

1. **List releases** through the API:
   `GET https://api.github.com/repos/panagiotispsichopedas/aetherium-forge/releases?per_page=100`
   with `Accept: application/vnd.github+json`, a generic `User-Agent`, and no token.
2. **Pick the release:** keep non-draft releases whose tag matches `^models-v(\d+)$` and take the **highest number**. Never use `/releases/latest`: it can point at either a models release or an app release.
3. **Download `models.json`** from that release. If the API is rate-limited (60 requests per hour without a token), fall back to the direct download URL, for example `https://github.com/panagiotispsichopedas/aetherium-forge/releases/download/models-v1/models.json`. The manifest is cached with its ETag.
4. **Read the manifest.** The app ignores fields it does not know, and refuses a `schemaVersion` it does not support.
5. **Download a model** (after you confirm; the UI shows its size and licence first) to `<name>.onnx.partial`, resuming with HTTP `Range` after a pause or a dropped connection. Check the **size and SHA-256**, then move it into the models folder and write its sidecar (the sidecar is also a release asset).

### `models.json`

Top level: `schemaVersion` (currently `1`), `release` (for example `models-v1`), `published` (date), `converter` (`tools/convert_model.py`) and `models[]`. One entry from `models-v1`:

```json
{
  "name": "realesrgan-x4plus",
  "family": "realesrgan-x4plus",
  "displayName": "Real-ESRGAN x4plus",
  "description": "General-purpose RRDBNet model. Best quality; needs a discrete GPU.",
  "architecture": "RRDBNet",
  "parametersMillions": 16.7,
  "fileName": "realesrgan-x4plus.onnx",
  "url": "https://github.com/panagiotispsichopedas/aetherium-forge/releases/download/models-v1/realesrgan-x4plus.onnx",
  "size": 67051654,
  "sha256": "74d926c49227ed9f0fc896aaaf8eb63f517717b1e11b638909268d245cbe8334",
  "sidecarFileName": "realesrgan-x4plus.json",
  "scale": 4,
  "precision": "fp32",
  "tier": "standard",
  "licence": "BSD-3-Clause",
  "licenceFile": "LICENSE-Real-ESRGAN.txt",
  "licenceUrl": "https://github.com/panagiotispsichopedas/aetherium-forge/releases/download/models-v1/LICENSE-Real-ESRGAN.txt",
  "recommendedFor": ["diffuse", "normal"],
  "source": "https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.1.0",
  "input": "input",
  "output": "output",
  "opset": 17,
  "maxAbsDiffVsPyTorch": 2E-06
}
```

| Field | Meaning |
|---|---|
| `name` | Model identifier used in rules groups; also the file stem |
| `family` | Groups the FP32 and FP16 variants of one model (`realesrgan-x4plus` and `realesrgan-x4plus-fp16` share a family) |
| `displayName`, `description` | Shown in the UI |
| `architecture`, `parametersMillions` | Informational |
| `fileName`, `url`, `size`, `sha256` | The download; `sha256` is lowercase hex |
| `sidecarFileName` | The sidecar asset written next to the model |
| `scale` | Integer upscale factor |
| `precision` | `fp32` or `fp16` |
| `tier` | `standard` or `low` (recommended GPU tier) |
| `licence`, `licenceFile`, `licenceUrl` | Licence shown before download |
| `recommendedFor` | Texture kinds the model suits |
| `source` | Where the original weights came from |
| `input`, `output`, `opset` | The model contract |
| `maxAbsDiffVsPyTorch` | Validation result of the conversion |

## Models folder and sidecars

| Context | Folder |
|---|---|
| Installed app (default) | `%LOCALAPPDATA%\AetheriumForge\models` |
| Development | `models\` at the repository root (ignored by git) |

`ModelCatalog` lists every `*.onnx` in the folder, sorted by name. Each model may have a `<name>.json` **sidecar** next to it; an unreadable or invalid sidecar is logged as a warning and the model keeps its defaults. Sidecar from `models-v1`:

```json
{
  "displayName": "Real-ESRGAN x4plus",
  "scale": 4,
  "precision": "fp32",
  "licence": "BSD-3-Clause",
  "recommendedFor": ["diffuse", "normal"]
}
```

Without a sidecar the catalog assumes `fp32`. When a model loads, `OnnxModelRunner` reads the scale from the ONNX metadata entry `scale`, or probes it by running a 16×16 input and comparing output sizes. It detects `float32` or `float16` from the tensor types; any other element type is rejected.

## Adding a custom model

1. Get or convert an ONNX model that follows the [model format](#model-format-contract): one RGB input and one RGB output, values 0–1, dynamic height and width, an opset the DirectML build of ONNX Runtime supports (17 is what ours use), ideally a `scale` metadata entry. Either `float32` or `float16` tensors work.
2. Put `<name>.onnx` and, ideally, a `<name>.json` sidecar into the models folder.
3. Reference `<name>` in a rules group.

`tools/convert_model.py` handles the two Real-ESRGAN architectures. Community models (for example from [OpenModelDB](https://openmodeldb.info/)) with other architectures need their own export, following the same steps as [Python Model Conversion](Python-Model-Conversion). **Check each model's licence.** Non-commercial or no-redistribution licences don't stop your own local use, but such models are never hosted in a `models-vN` release.

## Publishing a new model release (maintainers)

1. Convert and validate every model and variant with `tools/convert_model.py --validate` (see [Python Model Conversion](Python-Model-Conversion)).
2. Compute sizes and hashes:

   ```powershell
   Get-ChildItem .\models\*.onnx | ForEach-Object { "{0}  {1}  {2}" -f $_.Name, $_.Length, (Get-FileHash $_ -Algorithm SHA256).Hash.ToLowerInvariant() }
   ```

3. Write `models.json` (`schemaVersion` 1, `release` = the new tag) and check that each sidecar matches.
4. Create a new release tagged `models-v<N+1>` with the models, sidecars, `models.json` and the licence files. **Never edit or replace assets of an existing `models-vN` release.**
5. Make sure every model and its licence are listed in `THIRD-PARTY-NOTICES.md`.

## Credits

Real-ESRGAN: Xintao Wang, Liangbin Xie, Chao Dong, Ying Shan, *"Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data"*, ICCVW 2021. BSD-3-Clause.
