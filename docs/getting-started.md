# Getting Started

This guide covers setting up the monorepo locally and running your first build.

## Prerequisites

| Requirement | Recommended | Notes |
|-------------|-------------|-------|
| **Node.js** | LTS (Iron / v20+) | Root `.nvmrc` uses `lts/iron` |
| **npm** | v9+ | Workspaces are configured in root `package.json` |
| **Git** | 2.30+ | Required for history-aware operations |

### Optional

| Tool | Used by |
|------|---------|
| **pnpm** | Alternative package manager (`pnpm-workspace.yaml` provided) |
| **Chrome / Firefox** | rx-player integration tests |
| **Rust + wasm32 target** | rx-player WASM DASH parser build (`build:wasm:*` scripts) |

## Installation

Clone the repository and install dependencies from the root:

```bash
git clone <your-monorepo-url>
cd mono-repo
npm install
```

Install a single workspace only:

```bash
npm install --workspace=packages/hls.js
npm install --workspace=packages/rx-player
```

### Node version

If you use [nvm](https://github.com/nvm-sh/nvm):

```bash
nvm use
```

The root `.nvmrc` pins `lts/iron`. Individual packages may specify stricter versions (e.g. hls.js uses Node `22.17.1` in `.node-version`).

## Build

Build all packages:

```bash
npm run build
```

Build individually:

```bash
npm run build:hls.js
npm run build:rx-player
```

### Expected outputs

| Package | Output directory | Main entry |
|---------|------------------|------------|
| hls.js | `packages/hls.js/dist/` | `dist/hls.js`, `dist/hls.mjs` |
| rx-player | `packages/rx-player/dist/` | `dist/es2017/index.js`, `dist/commonjs/index.js` |

## Run Demos

Each player includes a local demo server:

```bash
# hls.js — opens demo in browser
npm run start --workspace=packages/hls.js

# rx-player — starts demo web server
npm run start --workspace=packages/rx-player
```

## Verify Installation

After building, confirm artifacts exist:

```bash
ls packages/hls.js/dist/hls.js
ls packages/rx-player/dist/es2017/index.js
```

## Next Steps

- [Development](./development.md) — testing, linting, and day-to-day workflows
- [Packages](./packages.md) — choosing between hls.js and rx-player
- [Git History](./git-history.md) — exploring preserved upstream commits
