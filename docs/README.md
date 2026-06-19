# Documentation

Central documentation for the **Video Players Monorepo** — a unified repository containing [hls.js](https://github.com/video-dev/hls.js) and [rx-player](https://github.com/canalplus/rx-player) with preserved upstream git history.

## Contents

| Document | Description |
|----------|-------------|
| [Getting Started](./getting-started.md) | Prerequisites, installation, and first build |
| [Architecture](./architecture.md) | Repository layout, workspace model, and design decisions |
| [Packages](./packages.md) | Package overview, protocol support, and when to use each player |
| [Development](./development.md) | Build, test, lint, and local demo workflows |
| [Git History](./git-history.md) | How history was imported and useful git commands |
| [Versions](./versions.md) | Pinned releases, changelogs, and upstream links |
| [Upstream Sync](./upstream-sync.md) | Updating packages from upstream repositories |

## Package Documentation

Each package retains its own upstream documentation:

| Package | Local docs | Upstream docs |
|---------|------------|---------------|
| hls.js | [`packages/hls.js/README.md`](../packages/hls.js/README.md) | [hlsjs.video-dev.org](https://hlsjs.video-dev.org/demo) |
| rx-player | [`packages/rx-player/README.md`](../packages/rx-player/README.md) | [developers.canal-plus.com/rx-player](https://developers.canal-plus.com/rx-player/) |

## Quick Reference

```bash
# Install all workspaces
npm install

# Build both players
npm run build

# Build individually
npm run build:hls.js
npm run build:rx-player
```

See [Getting Started](./getting-started.md) for full setup instructions.
