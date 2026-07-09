## Instructions

- Use shell or Node tools (no Python).
- Run type-checks after code changes.
- Do not edit tests unless asked.

## Monorepo

- Bun workspace with apps in `apps/*`.
- CLI package: `apps/cli` (Changesets + `CHANGELOG.md` live here).
- Web app: `apps/web`.
- Turbo runs repo tasks; root `bun run ci` runs `lint`, `test`, `build` sequentially.

## Publishing (CLI)

- Add a changeset: `bun changeset`.
- Default to patch changes only unless the user explicitly states the update is major, breaking, or should be minor/major.
- For CLI releases, keep incrementing `0.1.x` patch versions by default instead of bumping `0.x.0`.
- Merge the Changesets PR; GitHub Actions runs `bun run release`.

## Cursor Cloud specific instructions

- Bun (`1.3.14`) is preinstalled in the environment and `bun install` runs on startup; no manual dependency install is needed.
- Standard tasks are in the root `package.json` and run via Turbo: `bun run lint`, `bun run test`, `bun run build` (or `bun run ci` for all three).
- Web app (`apps/web`, Next.js): `bun run dev` starts it on `http://localhost:3000`. This root `dev` script excludes `apps/cli`.
- CLI (`apps/cli`, `create-stk`): run it with `bun run cli:dev -- <args>` (e.g. `bun run cli:dev node <dir> --pm bun --no-git --skip-install`). Its `lint` script is `tsc` (type-check only), and `test` is Vitest; `apps/web` has no `test` script.
- CLI templates other than `node`/`next` (e.g. `go-fiber`, `rust-axum`, `python-fastapi`, `nuxt`, `svelte`, `node-elysia`, `node-serverless-playwright`) fetch remote templates via `giget`/`create-*` and may need network and extra toolchains (go, cargo, uv). The `node` template is fully local and best for offline smoke tests. Existing tests only use `--dry-run`, so they need no network.
