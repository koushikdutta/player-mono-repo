# Development

Day-to-day development workflows for building, testing, and linting packages in this monorepo.

## Root Scripts

Run from the repository root:

| Script | Command | Description |
|--------|---------|-------------|
| `build` | `npm run build` | Build all workspaces |
| `build:hls.js` | `npm run build:hls.js` | Build hls.js only |
| `build:rx-player` | `npm run build:rx-player` | Build rx-player only |
| `test` | `npm run test` | Run tests in all workspaces (if defined) |
| `clean` | `npm run clean` | Clean build artifacts (if defined) |

## hls.js Development

Working directory: `packages/hls.js`

### Common commands

```bash
cd packages/hls.js

npm run build          # Production build (rollup + types)
npm run build:watch    # Watch mode with rebuild
npm run dev            # Build watch + local demo server
npm run start          # Alias for dev
npm run test           # Unit + functional tests
npm run test:unit      # Karma unit tests
npm run test:func      # Mocha functional tests
npm run lint           # ESLint
npm run lint:fix       # ESLint with auto-fix
npm run type-check     # TypeScript check
npm run sanity-check   # Full CI-like validation
```

### Demo

```bash
npm run serve --workspace=packages/hls.js
# Serves demo at http://localhost:8080/demo
```

### Build requirements

- Node `22.17.1` (see `.node-version`)
- Rollup, TypeScript, api-extractor for type generation

---

## rx-player Development

Working directory: `packages/rx-player`

### Common commands

```bash
cd packages/rx-player

npm run build              # Standard build
npm run build:all          # All build variants
npm run check              # Types + lint
npm run check:types        # TypeScript only
npm run lint               # ESLint on src/
npm run lint:all           # Lint src, demo, scripts, tests
npm run test:unit          # Vitest unit tests
npm run test:integration   # Browser integration tests (Chrome + Firefox)
npm run demo               # Build demo
npm run start              # Demo web server
npm run doc                # Generate API documentation
```

### Integration tests

Integration tests require a successful build first:

```bash
npm run build --workspace=packages/rx-player
npm run test:integration --workspace=packages/rx-player
```

Browser-specific runs:

```bash
npm run test:integration:chrome --workspace=packages/rx-player
npm run test:integration:firefox --workspace=packages/rx-player
```

### WASM parser (optional)

rx-player includes a Rust WASM module for DASH manifest parsing:

```bash
npm run build:wasm:debug --workspace=packages/rx-player
npm run build:wasm:release --workspace=packages/rx-player
```

Requires Rust toolchain with `wasm32-unknown-unknown` target installed.

---

## Code Style

| Setting | Location | Value |
|---------|----------|-------|
| EditorConfig | Root `.editorconfig` | 4-space indent, LF line endings |
| npm | Root `.npmrc` | `save-exact=true`, `legacy-peer-deps=true` |
| Prettier | Per-package | Each package has its own Prettier config |

Run formatting per package:

```bash
npm run prettier --workspace=packages/hls.js
npm run fmt:prettier --workspace=packages/rx-player
```

## Making Changes

### Package-only changes

1. Work inside `packages/<name>/`
2. Follow the package's existing CONTRIBUTING guidelines
3. Run that package's lint and test scripts before committing
4. Commit with a message scoped to the package:

   ```
   fix(hls.js): resolve buffer stall on segment boundary
   feat(rx-player): add getWallClockOffset usage in demo
   ```

### Monorepo-wide changes

Changes to root config, shared docs, or workspace setup should be committed separately:

```
chore: update root workspace scripts
docs: add upstream sync guide
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `npm install` peer dependency warnings | Root `.npmrc` sets `legacy-peer-deps=true` |
| hls.js build fails on types | Ensure Node 22+; run `npm run build:types` |
| rx-player integration tests fail | Run `npm run build` first; ensure Chrome/Firefox available |
| Wrong Node version | Run `nvm use` at root; check package `.node-version` |

## Related Docs

- [Getting Started](./getting-started.md)
- [Packages](./packages.md)
- [Git History](./git-history.md)
