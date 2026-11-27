# GPU auto profile (planned, M2b)

> **State:** designed, not implemented. It is milestone **M2b**, after the M2 imaging work. This page describes the design in `IMPLEMENTATION_GUIDE.md` §9 ("GPU auto profile"); details may change during implementation.

Upscaling speed and stability depend on the GPU: how much video memory it has, whether FP16 is fast on it, and how large a tile fits. The auto profile measures this once so users never have to tune tile sizes or precision by hand.

## When it runs

- On first launch.
- When the GPU or the driver version changes.
- On request: **Settings → GPU → Recalibrate**.

Results are stored **per adapter** (identified by its LUID and driver version) **and per model**. Every value can be overridden manually in Settings.

## Steps

### 1. Enumerate adapters (DXGI)

`IDXGIFactory6::EnumAdapterByGpuPreference` with high-performance preference, so the discrete GPU comes first. For each adapter the profile reads the name, LUID, dedicated video memory, and whether it is integrated or a software adapter (software adapters such as the Microsoft Basic Render Driver are ignored).

**Default:** the discrete adapter with the most dedicated memory. The adapter index is what ONNX Runtime's `AppendExecutionProvider_DML(deviceId)` takes, and texconv's `-gpu N` uses the same adapter for BC7 encoding.

### 2. Memory budget

`IDXGIAdapter3::QueryVideoMemoryInfo` for the local (dedicated) segment. The usable budget is **`Budget − CurrentUsage`**. This accounts for what other applications (the desktop, a browser, the game) already hold, which raw "dedicated memory" does not.

### 3. Precision

If an FP16 variant of the model is installed, run a short benchmark of FP16 against FP32 **at the same tile size** and keep the faster one.

- FP16 normally wins on RTX-class NVIDIA GPUs and recent AMD and Intel GPUs.
- Pascal (GTX 10xx) normally keeps FP32: those consumer cards run FP16 arithmetic far slower than FP32.

See [Models](Models#fp32-vs-fp16).

### 4. Tile size

1. Estimate a starting tile from the budget.
2. Run one tile and measure peak memory use.
3. Grow or halve the tile until peak use stays **below about 80 % of the budget**.

The run-time safety net stays: if the GPU still runs out of memory during a run, the upscaler halves the tile size and retries the image.

### 5. Throughput

Record **seconds per megapixel** for the chosen adapter, model, precision and tile. This seeds the ETA (exponential moving average of seconds per source megapixel × remaining megapixels) before the first texture finishes.

### 6. Default model tier

| Tier | Condition | Recommended default model |
|---|---|---|
| Low | Integrated GPU, or under 4 GB of dedicated memory | `realesr-general-x4v3` (compact) |
| Standard | Everything else | `realesrgan-x4plus` |

This only sets the **first-run defaults** for the rules groups. The Rules screen keeps the per-group model choice, and the user's choice always wins. The tier also matches the `tier` field of the model manifest.

## Where the code goes

DXGI interop lives in a new **`AetheriumForge.Native`** project that uses `LibraryImport` (source-generated P/Invoke) with `AllowUnsafeBlocks`. Core stays free of unsafe code and P/Invoke, and talks to it through an interface, so the calibration logic itself (budget maths, tile search, tier choice) is unit-testable with a fake adapter. Optional GPU load telemetry can use NVML on NVIDIA when present.

## Done when (M2b)

On the reference GTX 1080, the profile picks an adapter, a precision and a tile size without manual settings; and a model downloads from the `models-vN` release, verifies its hash, and loads.

## Settings UI (planned)

**Settings → GPU** shows the adapter and its profile (precision, tile size, throughput), a **Recalibrate** button and manual overrides. Tile overlap and worker counts are separate settings.
