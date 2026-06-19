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
├── docs/                # Shared monorepo documentation
├── packages/
│   ├── hls.js/          # HLS.js player (Apache-2.0)
│   └── rx-player/       # RxPlayer (Apache-2.0)
├── package.json         # npm workspaces root
├── pnpm-workspace.yaml  # optional pnpm support
└── README.md
```

Each package retains its original directory layout, tooling, and documentation. Build and test commands are run from within each package directory unless noted otherwise.

## Documentation

Full guides live in [`docs/`](docs/README.md):

| Guide | Description |
|-------|-------------|
| [Getting Started](docs/getting-started.md) | Setup, install, and first build |
| [Architecture](docs/architecture.md) | Layout, workspaces, and history import |
| [Packages](docs/packages.md) | hls.js vs rx-player comparison |
| [Development](docs/development.md) | Build, test, and lint workflows |
| [Git History](docs/git-history.md) | Exploring preserved upstream commits |
| [Versions](docs/versions.md) | Pinned releases and changelogs |
| [Upstream Sync](docs/upstream-sync.md) | Updating from upstream repos |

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

See [Development](docs/development.md) for build, test, and lint commands. Package-specific docs remain in each package's `README.md`.

## Git History

Both upstream repositories were imported with their complete commit history. See [Git History](docs/git-history.md) for commands and [Versions](docs/versions.md) for pinned release details.

## License

Each package is licensed under its upstream terms (both Apache-2.0). See the `LICENSE` file within each package directory.
