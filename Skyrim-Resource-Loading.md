# Skyrim resource loading

Aetherium Forge must know, for every texture path, **which file the game actually uses**. Only textures that still come from the base game's archives are processed. This page explains how Skyrim SE/AE resolves a resource, and how the code in `AetheriumForge.Core` (`Discovery/`, `Game/`, `Textures/TextureScanner`) reproduces it.

## Finding the game and the profile files

### Game folder (`GameLocator`)

Sources are tried in this order; each candidate must contain `SkyrimSE.exe` and a `Data` folder, and the executable's file version (for example 1.6.1170) is read for display. The user can always pick a folder manually (`GameLocator.Validate`).

1. **Steam:** `HKCU\Software\Valve\Steam\SteamPath` (fallback `HKLM\SOFTWARE\WOW6432Node\Valve\Steam\InstallPath`) → `steamapps\libraryfolders.vdf` (Valve KeyValues text, parsed by `VdfParser`) → the library that holds app **489830** → `appmanifest_489830.acf` → `installdir` → `<library>\steamapps\common\<installdir>`.
2. **Bethesda key:** `HKLM\SOFTWARE\WOW6432Node\Bethesda Softworks\Skyrim Special Edition` → `installed path`.
3. **GOG:** every subkey of `HKLM\SOFTWARE\WOW6432Node\GOG.com\Games` whose `gameName` contains "Skyrim" → `path`.
4. **Epic:** `%ProgramData%\Epic\EpicGamesLauncher\Data\Manifests\*.item` (JSON) whose `DisplayName` contains "Skyrim" → `InstallLocation`.

A source that fails (access denied, malformed manifest) is logged and skipped.

### Profile files (`ProfileLocator`)

| File | Location |
|---|---|
| `Skyrim.ini`, `SkyrimPrefs.ini`, `SkyrimCustom.ini` | `<Documents>\My Games\Skyrim Special Edition\` |
| `plugins.txt` | `%LOCALAPPDATA%\Skyrim Special Edition\plugins.txt` |
| `Skyrim_Default.ini`, `Skyrim.ccc` | `<Skyrim folder>\` |

GOG and Epic installs use the folder names `Skyrim Special Edition GOG` and `Skyrim Special Edition EPIC` in both places.

**Documents** is resolved through the Windows Known Folder API (via `Environment.GetFolderPath(SpecialFolder.MyDocuments)`), never by building `%USERPROFILE%\Documents`: many users move Documents, often to another drive or into OneDrive.

## The three tiers

The game resolves a path from the highest tier that has it:

| Priority | Tier | Source | Notes |
|---|---|---|---|
| 1 (highest) | **Loose files** | `Data\textures\...\*.dds` | Always win over every archive |
| 2 | **Plugin archives** | For each active plugin `X.esp/.esm/.esl`: `X.bsa` and `X - Textures.bsa` | Later plugins in load order win |
| 3 (lowest) | **INI archives** | `[Archive] sResourceArchiveList` + `sResourceArchiveList2` | The base game, including `Skyrim - Textures0.bsa` … `Skyrim - Textures8.bsa` |

### INI archives (`IniArchiveList`)

The INI chain is read in override order: `Skyrim_Default.ini` (game folder), then `Skyrim.ini`, then `SkyrimCustom.ini` (INI folder). For each of the two keys, a later file overrides an earlier one, **including an explicitly empty value**; a key that a later file does not set keeps the earlier value. The result is `sResourceArchiveList` followed by `sResourceArchiveList2`, comma-separated, trimmed, blanks removed, and deduplicated case-insensitively (first position kept). Sections and keys are case-insensitive, `;` and `#` start comments, and a byte order mark is ignored.

### Active plugins and load order (`PluginListParser`, `LoadOrderBuilder`)

- **`plugins.txt` (AE format):** a line starting with `*` is an active plugin; `#` starts a comment; lines without `*` are inactive. Line order is load order.
- **Implicit masters** are always loaded first, even when not listed: `Skyrim.esm`, `Update.esm`, `Dawnguard.esm`, `HearthFires.esm`, `Dragonborn.esm`.
- **Creation Club:** next come the plugins listed in `Skyrim.ccc` (one file name per line), but only those that exist in `Data`.
- Then the active plugins from `plugins.txt`. The list is deduplicated case-insensitively, keeping the first position.
- **Fallback:** when `plugins.txt` is missing, the `PLUGINS:` section of a CrashLogger SSE log is parsed instead (lines like `[00] Skyrim.esm`, `[FE:000] ccBGSSSE001-Fish.esm`). This is how the earlier prototype found the load order.

### Plugin archives (`PluginArchives`)

For each plugin in load order, `X.bsa` then `X - Textures.bsa`, keeping only archives that exist in `Data`.

## Base archives vs. mod archives

The game treats the archives of the implicit masters and Creation Club plugins exactly like any plugin's archives. Aetherium Forge, however, wants to upscale **base-game content**, and that includes the official masters, the Creation Club content and `_ResourcePack.bsa`. So `TextureScanner` splits the archives into two sets:

| Set | Contents | Role |
|---|---|---|
| **Base archives** (gap sources) | The INI archive list, then the archives of the implicit masters and of the `Skyrim.ccc` plugins, in load order | Textures here are candidates. A later base archive wins over an earlier one for the same path. |
| **Mod archives** | The archives of every other active plugin | Any texture in here is "provided by a mod" and is excluded |

Loose files under `Data\textures` stay on top of both.

## The gap set

```
gapSet = { p in base-archive textures (textures\**\*.dds)
           where no loose file p exists
             and no mod archive contains p
             and p is not inside an excluded folder }
```

`ResourceGraph.ComputeGapSet` returns each gap with the base archive that serves it, sorted by path. Every gap then gets a DDS header read and a rule decision (see [Rules and Texture Kinds](Rules-and-Texture-Kinds)).

### Path canonicalisation

All paths are compared through `GamePath.Normalize`: lowercase, backslash separators. So `Textures/Clutter/Bucket01.DDS`, a loose file named `textures\clutter\bucket01.dds`, and the archive entry for the same file are all the same path.

### Missing or unreadable archives

An archive that the INI or a plugin references but that is not in `Data`, or that fails to parse, is logged as a warning and skipped; the scan result lists it. A gap whose DDS header cannot be read is kept and marked with the skip reason `InvalidHeader`.

## Rescan after installing mods

When you install texture mods later, a rescan recomputes the gap set. Jobs whose path is no longer in it become `Skipped` with the reason **"now provided by a mod"**, and new gaps are queued. Finished (`Done`) jobs keep their state on re-import. The packaged mod should be loaded early (right after the base game and Creation Club plugins), so loose textures and later mods' archives always win over it.

## Mod Organizer 2 (planned)

MO2 keeps mods outside `Data` and shows them to the game only through its virtual file system, so scanning `Data` sees only the base game. Planned support reads an MO2 instance directly: `ModOrganizer.ini` (`mod_directory`, profile), `profiles\<profile>\modlist.txt` (`+Mod` enabled, `-Mod` disabled; the **top** line is the **highest** priority), and the profile's own `plugins.txt`, then builds the loose-file view by walking enabled mods in priority order plus `overwrite\`.

## Out of scope

Skyrim LE, Skyrim VR and the Microsoft Store / Game Pass edition are not supported.
