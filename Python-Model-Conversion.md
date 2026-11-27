# Python model conversion (contributors only)

> **End users never need Python.** The app downloads ready-made ONNX models from the [`models-v1`](https://github.com/panagiotispsichopedas/aetherium-forge/releases/tag/models-v1) release (see [Models](Models)). This page is for contributors who rebuild those models or prepare a new `models-vN` release.

Real-ESRGAN publishes its weights as PyTorch `.pth` files. Aetherium Forge runs ONNX, so each model is converted **once, on a developer machine**, with **`tools/convert_model.py`**. The script is on `feature/m2-imaging` and reaches `develop` with the M2 pull request. It:

- supports **`RealESRGAN_x4plus.pth`** (RRDBNet) and **`realesr-general-x4v3.pth`** (SRVGGNetCompact). It detects the architecture from the checkpoint, or you can set it with `--arch rrdb|compact`;
- defines both networks inline, so it needs only `torch` and `onnx`, with no `basicsr` or `realesrgan` packages. It loads the weights with `strict=True`, so a mismatch fails loudly;
- exports **opset 17** with input **`input`** and output **`output`** (NCHW, RGB, 0–1), dynamic height and width, and the metadata entry **`scale`** = `4`;
- writes a **`<name>.json` sidecar** next to the model;
- with **`--fp16`**, exports FP16 weights **and** FP16 input/output tensors (`<name>-fp16.onnx`);
- with **`--validate`**, compares the ONNX output with PyTorch through ONNX Runtime (needs `onnxruntime` and `numpy`).

It never downloads anything itself.

All commands below are for **PowerShell** on Windows, run from the repository root.

## 1. Install Python

Install **Python 3.12 or 3.13** (64-bit), either from <https://www.python.org/downloads/windows/> (tick **"Add python.exe to PATH"**) or from the Microsoft Store. Check it:

```powershell
python --version
```

Use 3.12 or 3.13: PyTorch publishes Windows wheels for them, while a brand-new Python version often has no PyTorch wheel yet. Tested with Python 3.13.

## 2. Create and activate a virtual environment

Keep the conversion tools out of your global Python:

```powershell
python -m venv .venv
```

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell refuses to run the activation script, allow local scripts for your user once, then activate again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Your prompt now starts with `(.venv)`, and `python` and `pip` refer to the environment. `.venv/` is listed in `.gitignore`.

## 3. Install the packages

PyTorch, **CPU** build. The conversion does not need a GPU, and the CPU wheel is much smaller than the CUDA builds:

```powershell
pip install torch --index-url https://download.pytorch.org/whl/cpu
```

The ONNX tools: `onnx` reads and edits the model, `onnxscript` is used by PyTorch's exporters, and `onnxruntime` (which brings `numpy`) runs the validation:

```powershell
pip install onnx onnxscript onnxruntime
```

Tested versions: **torch 2.15.0+cpu, onnx 1.23.2, onnxruntime 1.32.0**.

## 4. Download the official weights

Use only the **official Real-ESRGAN releases**. Put the files in `models\`, which git ignores:

| Model | Release | File |
|---|---|---|
| Real-ESRGAN x4plus | v0.1.0 | <https://github.com/xinntao/Real-ESRGAN/releases/download/v0.1.0/RealESRGAN_x4plus.pth> |
| realesr-general-x4v3 | v0.2.5.0 | <https://github.com/xinntao/Real-ESRGAN/releases/download/v0.2.5.0/realesr-general-x4v3.pth> |

```powershell
New-Item -ItemType Directory -Force models | Out-Null
```

```powershell
Invoke-WebRequest https://github.com/xinntao/Real-ESRGAN/releases/download/v0.1.0/RealESRGAN_x4plus.pth -OutFile models\RealESRGAN_x4plus.pth
```

```powershell
Invoke-WebRequest https://github.com/xinntao/Real-ESRGAN/releases/download/v0.2.5.0/realesr-general-x4v3.pth -OutFile models\realesr-general-x4v3.pth
```

Record the SHA-256 of each download (`Get-FileHash models\*.pth`) in your pull request, so reviewers can confirm you used the same source files.

> **Security:** a `.pth` file is a Python pickle and can run code when loaded the old way. The script loads it with `torch.load(..., weights_only=True)`, which refuses arbitrary objects. Still, only use files from the official release.

## 5. Convert and validate

One call per model and precision. Every call writes the `.onnx` and its `.json` sidecar, and `--validate` checks the result straight away:

```powershell
python tools\convert_model.py models\RealESRGAN_x4plus.pth --output models\realesrgan-x4plus.onnx --validate
```

```powershell
python tools\convert_model.py models\RealESRGAN_x4plus.pth --output models\realesrgan-x4plus-fp16.onnx --validate --fp16
```

```powershell
python tools\convert_model.py models\realesr-general-x4v3.pth --output models\realesr-general-x4v3.onnx --validate
```

```powershell
python tools\convert_model.py models\realesr-general-x4v3.pth --output models\realesr-general-x4v3-fp16.onnx --validate --fp16
```

Without `--output`, the file is written next to the weights as `<model-name>[-fp16].onnx` (`realesrgan-x4plus`, `realesr-general-x4v3`). For all options, run:

```powershell
python tools\convert_model.py --help
```

Each call prints:

```
Wrote models\realesrgan-x4plus.onnx and models\realesrgan-x4plus.json (arch rrdb)
Max abs difference vs PyTorch FP32: 0.000002
```

The conversion is **deterministic**: with the tested versions, converting `realesr-general-x4v3.pth` this way gives a file whose SHA-256 is identical to the `models-v1` asset (`e1e12312…26abb`).

Expected warnings: PyTorch prints a `DeprecationWarning` because the script deliberately uses the classic TorchScript-based exporter (`dynamo=False`). That exporter writes opset 17 with the dynamic axes exactly as requested. The warning is harmless.

### What `--validate` checks

It loads a fresh FP32 PyTorch model and runs it and the exported ONNX model (ONNX Runtime, **CPU** provider) on the same random `1×3×48×80` input. The size is non-square and not a multiple of the export size, which proves the dynamic axes work. It checks that the output shapes match and prints the **maximum absolute difference** against PyTorch FP32. FP16 models get FP16 input, and their output is compared as FP32.

| Variant | Expected max abs diff | Investigate above |
|---|---|---|
| FP32 | under 1e-5 (models-v1: 2e-6 and 5e-6) | 1e-4 |
| FP16 | under 2e-3 (models-v1: 1.5e-3 and 1.9e-3) | 5e-3 |

`--validate` prints the number and leaves the judgement to you. A shape mismatch fails the run. A difference far above these values means something is wrong (a wrong architecture or a broken export), so do not publish that model.

### Check the contract

Check the opset, the metadata and the tensor types:

```powershell
python -c "import onnx,sys; m=onnx.load(sys.argv[1]); t=lambda v:(v.name, v.type.tensor_type.elem_type, [d.dim_param or d.dim_value for d in v.type.tensor_type.shape.dim]); print(m.opset_import[0].version, [(p.key, p.value) for p in m.metadata_props], t(m.graph.input[0]), t(m.graph.output[0]))" models\realesrgan-x4plus.onnx
```

Expected for FP32:

```
17 [('scale', '4')] ('input', 1, [1, 3, 'height', 'width']) ('output', 1, [1, 3, 'out_height', 'out_width'])
```

For FP16 the element type is `10` (float16) instead of `1` (float32).

### Run it through the app's runner (optional)

The upscaler's gated integration test loads a real model through `OnnxModelRunner` and the tiled upscaler. Point it at your file, and add `AETHERIUM_TEST_DIRECTML=1` to run it on the GPU:

```powershell
$env:AETHERIUM_TEST_MODEL = (Resolve-Path .\models\realesr-general-x4v3.onnx).Path
```

```powershell
$env:AETHERIUM_TEST_DIRECTML = '1'
```

```powershell
dotnet test --solution AetheriumForge.slnx
```

See [Building and Testing](Building-and-Testing#gated-integration-tests).

## 6. Clean up and contribute

- **Never commit** `.pth` or `.onnx` files, or `.venv\`. `.gitignore` excludes them.
- In your pull request, give the source URL and SHA-256 of each `.pth`, the size and SHA-256 of each `.onnx`, and the `--validate` output.
- Maintainers publish validated models in a **new** `models-vN` release. Published assets are never replaced. See [Models](Models#publishing-a-new-model-release-maintainers).

To leave the virtual environment:

```powershell
deactivate
```

## How the export works (for other architectures)

To convert a model that the script does not support, the steps are the same:

1. Define the network in PyTorch and load the checkpoint with `load_state_dict(state, strict=True)`. Real-ESRGAN checkpoints store weights under `params_ema` or `params`.
2. Call `model.eval()`.
3. Export with `torch.onnx.export(model, dummy, path, input_names=["input"], output_names=["output"], opset_version=17, dynamic_axes={"input": {2: "height", 3: "width"}, "output": {2: "out_height", 3: "out_width"}}, dynamo=False)`. Use a dummy input such as `torch.rand(1, 3, 64, 64)`, and for FP16 convert the model and the dummy to `torch.float16` first.
4. Add the `scale` metadata entry with `onnx` (`model.metadata_props.add()`), run `onnx.checker.check_model`, and save.
5. Validate against PyTorch with ONNX Runtime as described above, and write a sidecar.

If a future PyTorch drops the classic exporter (`dynamo=False`), pin the newest PyTorch that still has it. Otherwise switch to the `dynamo=True` exporter with `dynamic_shapes`, then confirm that the result still uses opset 17 and loads in the DirectML build of ONNX Runtime.
