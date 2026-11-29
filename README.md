# rig

Keeps a lane's lights on while nobody is in it: a heartbeat every minute, a status board, and
a morning digest of what ran overnight.

```sh
cp .env.example .env   # set LANE_MARKER
pnpm install
pnpm dev               # http://localhost:8787
```

Working on it with an agent: start at [AGENTS.md](AGENTS.md).

## About this project

rig is a small, deliberately minimal Node service for an unattended workspace (a "lane") where
automated jobs run overnight. It does three things:

| Feature | Route | What it does |
|---------|-------|--------------|
| **Heartbeat** | — | Writes a liveness file every 60 seconds that any supervisor or agent can read. |
| **Status board** | `/` | One server-rendered page showing the lane's state, with a link to each night's digest and its counts. |
| **Morning digest** | `/digest/:night`, `/api/digest/:night` | Turns the night's JSONL run log into one row per job: runs, retries, last status, last error, owner, and first and last time. Available as an HTML page and as JSON. |

**Tech stack:** TypeScript (strict), [Hono](https://hono.dev/) with server-rendered JSX and no
client JavaScript, Node 22+, Vitest, pnpm.

### What it demonstrates

- **Agent-team delivery workflow.** Each feature starts as a written plan. A custom agent skill
  (`.agents/skills/plan-to-issues`) splits the plan into GitHub issues, and a human reviews the
  split before it is published. Workers then take one issue each on separate branches, and
  every issue closes with a standard comment recording the harness, the model and the commit.
  The morning digest was delivered this way as 6 issues, merged in parallel.
- **Decisions on record.** Architecture Decision Records in `docs/adr/` cover server-only
  rendering, plans as files and work as issues, public short-lived previews, and a fallback
  for when GitHub issues can't be reached.
- **Robust parsing.** A malformed log line is counted instead of crashing the page, a missing
  owner is shown as `—`, and timestamps keep their original offset.
- **Tested through the HTTP layer.** Route tests call `app.request()` against real run-log
  fixtures in `runs/`.

```
src/
  app.tsx          routes
  heartbeat.ts     liveness beat
  status.ts        board data
  digest/          run-log reader and types
  views/           server-rendered JSX views
test/              Vitest route and reader tests
docs/              vision, style guide, ADRs, finished plans
```
