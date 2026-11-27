# BSA format (Skyrim SE, version 105)

Skyrim Special Edition stores game files in **BSA** archives, version **105**. Aetherium Forge reads them in M1 (`Archives/BsaReader`) and will write them in M6. All integers are little-endian. This page includes facts **verified against the vanilla archives** where common references disagree or are vague.

## Layout overview

```
┌─────────────────────────────┐ 0
│ Header (36 bytes)           │
├─────────────────────────────┤ 36
│ Folder records              │ folderCount × 24 bytes, sorted by folder hash
├─────────────────────────────┤
│ Per-folder blocks           │ for each folder: name bstring + file records
├─────────────────────────────┤
│ File-name block             │ every file name, null-terminated, in file-record order
├─────────────────────────────┤
│ Data blocks                 │ file contents (optionally with an embedded path, optionally LZ4)
└─────────────────────────────┘
```

## Header (36 bytes)

| Offset | Type | Field |
|---|---|---|
| 0 | `char[4]` | magic `BSA\0` |
| 4 | `u32` | version = **105** (the reader rejects anything else) |
| 8 | `u32` | folder records offset = 36 |
| 12 | `u32` | archive flags (below) |
| 16 | `u32` | folder count |
| 20 | `u32` | file count |
| 24 | `u32` | total folder-name length |
| 28 | `u32` | total file-name length, including the nulls |
| 32 | `u16` | content flags (textures = `0x2`) |
| 34 | `u16` | padding |

> **Verified:** the total folder-name length is Σ(name length + 1). It **counts each folder name's terminating null but not its length byte**. The reader does not depend on it (it locates folder blocks through the record offsets), but the writer must produce exactly this value.

### Archive flags

| Bit | Meaning |
|---|---|
| `0x1` | Folder names are stored in the folder blocks |
| `0x2` | File names are stored in the file-name block |
| `0x4` | Files are compressed by default |
| `0x100` | Each data block starts with the file's full path as a bstring ("embedded names") |

`BsaReader` requires both `0x1` and `0x2`; archives without names are rejected with a clear error.

> **Verified:** the vanilla texture archives (`Skyrim - Textures0.bsa` … `Textures8.bsa`) use flags **`0x107`**: names, compressed by default, **and embedded file names**. Every data block therefore begins with a `u8` length and the full path, which the reader must skip before the size prefix and the LZ4 frame. Aetherium Forge's own archives will use `0x1 | 0x2 | 0x4` (= `7`), without embedded names.

## Folder records (24 bytes each)

```
u64 hash · u32 fileCount · u32 padding · u64 offset
```

Records are sorted by folder hash. The `offset` points at the folder's block **plus `totalFileNameLength`**: a historical quirk. To find the block, subtract the header's total file-name length. Follow this exactly when writing.

## Per-folder block

```
u8 nameLength (including the null) · char[nameLength] name (null-terminated)
fileCount × { u64 hash · u32 size · u32 offset }
```

- Files within a folder are sorted by hash.
- `size` bit **`0x40000000` toggles** compression relative to archive flag `0x4`: if the archive is compressed by default, a file with the bit set is stored uncompressed, and vice versa. The real size is `size & ~0x40000000`.
- `offset` is absolute from the start of the archive.

Names are decoded as Latin-1 and canonicalised to lowercase with backslashes.

## File-name block

Immediately after the last folder block: every file name, null-terminated, in the same order as the file records. Its length is the header's total file-name length.

## Data blocks

In order, a data block contains:

1. If archive flag `0x100` is set: `u8 length` + the full path (a bstring). **Skip it.**
2. If the file is compressed: `u32 originalSize`, then an **LZ4 frame** (SSE uses the LZ4 frame format, not raw LZ4 blocks).
3. Otherwise: the raw bytes.

`BsaReader.ReadFile` decompresses a whole file and checks that it decodes to exactly `originalSize` bytes. `BsaReader.ReadPrefix` decodes only as much of the frame as needed for a prefix, which is how the scanner reads DDS headers (148 bytes) without decompressing whole textures.

## Hash (TES4 / SSE)

Lowercase the path, use backslashes, and encode as Latin-1. **Folders** are hashed as the full folder path with no extension. **Files** are hashed as the file name only, split into root and extension at the last dot.

```
root = name without extension, ext = extension including the dot
h1 = (len(root) > 2 ? root[^2] << 8 : 0) | root[^1] | (len(root) << 16) | (root[0] << 24)
ext ".kf"  → h1 |= 0x80
ext ".nif" → h1 |= 0x8000
ext ".dds" → h1 |= 0x8080
ext ".wav" → h1 |= 0x80000000
h2 = 0; for c in root[1 .. len-3]: h2 = h2 * 0x1003F + c     (uint32 wraparound)
h3 = 0; for c in ext:              h3 = h3 * 0x1003F + c
hash = ((u64)(h2 + h3) << 32) | h1
```

Implemented in `Archives/TesHash` (`HashFile`, `HashFolder`).

### The round-trip requirement

`BsaReader.FindHashMismatches()` recomputes the folder and file hash of every entry from its path and returns any entry whose stored hashes disagree. The integration test `BsaReaderVanillaTests.FindHashMismatches_VanillaTextureArchives_ReturnsEmpty` runs it over every vanilla `Skyrim - Textures*.bsa` and must find **zero** mismatches. The writer must not ship until this passes 100 %: a wrong hash makes the game silently ignore a file. Run it by setting `AETHERIUM_SKYRIM_DATA` (see [Building and Testing](Building-and-Testing)).

## Concurrency

`BsaReader.Open` parses the directory once into an immutable `Entries` list. File data is read with positional reads (`RandomAccess.Read`) on a shared `SafeFileHandle`, so `ReadFile`, `ReadPrefix` and `FindHashMismatches` are safe to call from many threads at once.

## Writer rules (planned, M6)

- Keep each archive **under about 2 GB** (offsets are `u32`; about 2 GB is the community-safe limit). The packager fills archives to about 1.9 GB.
- Group files by folder; sort folders and files by hash.
- Compress every texture with an LZ4 frame at the default level. Store a file uncompressed only when compression does not shrink it, by setting the `0x40000000` bit for that file.
- Archive flags `7`, content flags `0x2`.
- **Validate** every written archive by reopening it with `BsaReader`, extracting a sample, and byte-comparing it with the source DDS.
