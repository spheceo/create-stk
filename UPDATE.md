# Dependency update guide

Instructions for agents updating this repository's own dependencies and the versions pinned for scaffolded projects.

Read `AGENTS.md` first for repo conventions, CI commands, and git workflow (commit locally; do not push to `main` without explicit user approval).

## Overview

This repo has two dependency surfaces:

1. **Monorepo packages** — `package.json` files that power development and the published CLI.
2. **Scaffold pins** — versions in `apps/cli/src/templates.ts` applied when `create-stk` generates a new project.

Keep scaffold frontend versions aligned with `apps/web` where they overlap (e.g. `next`, `react`, `tailwindcss`).

```
/workspace
├── package.json              # root workspace + transitive overrides
├── apps/cli/package.json     # create-stk CLI dependencies
├── apps/cli/src/templates.ts # scaffold version pins + post-download bumps
├── apps/web/package.json     # reference Next.js app (should match scaffold targets)
└── apps/web/biome.json       # Biome schema must match @biomejs/biome version
```

## Step 1 — Audit what's outdated

Run from the repo root:

```bash
bun outdated
cd apps/cli && bun outdated
cd ../web && bun outdated
```

For npm packages used only in scaffolds (not installed in this repo), check latest versions:

```bash
for pkg in create-next-app create-nuxt sv portless @tailwindcss/vite tailwindcss \
  @types/node dotenv tsx typescript svelte-adapter-bun @elysiajs/static elysia \
  @types/bun bun-types @sparticuz/chromium @t3-oss/env-core playwright-core \
  zod playwright; do
  echo -n "$pkg: "
  npm view "$pkg" version
done
```

For non-JS scaffold templates, check latest versions separately:

| Stack | How to check latest |
|-------|---------------------|
| Python (FastAPI) | `pip index versions fastapi` and `pip index versions uvicorn` |
| Go (Fiber) | `curl -s "https://proxy.golang.org/<module>/@latest"` |
| Rust (Axum) | `cargo search <crate> --limit 1` |

## Step 2 — Update monorepo packages

### Root (`package.json`)

| Field | What to update |
|-------|----------------|
| `devDependencies` | `turbo`, `@changesets/cli` |
| `overrides` | `picomatch`, `postcss`, `rollup`, `vite` — pin latest **patch/minor** within the same major to keep transitive deps consistent |

### CLI (`apps/cli/package.json`)

Update `dependencies` and `devDependencies` to latest compatible versions. This package is published as `create-stk`.

### Web (`apps/web/package.json`)

Update Next.js, React, Tailwind, Biome, and TypeScript tooling.

When `@biomejs/biome` changes, also update the `$schema` URL in `apps/web/biome.json`:

```json
"$schema": "https://biomejs.dev/schemas/<version>/schema.json"
```

### Install lockfile

```bash
cd /workspace
bun install
```

## Step 3 — Update scaffold pins (`apps/cli/src/templates.ts`)

All scaffold version constants live near the top of `templates.ts`. Edit the relevant blocks.

### JavaScript / TypeScript scaffolds (npm packages)

**`SCAFFOLD_PACKAGE_VERSIONS`** — used by `create-next-app`, `create-nuxt`, `sv`, and post-scaffold installs:

| Key | Used by | Notes |
|-----|---------|-------|
| `createNextApp` | Next.js template | Pin exact version (no `^`). Match `apps/web` `next` version. |
| `createNuxt` | Nuxt template | Pin exact version. |
| `sv` | Svelte template | Pin exact version. |
| `portless` | Next.js (optional `--portless`) | Use semver range (`^`). |
| `nuxtTailwindcss` | Nuxt post-install | Format: `tailwindcss@^x.y.z` |
| `nuxtTailwindcssVite` | Nuxt post-install | Format: `@tailwindcss/vite@^x.y.z` |
| `nodeTypes` | Empty Node template | Format: `@types/node@^x.y.z` |
| `dotenv` | Empty Node template | Format: `dotenv@^x.y.z` |
| `tsx` | Empty Node template | Format: `tsx@^x.y.z` |
| `typescript` | Empty Node template | Format: `typescript@^x.y.z` |
| `svelteAdapterBun` | Svelte + bun | Format: `svelte-adapter-bun@^x.y.z` |

