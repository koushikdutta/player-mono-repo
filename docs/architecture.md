# Architecture

This document describes the monorepo layout, how upstream repositories were combined, and the conventions used throughout.

## Overview

```
mono-repo/
├── docs/                    # Shared monorepo documentation (this folder)
├── packages/
│   ├── hls.js/              # HLS.js — HTTP Live Streaming client
│   └── rx-player/           # RxPlayer — DASH / Smooth Streaming client
├── package.json             # npm workspaces root
├── pnpm-workspace.yaml      # pnpm workspace definition
├── .nvmrc                   # Node version (lts/iron)
├── .npmrc                   # Shared npm settings
├── .editorconfig            # Editor formatting defaults
└── README.md                # Repository entry point
```

## Design Goals

1. **Preserve upstream git history** — every commit from both source repositories remains accessible via `git log -- packages/<name>`.
2. **Pin known-good releases** — the monorepo tip targets specific upstream tags (`hls.js v1.6.15`, `rx-player v4.4.0`).
3. **Minimal root coupling** — packages keep their original tooling, configs, and internal docs; the root only provides workspace orchestration.
4. **Independent evolution** — each package can be built, tested, and developed in isolation.

## Workspace Model

The root `package.json` defines npm workspaces:

```json
"workspaces": [
  "packages/hls.js",
  "packages/rx-player"
]
```

This enables:

- Single `npm install` at the root (hoists shared dependencies where possible)
- Cross-package scripts via `--workspace=<name>`
- Root-level convenience scripts (`build`, `test`, `clean`)

Packages are **not** published from the monorepo root — each retains its own `package.json` name and upstream identity.

## History Import Process

Both upstream repositories were merged using the following pipeline:

```
┌─────────────────┐     git filter-repo      ┌──────────────────────────┐
│ video-dev/hls.js│ ──► (to-subdirectory) ──►│ packages/hls.js/*        │
└─────────────────┘                          └────────────┬─────────────┘
                                                          │
                                                          ▼
                                               ┌──────────────────────┐
                                               │   Monorepo (main)    │
                                               │  unrelated histories │
                                               └──────────▲───────────┘
                                                          │
┌─────────────────────┐    git filter-repo      ┌──────────┴───────────┐
│ canalplus/rx-player│ ──► (to-subdirectory) ──►│ packages/rx-player/* │
└─────────────────────┘                          └──────────────────────┘
```

Steps performed:

1. Clone each upstream repository with full history.
2. Rewrite paths with `git filter-repo --to-subdirectory-filter packages/<name>`.
3. Merge the first repo into an empty monorepo (`--allow-unrelated-histories`).
4. Merge the second repo the same way.
5. Pin each package tree to the target release tag.
6. Tag the monorepo state as `monorepo-v1.0.0`.

All upstream release tags (e.g. `v1.6.15`, `v4.4.0`) are available in this repository and point to commits under the rewritten paths.

## Configuration Layers

| Layer | Location | Scope |
|-------|----------|-------|
| Monorepo root | `.nvmrc`, `.npmrc`, `.editorconfig`, `.gitignore` | Shared developer experience |
| Package | `packages/*/package.json`, linters, tsconfig | Package-specific tooling |
| Package docs | `packages/*/README.md`, `packages/*/doc/` | Upstream documentation |

Root configuration intentionally stays lightweight. Do not move package-specific tooling to the root unless there is a clear cross-package benefit.

## Tagging Convention

| Tag | Meaning |
|-----|---------|
| `v1.6.15`, `v4.4.0`, etc. | Upstream release tags (rewritten paths) |
| `monorepo-v1.0.0` | Monorepo milestone: initial import with pinned versions |

## Related Docs

- [Git History](./git-history.md) — commands for exploring imported history
- [Upstream Sync](./upstream-sync.md) — updating to newer upstream releases
- [Versions](./versions.md) — current pinned versions and changelogs
