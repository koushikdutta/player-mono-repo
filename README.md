# Video Players Monorepo

A unified monorepo containing pinned releases of two HTML5 streaming player libraries, with **full git history preserved** from their upstream repositories.

## Packages

| Package | Version | Upstream | Description |
|---------|---------|----------|-------------|
| [`packages/hls.js`](packages/hls.js) | **v1.6.15** | [video-dev/hls.js](https://github.com/video-dev/hls.js) | HLS client for browsers via Media Source Extensions |
| [`packages/rx-player`](packages/rx-player) | **v4.4.0** | [canalplus/rx-player](https://github.com/canalplus/rx-player) | DASH / Smooth Streaming HTML5 player |

## Repository Structure

```
.
├── packages/
│   ├── hls.js/          # HLS.js player (Apache-2.0)
│   └── rx-player/       # RxPlayer (Apache-2.0)
├── package.json         # npm workspaces root
├── pnpm-workspace.yaml  # optional pnpm support
└── README.md
```

Each package retains its original directory layout, tooling, and documentation. Build and test commands are run from within each package directory unless noted otherwise.

## Getting Started

Install dependencies for all packages from the repository root:

```bash
npm install
```

Or install a single package:

```bash
npm install --workspace=packages/hls.js
npm install --workspace=packages/rx-player
```

### Build

```bash
npm run build --workspace=packages/hls.js
npm run build --workspace=packages/rx-player
```

Refer to each package's own `README.md` for detailed build, test, and development instructions.

## Git History

Both upstream repositories were imported with their complete commit history using `git filter-repo`, placing each project under `packages/<name>/`. History is preserved:

```bash
# View hls.js history
git log -- packages/hls.js

# View rx-player history
git log -- packages/rx-player

# Checkout upstream release tags (rewritten for monorepo paths)
git show v1.6.15:packages/hls.js
git show v4.4.0:packages/rx-player
```

The monorepo tip is pinned to the versions listed above. Upstream release tags from both projects are available in this repository.

## Upstream Sources

- **hls.js v1.6.15** — https://github.com/video-dev/hls.js/releases/tag/v1.6.15
- **rx-player v4.4.0** — https://github.com/canalplus/rx-player/releases/tag/v4.4.0

## License

Each package is licensed under its upstream terms (both Apache-2.0). See the `LICENSE` file within each package directory.
