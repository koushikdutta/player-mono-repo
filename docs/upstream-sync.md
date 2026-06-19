# Upstream Sync

Guide for updating monorepo packages to newer releases from their upstream repositories while preserving git history.

## Upstream Repositories

| Package | Repository | Default branch |
|---------|------------|----------------|
| hls.js | https://github.com/video-dev/hls.js | `master` |
| rx-player | https://github.com/canalplus/rx-player | `dev` |

## Strategy Overview

There are two approaches depending on how much history you need:

### Option A — Pin to a newer tag (simple)

Use when you only need to bump the working tree to a new release and upstream tags already exist in this repo.

```bash
# Example: bump hls.js to v1.6.16
HLS_COMMIT=$(git rev-parse v1.6.16^{commit})
git read-tree -u --prefix=packages/hls.js $HLS_COMMIT:packages/hls.js
git commit -m "chore(hls.js): bump to v1.6.16"
```

If the tag does not exist locally yet, fetch it from a fresh filtered clone (Option B).

### Option B — Import new upstream history (full)

Use when upstream has commits **after** the last import and you want those commits in monorepo history.

#### 1. Clone and filter upstream

```bash
TMP=$(mktemp -d)
FILTER_REPO=$(which git-filter-repo || echo "$HOME/Library/Python/3.9/bin/git-filter-repo")

git clone https://github.com/video-dev/hls.js.git "$TMP/hls.js"
cd "$TMP/hls.js"
$FILTER_REPO --to-subdirectory-filter packages/hls.js --force
```

Repeat for rx-player if needed:

```bash
git clone https://github.com/canalplus/rx-player.git "$TMP/rx-player"
cd "$TMP/rx-player"
$FILTER_REPO --to-subdirectory-filter packages/rx-player --force
```

#### 2. Add as remote and fetch

```bash
cd /path/to/mono-repo
git remote add hls-upstream "$TMP/hls.js" 2>/dev/null || git remote set-url hls-upstream "$TMP/hls.js"
git fetch hls-upstream --tags
```

#### 3. Merge new history

```bash
git merge hls-upstream/master --allow-unrelated-histories \
  -m "chore(hls.js): sync upstream history to $(git -C $TMP/hls.js rev-parse --short HEAD)"
```

Resolve any conflicts under `packages/hls.js/` only.

#### 4. Pin to target release

```bash
TAG=v1.6.16  # desired release
COMMIT=$(git rev-parse $TAG^{commit})
git read-tree -u --prefix=packages/hls.js $COMMIT:packages/hls.js
git commit -m "chore(hls.js): pin to $TAG"
```

#### 5. Tag monorepo milestone

```bash
git tag -a monorepo-v1.1.0 -m "Bump hls.js to v1.6.16"
```

#### 6. Clean up

```bash
git remote remove hls-upstream
rm -rf "$TMP"
```

## Pre-Sync Checklist

- [ ] Identify target upstream tag or commit
- [ ] Review upstream CHANGELOG for breaking changes
- [ ] Run package build and tests after pin
- [ ] Update [Versions](./versions.md) documentation
- [ ] Tag monorepo with new milestone if releasing

## Post-Sync Verification

```bash
# Confirm file tree matches upstream tag
git diff v1.6.16 HEAD -- packages/hls.js

# Build and test
npm run build --workspace=packages/hls.js
npm run test --workspace=packages/hls.js
```

## Handling Conflicts

During merge, conflicts should only occur under `packages/<name>/`. Never accept changes outside the target package directory from an upstream merge.

If both packages are synced in one session, merge them sequentially — not in parallel — to keep history readable.

## Fetching Upstream Without Merge

To inspect upstream changes without modifying your branch:

```bash
git fetch https://github.com/video-dev/hls.js.git master:refs/remotes/upstream/hls-master
git log upstream/hls-master --oneline | head
```

Note: unfiltred upstream refs use root paths, not `packages/hls.js/`. Use filtered clones for path-compatible comparisons.

## Related Docs

- [Git History](./git-history.md)
- [Versions](./versions.md)
- [Architecture](./architecture.md)
