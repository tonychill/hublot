# Foundation portfolio manager

An agentic portfolio manager for the Foundation's cash brokerage account. Claude agents research and propose trades. A deterministic Go risk gate is the only component that can place an order. Tony approves orders until autonomy is earned. Trades go out once a week.

The constitution overrides everything else in this repo:

@CONSTITUTION.md

Read these when the task touches them, not by default:

- `docs/sdlc.md`: build phases B0 to B7, how a phase runs, human gates, decision log
- `docs/architecture.md`: components, data flow, deployment, telemetry, auth, alerts
- `docs/rulebook.md`: the trading limits the risk gate enforces
- `docs/compliance.md`: private foundation law and where the system enforces it
- `docs/specs/`: one folder per spec; start from `docs/specs/_template/`
- `docs/decisions/`: decision log (`DEC-####`) and architecture decision records
- `docs/gates/`: requests waiting on Tony; `open.md` is the list
- `docs/postmortems/`, `docs/runbooks/`, `docs/phases/`: incidents, operations, phase reports and daily digests

## Layout

| Path | What lives there |
| --- | --- |
| `apps/terminal/` | Next.js terminal: approvals, event stream, positions, graph, shadows, notes, calendar |
| `services/riskgate/` | Go: risk gate, broker adapter, approvals API, ledger writer, kill switch |
| `services/agents/` | Python: agent runner on the Claude Agent SDK, MCP tools, prompts |
| `services/analytics/` | Python FastAPI: causal analysis, forecasting, graph metrics, backtests, shadow pricing |
| `db/` | SurrealDB schema, versioned migrations, seeded fixture dataset |
| `evals/` | Agent evaluation set, graders, scorecard |
| `config/` | `rulebook.yaml` and `universe.yaml` (Tony-owned, gate G3) |
| `deploy/` | Dockerfile, process supervisor, `fly.toml`, monitoring app (LGTM), ntfy app |
| `e2e/` | Playwright end-to-end tests |

## Commands

B0 creates these Make targets. Keep this list current when they change.

- `make dev`: run everything locally in mock mode
- `make test`: all unit and integration tests
- `make test-go`, `make test-py`, `make test-web`: one layer
- `make e2e`: Playwright against a running stack
- `make eval`: run the agent eval set and print the scorecard
- `make lint`: all linters and type checks
- `make db-migrate`, `make db-seed`: apply migrations, load the fixture dataset

## Working agreements

- No spec, no code. Write or extend one with `/spec`.
- Build a phase with `/build-phase`; build each scenario with `/tdd`.
- Unsure about something? Do not stop. Record it with `/decide` and keep going.
- Hit a human gate? Use `/gate`, then continue with other work.
- Never edit `CONSTITUTION.md` or anything in `config/`. Propose changes with `/decide`.
- A bug, failed deploy or bad trade gets `/postmortem`.
- Prompt, model or tool change: `/eval` before merging.
- A rule that comes from law: add the source with `/reg-library` first.
- Shipping: `/deploy`. Once a day while building: `/digest`.
- Before calling anything done, run the checks and get sign-off from the `reviewer` subagent.
- Commits use Conventional Commits. No AI attribution anywhere in the repo.