**`ELYSIA_TEMPLATE_DEPENDENCIES`** — Elysia (Bun) and Serverless + Playwright templates:

- `@elysiajs/static`
- `elysia`

**`BUN_TEMPLATE_DEV_DEPENDENCIES`** — Bun-based templates:

- `@types/bun` — align with `packageManager` in root `package.json` when possible
- `bun-types`

**`SERVERLESS_PLAYWRIGHT_TEMPLATE_DEPENDENCIES`** / **`SERVERLESS_PLAYWRIGHT_TEMPLATE_DEV_DEPENDENCIES`**:

- `@sparticuz/chromium`
- `@t3-oss/env-core`
- `playwright-core`
- `playwright` (dev)
- `zod`
- spreads Elysia + Bun dev deps above

### External GitHub templates (downloaded via `giget`)

These templates ship with older dependency versions. After download, `templates.ts` patches them in place.

| Template ID | Source repo | Update function |
|-------------|-------------|-----------------|
| `go-fiber` | `gh:spheceo/go-fiber-template` | `updateGoFiberDependencies()` |
| `rust-axum` | `gh:spheceo/rust-axum-template` | `updateRustAxumDependencies()` |
| `python-fastapi` | `gh:spheceo/python-fast-template` | `updatePythonFastApiDependencies()` |
| `node-elysia` | `gh:spheceo/ts-elysia-template` | `updateDownloadedNodePackage()` + `ELYSIA_TEMPLATE_DEPENDENCIES` |
| `node-serverless-playwright` | `gh:spheceo/serverless-playwright` | `updateDownloadedNodePackage()` + serverless deps |
| `java-maven` | `gh:spheceo/java-maven-template` | No dependency bumps — template is used as-is |

#### Python (`updatePythonFastApiDependencies`)

`replaceInFile` rewrites minimum versions in `pyproject.toml`. Pattern:

```typescript
replaceInFile(pyprojectPath, '"fastapi>=OLD"', '"fastapi>=NEW"');
replaceInFile(pyprojectPath, '"uvicorn>=OLD"', '"uvicorn>=NEW"');
```

Keep the **left-hand** string as the version the upstream template still ships. Add a new line if the template version changed upstream.

#### Go (`updateGoFiberDependencies`)

`replacements` maps `module path + old version` → `module path + new version`.

Rules:

- Always keep entries for **both** the template's original version and the previously bumped version, so re-runs and template updates still match.
- After editing, verify with `go mod tidy` on a freshly scaffolded project if Go is available.

Example check:

```bash
curl -s "https://proxy.golang.org/github.com/gofiber/fiber/v3/@latest"
```

#### Rust (`updateRustAxumDependencies`)

`replacements` maps exact `Cargo.toml` dependency lines.

Rules:

- Match the full line including features, e.g. `'tokio = { version = "1.49.0", features = ["full"] }'`.
- Keep chains for version progression (e.g. `2.1.0` → `2.2.0` → `2.4.0`) so older template snapshots still upgrade correctly.
- `Cargo.lock` is deleted after patching so the end user's `cargo update` resolves fresh versions.

Check latest with:

```bash
cargo search axum --limit 1
cargo search tokio --limit 1
cargo search vercel_runtime --limit 1
```

## Step 4 — Compatibility rules

Apply these when choosing target versions:

### Safe to update

- Patch and minor bumps within the same major (e.g. `16.2.6` → `16.2.10`, `^1.4.28` → `^1.4.29`).
- `commander` major bumps have been applied before; run CLI tests after updating.
- Root `overrides` — stay on the same major unless you have a specific reason to jump.

### Defer unless explicitly requested

| Package | Current major | Latest major | Why defer |
|---------|---------------|--------------|-----------|
| `typescript` | 6.x | 7.x | Major; affects all TS projects |
| `@types/node` | 25.x | 26.x | Major; tied to Node type definitions |
| `tower-http` (Rust) | 0.6.x | 0.7.x | Major; needs scaffold integration testing |

