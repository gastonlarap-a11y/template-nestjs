# template-nestjs

NestJS 11 microservice template on **Fastify**, **Prisma 7** (SQL Server adapter), **Zod v4** and
**nestjs-pino**, organized as **Vertical Slice Architecture**. pnpm 11, Node ≥ 24 (Active LTS).
Aliases: `@app/*` → `libs/*`, `@env` → `env/`. Rationale and details: [ARCHITECTURE.md](./ARCHITECTURE.md).

## Commands

```bash
pnpm install                 # install deps
pnpm start:dev               # run with watch (APP_ENV selects env/.env.<stage>)
pnpm build                   # nest build + tsc-alias (resolves @app/@env aliases)
pnpm test                    # jest unit tests (*.spec.ts)
pnpm test:e2e                # jest e2e (test/*.e2e-spec.ts)
pnpm typecheck               # tsc --noEmit (strict)
pnpm lint                    # eslint --fix
pnpm auth:token              # generate a local HS256 mock JWT
pnpm prisma:generate         # regenerate Prisma client
pnpm prisma:migrate          # create/apply a dev migration
pnpm docker:up / docker:down # SQL Server via docker compose
```

Always run `pnpm typecheck` and `pnpm test` after a change; `pnpm test:e2e` when touching
bootstrap, guards, filters or interceptors. If a script aborts with
`ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`, `node_modules` is stale: run `pnpm install` first.

## Non-negotiable architectural rules

1. **VSA — by action, not by layer.** Each operation lives in `src/features/<dominio>/<accion>/`
   with `<accion>.handler.ts`, `<accion>.dto.ts` and `<accion>.spec.ts` side by side, no
   subfolders. No `domain/`, `application/` or `infrastructure/` layers. Dependencies flow
   `src → libs`, never `libs → src`.
2. **Inject `PrismaService` directly** into the handler. No repositories or abstract interfaces.
3. **Native NestJS exceptions** (`NotFoundException`, `ConflictException`, …) thrown from the
   handler. No `DomainException` subclasses.
4. **Fastify, not Express**: no Express-only middleware/APIs, no `@nestjs/platform-express`.
5. **Zod for all validation**: DTOs via `createZodDto` (`nestjs-zod`); env via
   `env/env.schema.ts`. Never `class-validator`.
6. **Environment via `env/` + `APP_ENV`** (`local|dev|qa|prod`, default `local`): active file
   `env/.env.<APP_ENV>`; no root `.env`. New vars go in `env/env.schema.ts` **and**
   `env/.env.example` (the only committed env file). Read config through `AppConfigService`,
   never `process.env`.
7. **Uniform envelope** `ApiEnvelope<T>` (`@app/common`): handlers return it with
   `success: true`; the global `AllExceptionsFilter` emits the same shape with `success: false`.
   Shape `{ success, data, message, meta: { timestamp }, errors? }`. No `TransformInterceptor`
   or `@SkipResponseEnvelope()` (removed).
8. **Dual-strategy auth chosen at boot** by `USE_LOCAL_MOCK_AUTH`: Azure AD JWKS (RS256) or a
   local HS256 mock. Guards are global; adjust per route with `@Public()` / `@Roles()`.

## Conventions

- Each `libs/*` exposes a curated barrel `index.ts`; import via `@app/<lib>`, not deep paths.
- TypeScript is fully strict — never loosen `tsconfig.json`.
- Unit tests co-located as `*.spec.ts` in the slice; e2e tests in `test/`.
- Pagination: reuse `PaginationQuerySchema` and `buildPaginationMeta` from `@app/common`.
- Third-party APIs (Fastify, Prisma 7, Zod, Azure SDKs): check the official docs of the latest
  stable version before writing code — never from training data.

## Dependencies

Before bumping anything read [docs/dependency-updates.md](./docs/dependency-updates.md). Hard
rule: `fastify` stays pinned exactly to what `@nestjs/platform-fastify` requires — confirm a
single resolved version with `pnpm why <pkg>`. pnpm config lives in `pnpm-workspace.yaml`.

## Git

- Commit, push or open PRs only when the user explicitly asks; never directly to `main`.
- No AI attribution anywhere (no `Co-Authored-By` trailers, no "Generated with" lines).
- Before pushing: sync with `origin/main`, resolve conflicts locally, re-run typecheck + test.
  `.claude/hooks/git-safety.sh` enforces attribution and sync for Claude Code — follow the rule
  anyway. PRs via `gh pr create` against `main`.

## Agent tooling

- `.mcp.json`: `prisma-local` and `azure` (started `--read-only`; never commit that flag removed).
- `.claude/skills/code-review/`: VSA-aware review checklist — use it before committing a diff.

<!-- dev-harness:agreement:start -->
<!-- Written by `harness repo adopt` from dev-harness/standards/agreement.md. Edit it there, then adopt again. -->

## Working agreement

- **Language**: talk to the person in Spanish; code, identifiers, comments, commit messages and
  config files are in English.
- **Authorship**: commits, pull requests and issues carry only the person's identity — no
  co-author trailer, no "generated with" footer, no AI attribution anywhere.
- **Publishing**: commit, push, open or merge a pull request only when the person orders it; then
  on a branch, with Conventional Commits (`feat|fix|refactor|test|chore(scope): message`).
- **No cost**: nothing that costs money — a paid API key, credits, a plan, paid CI minutes —
  unless the person said so first.
- **Verify before you say**: run this repository's own checks and report what they really
  printed; name what stayed unverified.
- **Look it up, or ask**: for a third-party API read its official documentation instead of
  trusting memory; when a request can be read two ways, ask.

<!-- dev-harness:agreement:end -->
