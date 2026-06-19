# Git History

This monorepo preserves the **complete commit history** from both upstream repositories. Every original commit is accessible under the rewritten `packages/<name>/` paths.

## What Was Preserved

| Source | Upstream repo | Commits (approx.) | Default branch |
|--------|---------------|-------------------|----------------|
| hls.js | [video-dev/hls.js](https://github.com/video-dev/hls.js) | ~9,400 | `master` |
| rx-player | [canalplus/rx-player](https://github.com/canalplus/rx-player) | ~7,200 | `dev` |

Import merge commits on `main`:

```
* chore: add monorepo root configuration and documentation
* chore: pin hls.js to v1.6.15 and rx-player to v4.4.0
* chore: import rx-player repository history (canalplus/rx-player)
* chore: import hls.js repository history (video-dev/hls.js)   [implicit via first merge]
```

## Useful Commands

### View history for a single package

```bash
# All commits touching hls.js
git log -- packages/hls.js

# All commits touching rx-player
git log -- packages/rx-player

# Compact one-line log
git log --oneline packages/hls.js | head -20
```

### Follow a specific file through history

```bash
git log --follow packages/hls.js/src/hls.ts
git log --follow packages/rx-player/src/main_thread/index.ts
```

### Inspect an upstream release tag

Tags were rewritten to include the `packages/<name>/` prefix in their tree:

```bash
# Show hls.js v1.6.15 tree
git ls-tree -r --name-only v1.6.15:packages/hls.js | head

# Show rx-player v4.4.0 tree
git ls-tree -r --name-only v4.4.0:packages/rx-player | head

# Diff current hls.js against its release tag
git diff v1.6.15 HEAD -- packages/hls.js
```

### Find when a change was introduced

```bash
git log -S "someFunctionName" -- packages/hls.js
git blame packages/rx-player/src/core/main.ts
```

### View merge structure

```bash
git log --graph --oneline --all | head -30
```

## Tags

Two categories of tags exist in this repository:

| Category | Examples | Description |
|----------|----------|-------------|
| **Upstream release tags** | `v1.6.15`, `v4.4.0`, `v1.6.14` | Original release tags from imported repos |
| **Monorepo tags** | `monorepo-v1.0.0` | Milestones for the combined repository |

List tags for a package version range:

```bash
git tag -l 'v1.6.*'    # hls.js 1.6.x releases
git tag -l 'v4.4.*'    # rx-player 4.4.x releases
```

## Path Rewriting

Before import, each repository's files lived at the repo root. After `git filter-repo --to-subdirectory-filter`:

```
# Before (hls.js upstream)
src/hls.ts
package.json

# After (monorepo)
packages/hls.js/src/hls.ts
packages/hls.js/package.json
```

Commit metadata (author, date, message) is unchanged. Only file paths were rewritten.

## Blame and Archaeology Tips

- Use `-- packages/hls.js` path filter on all history commands to scope to one package.
- `git log --follow` works across the path rewrite boundary for files that existed before import.
- Upstream PR numbers in commit messages (e.g. `#7654`) still reference the original GitHub repositories.

## Related Docs

- [Architecture](./architecture.md) — import pipeline overview
- [Upstream Sync](./upstream-sync.md) — pulling in newer upstream history
- [Versions](./versions.md) — currently pinned releases