### Keep in sync

| Scaffold key | Should match |
|--------------|--------------|
| `SCAFFOLD_PACKAGE_VERSIONS.createNextApp` | `apps/web` → `next` |
| `SCAFFOLD_PACKAGE_VERSIONS.nuxtTailwindcss` | `apps/web` → `tailwindcss` (same major.minor) |
| `BUN_TEMPLATE_DEV_DEPENDENCIES` `@types/bun` / `bun-types` | Root `packageManager` bun version |

## Step 5 — Verify

```bash
cd /workspace
bun install
bun run ci
```

`bun run ci` runs `lint` → `test` → `build` across the workspace via Turbo.

Confirm:

- [ ] `apps/cli` TypeScript compiles (`tsc`)
- [ ] All vitest tests pass (12 tests in `apps/cli/tests/`)
- [ ] `apps/web` Next.js build succeeds
- [ ] `bun outdated` shows no unexpected gaps (remaining items should only be deferred majors)

Optional manual smoke test for a JS scaffold:

```bash
cd /tmp
bunx tsx /workspace/apps/cli/src/index.ts my-test-app --project next --dry-run --pm bun --no-git
```

## Step 6 — Commit

Commit all changed files:

- `package.json`
- `apps/cli/package.json`
- `apps/cli/src/templates.ts`
- `apps/web/package.json`
- `apps/web/biome.json` (if Biome changed)
- `bun.lock`

Suggested commit message:

```
chore: update monorepo and scaffold package versions
```

Do **not** push until the user approves (see `AGENTS.md`).

If the CLI behavior or scaffold output meaningfully changed, add a changeset in `apps/cli`:

```bash
bun changeset
```

Default to **patch** bumps for dependency-only updates (`0.1.x`).

## Quick reference — files to touch

| What | File(s) |
|------|---------|
| Root turbo / overrides | `package.json` |
| CLI runtime deps | `apps/cli/package.json` |
| Web app deps | `apps/web/package.json` |
| Biome schema | `apps/web/biome.json` |
| Next / Nuxt / Svelte / Node scaffold versions | `apps/cli/src/templates.ts` → `SCAFFOLD_PACKAGE_VERSIONS` |
| Elysia / Bun / Playwright scaffold versions | `apps/cli/src/templates.ts` → `*_TEMPLATE_DEPENDENCIES` |
| Go Fiber post-download bumps | `apps/cli/src/templates.ts` → `updateGoFiberDependencies` |
| Rust Axum post-download bumps | `apps/cli/src/templates.ts` → `updateRustAxumDependencies` |
| Python FastAPI post-download bumps | `apps/cli/src/templates.ts` → `updatePythonFastApiDependencies` |
| Lockfile | `bun.lock` (regenerated by `bun install`) |

## Template inventory

| ID | Category | Package manager | Dependency update location |
|----|----------|-----------------|---------------------------|
| `next` | Frontend | npm/pnpm/bun | `SCAFFOLD_PACKAGE_VERSIONS` |
| `nuxt` | Frontend | npm/pnpm/bun | `SCAFFOLD_PACKAGE_VERSIONS` |
| `svelte` | Frontend | npm/pnpm/bun | `SCAFFOLD_PACKAGE_VERSIONS` |
| `node` | Backend | npm/pnpm/bun | `SCAFFOLD_PACKAGE_VERSIONS` (dev deps on install) |
| `node-elysia` | Backend | bun (forced) | `ELYSIA_TEMPLATE_DEPENDENCIES` + `BUN_TEMPLATE_DEV_DEPENDENCIES` |
| `node-serverless-playwright` | Backend | bun (forced) | `SERVERLESS_PLAYWRIGHT_TEMPLATE_*` |
| `java-maven` | Backend | none | upstream template only |
| `python-fastapi` | Backend | none | `updatePythonFastApiDependencies` |
| `go-fiber` | Backend | none | `updateGoFiberDependencies` |
| `rust-axum` | Backend | none | `updateRustAxumDependencies` |
