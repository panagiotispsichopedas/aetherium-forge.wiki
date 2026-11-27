# FAQ

### Is there a release I can use?

Not yet. Aetherium Forge is in early development: the core scan (M1) works, imaging (M2) is being built, and there is no UI yet. Watch the repository's releases.

### Do I need Python?

**No.** The app is a self-contained .NET application. It downloads ready-made ONNX models in the app (from the project's `models-vN` GitHub release) and runs them with ONNX Runtime. Python is used only by contributors, once per model, to convert PyTorch weights to ONNX; see [Python Model Conversion](Python-Model-Conversion).

### Do I need an NVIDIA GPU or CUDA?

No. Inference uses **DirectML**, which runs on any DirectX 12 GPU: NVIDIA, AMD or Intel, including integrated GPUs (slowly). There is no CUDA dependency. Low-memory and integrated GPUs get the compact model by default; see [GPU Auto Profile](GPU-Auto-Profile).

### Will it override my texture mods?

**No.** Aetherium Forge only processes textures that the game still loads from the **base-game archives** (the INI archive list, the official masters and the Creation Club content). A texture that any installed mod provides, as a loose file or inside the mod's own archive, is left out. The generated mod should also be loaded **early** (right after the base game and Creation Club plugins), so loose files and later mods' archives win over it anyway. See [Skyrim Resource Loading](Skyrim-Resource-Loading).

### I installed new texture mods afterwards. What now?

Rescan. Textures that a mod now provides are marked **"now provided by a mod"** and skipped; new gaps are queued; finished textures are not redone. Then re-run and re-package. Afterwards, re-run PGPatcher/ParallaxGen and TexGen/DynDOLOD, because they use textures.

### Can I share or upload the generated mod?

**No. The output is for personal use only.** It is derived from Bethesda's textures (and possibly from textures in your load order), so you do not have the right to redistribute it, on Nexus Mods or anywhere else. The *source code* of Aetherium Forge is MIT-licensed; the *output* is not yours to share.

### Does it work with Mod Organizer 2?

Partly, today: it works from what is in the game's `Data` folder. MO2 keeps mods outside `Data` behind a virtual file system, so a plain scan sees only the base game and would also upscale textures that your MO2 mods replace. Explicit MO2 instance support (reading `modlist.txt` and the mod folders) is planned. Vortex deploys into `Data`, so it is covered.

### Which game versions are supported?

Skyrim Special Edition and Anniversary Edition (any SE/AE build) from Steam, GOG or Epic. Skyrim LE, Skyrim VR and the Microsoft Store / Game Pass edition are not supported.

### What does it skip on purpose?

Faces, bodies and skins (`textures\actors\character\`), interface, LOD and terrain LOD, effects, cube maps, DynDOLOD output and test folders; model-space normal maps, environment maps and skin tints; textures smaller than 128 px; and textures already at their group's size cap. All of this is editable; see [Rules and Texture Kinds](Rules-and-Texture-Kinds).

### Does it do PBR or parallax?

No. PBR/TruePBR materials and generating parallax or height maps are out of scope for v1. Existing parallax maps (`_p`) are upscaled without AI.

### How much disk space does it need?

It depends on your rules. As a rough guide, a full vanilla run (about 3,400 textures) can produce around 45 GB of BC7 output. The app estimates the size from the scan before starting, and picks the fixed drive with the most free space that fits, avoiding the system drive when another one fits.

### Can I stop and continue later?

Yes. Progress is stored in a SQLite database per project. Pause takes effect within about one tile; Stop finishes or abandons the current item cleanly; after a crash or power loss, interrupted jobs return to the queue and only the item in progress is redone.

### Can I use my own model?

Yes: any ONNX super-resolution model with RGB float input/output and dynamic size, plus an optional JSON sidecar. Check its licence. See [Models](Models#adding-a-custom-model).

### Is this affiliated with Bethesda?

No. Aetherium Forge is not affiliated with or endorsed by Bethesda Softworks, ZeniMax Media or Microsoft. *The Elder Scrolls* and *Skyrim* are trademarks of their respective owners.
