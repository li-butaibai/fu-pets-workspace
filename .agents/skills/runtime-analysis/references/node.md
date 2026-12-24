# Node / TypeScript services

Intent: turn manifest facts into a runnable launch entry, not to guess.

## Where to look

- `package.json` → `scripts` (start/dev/build), `engines.node`, `packageManager`, workspaces.
- Lockfile: `pnpm-lock.yaml` / `yarn.lock` / `package-lock.json` — the presence of `better-sqlite3`,
  `pg`, `mysql2`, `ioredis` already narrows the dependency list.
- `tsconfig.json` → `outDir` + `paths` (tells you whether the entry is compiled or run by `tsx`).
- `.env`, `.env.example`, `docker-compose*.yml` → ports, DB URLs, required secrets (never copy values).
- Framework marker: `next.config.*` (Next), `vite.config.*` (Vite dev server), `nest-cli.json` (Nest),
  `app.listen(` / `createServer(` for plain Express/Fastify.

## Deriving the launch entry

| Signal                            | Start command                    | Port source                      |
| --------------------------------- | -------------------------------- | -------------------------------- |
| `scripts.dev` present             | `pnpm dev` (or the script name)  | `PORT` / `process.env.PORT` read |
| Next with `next start`            | `pnpm build && pnpm start`       | `-p` or `PORT`, default `3000`   |
| Nest `main.ts` `listen(3000)`     | `pnpm start:prod` after build    | literal argument in `listen()`   |
| no script, `src/index.ts` present | `node --experimental-strip-types src/index.ts` | default `3000`      |

Health check: prefer a real route (`/health`, `/healthz`, `/api/health`). If none exists, record
`health: { kind: "tcp", port }` and say so — do not invent an HTTP endpoint.

## Common failure modes to check before declaring "runnable"

- `engines.node` vs the runtime you are about to launch (record both, flag a mismatch as a risk).
- Native modules built for a different ABI (Electron vs system Node) — rebuild, do not ignore.
- Workspace packages that resolve through `exports`/`types` but are not built yet (`pnpm build` first).
- `NODE_ENV=production` skipping devDependencies that the start script needs.

## Signals that belong in the runtime contract

- `services[]`: one entry per process the repo expects (web, worker, scheduler).
- `ports[]`: where each entry actually binds (grep `listen(`, `PORT`, compose `ports:`).
- `dependencies[]`: only what must be reachable at start (DB, cache, queue) — with how you know.
- `risks[]`: anything read from config but unverifiable in static analysis.
