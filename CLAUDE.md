# CLAUDE.md

@AGENTS.md

**All project rules live in [`AGENTS.md`](AGENTS.md)** — the single source of truth for every AI
assistant (architecture, conventions, testing, quality gates, git workflow, the 23 Hard Rules,
PII learnings). Read it in full; do not re-add project rules here. Everything below applies ONLY
to Claude Code — operational refinements of rules already defined in `AGENTS.md`.

## Current State (v3.8.50)

OmniRoute — unified AI proxy/router. One endpoint, 341 LLM providers, auto-fallback. Key scale:

- **106 provider executors** (`open-sse/executors/`), **134+ service modules** (`open-sse/services/`)
- **109 MCP tools** (44 canonical + modules), **33 scopes**, 3 transports (stdio / SSE / Streamable HTTP)
- **150 DB migrations**, **117+ DB domain modules** (`src/lib/db/`)
- **19 combo routing strategies**, **3-layer resilience** (circuit breaker → connection cooldown → model lockout)
- **46 skill directories** (`skills/`), **5 A2A skills**, **3 cloud agents**
- **4,400+ test files** across Node native runner + Vitest; coverage gate at 60/60/60/60
- **~80 quality-gate scripts**, **26 CI workflows**, **43 i18n locales**

Monorepo workspaces: `open-sse` (streaming engine), `packages/browser-pool`.

## Quick Reference

```bash
npm install                        # Install + auto-generate .env
npm run dev                        # Dev server at http://localhost:20128
npm run build                      # Production build (Next.js 16 standalone)
npm run lint                       # ESLint (0 errors; warnings are pre-existing)
npm run typecheck:core             # TypeScript check
npm run test:coverage              # Unit tests + coverage gate
npm run test:vitest                # Vitest suite (MCP, autoCombo, cache)
npm run check                      # lint + test combined
node --import tsx/esm --test tests/unit/your-file.test.ts  # Single test
```

Both `test:unit` (Node native) AND `test:vitest` must pass — they cover non-overlapping files.

## Worktree isolation — Claude Code specifics

The full mandatory worktree protocol (base-branch confirmation, `.claude/worktrees/` canonical
path, `cp -al` node_modules, teardown rules) is in `AGENTS.md` → Git Workflow → "Worktree
isolation". Claude-Code-specific points:

- Confirm the base branch with the operator via `AskUserQuestion` (Hard Rule #19) unless they
  already told you.
- Prefer the native `EnterWorktree` tool — it already creates worktrees under
  `.claude/worktrees/` (the canonical path). Create the worktree with the documented `git
worktree add` command, then call `EnterWorktree` with its `path`.

## Cross-session safety — Claude Code specifics

Hard Rules #19/#21/#22 (in `AGENTS.md`) govern parallel sessions. Operational reminders for this
harness:

- **Replicate the `git stash` ban verbatim in the prompt of every subagent that touches git**
  (Agent tool / Workflow scripts) — subagents do not inherit this file, and the recorded
  recurrence of the stash incident came through a subagent.
- Before merging or pushing to any PR you did not create _this session_, run `git worktree list`
  and re-check `gh pr view <N> --json state,headRefOid` (Hard Rule #22b).
- End every session with the main checkout on the branch it started on.

## Superpowers / planning artifacts — path overrides

The `_tasks/` convention is defined in `AGENTS.md` → "Planning & Research Artifacts". The
superpowers skills ship with defaults that point at `docs/…` — those defaults are **overridden
here**. When a superpowers skill announces a path like "saved to `docs/superpowers/plans/…`",
rewrite it to the `_tasks/…` equivalent before writing:

| Artifact (skill)                   | Default (do NOT use)      | Save here instead                                             |
| ---------------------------------- | ------------------------- | ------------------------------------------------------------- |
| Plans (`writing-plans`)            | `docs/superpowers/plans/` | `_tasks/superpowers/plans/YYYY-MM-DD-<feature>.md`            |
| Specs / design (`brainstorming`)   | `docs/superpowers/specs/` | `_tasks/superpowers/specs/YYYY-MM-DD-<topic>-design.md`       |
| Research (`deep-research`, ad-hoc) | `docs/research/`          | `_tasks/research/…`                                           |
| Hand-offs (`/handoff`)             | —                         | `_tasks/hands-off/<YYYY-MM-DD>_<branch>_v<versão>_sess-<id>/` |

Commit those artifacts inside the `_tasks/` repo (`git -C _tasks …`), never in the main repo.

## Base-green before opening PRs

Before cutting a branch or opening a PR, run the base-green check (`AGENTS.md` → Git Workflow →
"Base-green check"; project skills reference it as `.agents/skills/_shared/base-green.md`). A PR
opened while the base tip is red must carry `⚠️ base-red inherited: #<issue>` in its body. To
drain an accumulated red state (base tip + red PRs), use the `/sweep-reds` skill.

## Key file locations

| What                          | Where                                      |
| ----------------------------- | ------------------------------------------ |
| Main request handler          | `open-sse/handlers/chatCore.ts`            |
| Combo routing engine          | `open-sse/services/combo.ts`               |
| Provider registry             | `open-sse/config/providerRegistry.ts`      |
| Circuit breaker               | `src/shared/utils/circuitBreaker.ts`       |
| Account fallback / cooldown   | `open-sse/services/accountFallback.ts`     |
| DB singleton                  | `src/lib/db/core.ts`                       |
| DB re-exports (do not modify) | `src/lib/localDb.ts`                       |
| Policy engine                 | `src/domain/policyEngine.ts`               |
| Error sanitization            | `open-sse/utils/error.ts`                  |
| Public credentials helper     | `open-sse/utils/publicCreds.ts`            |
| MCP server                    | `open-sse/mcp-server/server.ts`            |
| Route guard (loopback)        | `src/server/authz/routeGuard.ts`           |
| Feature flags                 | `src/shared/constants/featureFlagDefinitions.ts` |
| Provider constants            | `src/shared/constants/providers.ts`        |
| CLI entry point               | `bin/omniroute.mjs`                        |
| Electron main                 | `electron/main.js`                         |
| Quality baseline              | `quality-baseline.json`                    |
| ESLint suppressions           | `config/quality/eslint-suppressions.json`  |

## Sub-directory AGENTS.md files

These provide area-specific deep dives — read the relevant one before modifying that area:

- `open-sse/services/AGENTS.md` — 134+ service modules, combo routing engine, key services
- `src/lib/db/AGENTS.md` — SQLite persistence layer, 117+ domain modules, encryption/security
