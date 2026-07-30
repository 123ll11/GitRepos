# Agents working on GBrain

Compact operating protocol. Claude Code reads `./CLAUDE.md` automatically.
Everyone else: start here.

## Critical gotchas (read first)

- **Install method**: `git clone + bun install + bun link`. NEVER `bun install -g github:garrytan/gbrain` (postinstall hook blocked) or `bun add -g gbrain` (npm squatting).
- **Bun version**: Requires `>=1.3.10` (check `engines.bun` in package.json).
- **Trust boundary**: `OperationContext.remote` is REQUIRED since v0.26.9. CLI sets `remote: false`, MCP sets `remote: true`. Anything not strictly `false` is treated as remote.
- **Privacy**: NEVER commit real names, companies, or funds. Use placeholders (`alice-example`, `acme-example`).
- **WASM assets**: Committed to repo. CI guard `scripts/check-wasm-embedded.sh` fails if compiled binary silently falls back to recursive chunks.

## Install (5 min)

```bash
git clone https://github.com/garrytan/gbrain ~/gbrain && cd ~/gbrain
bun install && bun link
gbrain init                     # PGLite default, zero-config
gbrain doctor --json            # verify all checks pass
```

Full 9-step flow: [`./INSTALL_FOR_AGENTS.md`](./INSTALL_FOR_AGENTS.md).

## Read this order

1. `./AGENTS.md` (this file) — install + operating protocol.
2. [`./CLAUDE.md`](./CLAUDE.md) — architecture reference, key files, trust boundaries.
3. [`./docs/architecture/brains-and-sources.md`](./docs/architecture/brains-and-sources.md) — two-axis mental model (brain = which DB, source = which repo).
4. [`./skills/conventions/brain-routing.md`](./skills/conventions/brain-routing.md) — agent-facing decision table.
5. [`./skills/RESOLVER.md`](./skills/RESOLVER.md) — skill dispatcher. Read before any task.

## Quick reference

### Development commands

```bash
# Inner loop
bun run dev                     # run CLI from source
bun test test/markdown.test.ts  # specific unit test
bun run test                    # parallel 8-shard unit tests (~85s)

# Pre-push gate (matches CI)
bun run verify                  # privacy + jsonb + progress + test-isolation + wasm + admin-build + typecheck

# Full CI gate (Docker required)
bun run ci:local                # gitleaks + unit + ALL 29 E2E files
bun run ci:local:diff           # diff-aware subset

# E2E setup
docker compose -f docker-compose.test.yml up -d
DATABASE_URL=postgresql://postgres:postgres@localhost:5434/gbrain_test bun run test:e2e
```

### Test isolation rules (critical)

| Rule | Banned | Fix |
|------|--------|-----|
| **R1** | `process.env.X = ...` mutation | Use `withEnv()` from `test/helpers/with-env.ts` |
| **R2** | `mock.module(...)` | Rename to `*.serial.test.ts` |
| **R3** | `new PGLiteEngine(` outside ~50 lines after `beforeAll(` | Use canonical PGLite block |
| **R4** | `new PGLiteEngine(` without paired `afterAll(disconnect)` | Add `afterAll(() => engine.disconnect())` |

Canonical PGLite block (R3 + R4 compliant):

```ts
import { PGLiteEngine } from '../src/core/pglite-engine.ts';
import { resetPgliteState } from './helpers/reset-pglite.ts';

let engine: PGLiteEngine;

beforeAll(async () => {
  engine = new PGLiteEngine();
  await engine.connect({});
  await engine.initSchema();
});
afterAll(async () => { await engine.disconnect(); });
beforeEach(async () => { await resetPgliteState(engine); });
```

### Architecture (contract-first)

- `src/core/operations.ts` — ~47 shared operations. CLI and MCP server generated from this.
- `src/core/engine.ts` — Pluggable BrainEngine interface (`'pglite'` | `'postgres'`).
- `src/cli.ts` — CLI entry point. Sets `remote: false`.
- `src/mcp/server.ts` — MCP server. Sets `remote: true`.
- `OperationContext.remote` — Trust boundary. Required field since v0.26.9.

### Adding operations

1. Add to `src/core/operations.ts` (define params, handler, cliHints).
2. Add tests.
3. CLI, MCP server, and tools-json auto-generated.

CLI-only commands: create `src/commands/mycommand.ts` + add case to `src/cli.ts`.

## Eval (retrieval changes)

Capture is OFF by default. To benchmark retrieval changes:

```bash
export GBRAIN_CONTRIBUTOR_MODE=1     # enable capture
gbrain eval export --since 7d > base.ndjson
# ... make change ...
gbrain eval replay --against base.ndjson
```

Full guide: [`docs/eval-bench.md`](./docs/eval-bench.md).

## Before shipping

```bash
bun run verify                  # must pass
bun run ci:local                # full gate (Docker + gitleaks required)
```

Ship via the `/ship` skill, not by hand.

## Common tasks

- **Configure:** [`docs/ENGINES.md`](./docs/ENGINES.md), [`docs/guides/live-sync.md`](./docs/guides/live-sync.md)
- **Debug:** `gbrain doctor --fix`, [`docs/guides/minions-fix.md`](./docs/guides/minions-fix.md)
- **Migrate:** `gbrain apply-migrations`, [`docs/UPGRADING_DOWNSTREAM_AGENTS.md`](./docs/UPGRADING_DOWNSTREAM_AGENTS.md)
- **Everything else:** [`./llms.txt`](./llms.txt) is the full documentation map.

## Forks

Regenerate `llms.txt` + `llms-full.txt` before publishing:
`LLMS_REPO_BASE=https://raw.githubusercontent.com/your-org/your-fork/main bun run build:llms`
