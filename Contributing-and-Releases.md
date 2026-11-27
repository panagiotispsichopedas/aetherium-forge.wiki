# Contributing and releases

The short version is in [`CONTRIBUTING.md`](https://github.com/panagiotispsichopedas/aetherium-forge/blob/develop/CONTRIBUTING.md). This page explains the workflow and the reasons behind it.

## Branch model

```
main      ●────────────────●─────────────●       releases only (tags vX.Y.Z)
           \              /             /
develop     ●──●────●────●──────●──────●         integration, protected
                \  /      \    /
feature/x        ●●        ●──●  fix/y
```

| Branch | Starts from | Merges into | Purpose |
|---|---|---|---|
| `main` | — | — | Released, stable code. Never committed to directly. |
| `develop` | `main` | `main` (release) | Integration. **Protected: pull requests only.** |
| `feature/<name>` | `develop` | `develop` | New work |
| `fix/<name>` | `develop` | `develop` | Bug fixes |
| `docs/<name>` | `develop` | `develop` | Documentation only |
| `hotfix/<name>` | `main` | `main` **and** `develop` | Urgent fix to a release |

Open every pull request against **`develop`**, except a release (develop → main) or a hotfix.

## Merge commits only: never squash, never rebase

Every integration is a **true merge commit**:

```powershell
git merge --no-ff feature/my-change
```

On GitHub, complete pull requests with **Create a merge commit**. Do not use **Squash and merge** or **Rebase and merge**, and do not cherry-pick as the way to integrate a branch.

**Why:** squashing and rebasing create new commits with new SHAs. The original commits then look unmerged: `git branch --merged` and `git cherry` report merged branches as outstanding, history loses the individual steps (useful for `git bisect` and review), and branches built on top of the originals become orphaned. A merge commit keeps every original commit and its SHA in the target's ancestry.

Inside your own unpublished feature branch you may tidy commits before opening the pull request; once a branch is pushed and others can see it, do not rewrite it.

## Branch protection

`develop` and `main` are protected on GitHub, and the rules apply to administrators too:

- Changes arrive **only through pull requests**; direct pushes are rejected.
- **Force pushes and branch deletion are blocked.**
- All review **conversations must be resolved** before merging; stale approvals are dismissed when new commits arrive.
- The repository allows **only merge commits**: squash merging and rebase merging are disabled in the repository settings, so the GitHub button cannot squash by mistake.

Wait for the **CI** check to pass before merging, even though it is not yet a required status check.

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add BSA writer
fix: correct TES4 hash for two-letter names
docs: clarify gap-set rules
build(tools): add pinned, hash-verified texconv fetch script
test(archives): cover the 0x40000000 compression toggle
```

Common types: `feat`, `fix`, `docs`, `test`, `refactor`, `perf`, `build`, `ci`, `chore`. A scope in parentheses names the area (`archives`, `discovery`, `jobs`, `imaging`, `tools`, …).

## Code standards

- .NET 10, C#, nullable reference types, **warnings are errors**.
- Follow `.editorconfig`: 4-space indentation, braces always, `_camelCase` private fields, `I`-prefixed interfaces, `Async` suffix on async methods, `using` directives outside the namespace.
- XML documentation on every public API (the build enforces it).
- Async all the way for I/O, `ConfigureAwait(false)` in library code, never `.Result` or `.Wait()`.
- Validate public parameters with `ArgumentNullException.ThrowIfNull`.
- Unit tests (xUnit v3, Arrange-Act-Assert) for new logic in `AetheriumForge.Core`.
- Keep architecture boundaries: no UI and no P/Invoke in Core; native interop goes in `AetheriumForge.Native`.

## What never goes into the repository

- Game files or anything extracted or derived from them (`*.dds`, `*.bsa`, `*.esp`, …), including test fixtures. Tests generate synthetic data instead.
- Models (`*.onnx`, `*.pth`) and third-party binaries (`texconv.exe`): scripts fetch them, releases host them.
- Personal paths, user names, credentials, machine-specific settings. Use placeholders such as `<Skyrim folder>` in docs and issues.

`.gitignore` covers these, but check `git status` before committing.

## CI

`.github/workflows/ci.yml`, on `windows-latest`:

- **Triggers:** every push and pull request on `main` and `develop`, plus manual runs.
- **Steps:** checkout with full history (`fetch-depth: 0`, MinVer needs tags) → setup .NET from `global.json` → `dotnet restore` → `dotnet build --configuration Release` → `dotnet test --solution ... --coverage` → upload `TestResults`.
- **No packages** are produced by CI.
- A newer run on the same ref cancels the older one.

## Releases

`.github/workflows/release.yml` runs **only** for a tag `vX.Y.Z` (an optional suffix such as `-rc.1` is allowed), and **only if the tagged commit is on `main`**; otherwise it fails with an explanation.

It builds, tests, publishes `src/AetheriumForge.App`, zips it as `AetheriumForge-vX.Y.Z-win-x64.zip`, and creates a **draft** GitHub release with generated notes. A maintainer reviews the draft and publishes it. Until the app project exists, the packaging step is skipped with a notice.

### Cutting a release

1. Open a pull request from `develop` into `main` and complete it with **Create a merge commit**.
2. Tag the merge commit on `main` and push the tag:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git tag -a v0.1.0 -m "v0.1.0"
```

```powershell
git push origin v0.1.0
```

3. Review and publish the draft release.

### Versioning with MinVer

The version comes from the tag: `v0.1.0` → `0.1.0`. Commits after a tag get a pre-release version (`0.1.1-alpha.0.N`), and an untagged repository gives `0.0.0-alpha.0.N`. **Never hard-code `<Version>`** in a project file.

### Model releases

Models are released separately under tags **`models-vN`** (`models-v1`, `models-v2`, …). These are not app releases: the release workflow ignores them (its trigger only matches `vX.Y.Z`), and the app discovers them through the GitHub Releases API. See [Models](Models#publishing-a-new-model-release-maintainers).

## Reporting issues

Include your Windows version, GPU, game version (for example 1.6.1170), store (Steam, GOG or Epic), mod manager, and the log file from the run. Remove personal paths from logs before posting.
