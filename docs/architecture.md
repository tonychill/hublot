# Architecture

Agents propose; only the risk gate can trade. Everything shares one SurrealDB instance, and every decision is recorded so it can be replayed and explained.

## Components

| Component | Language | Responsibility | Can trade? |
| --- | --- | --- | --- |
| Terminal (`apps/terminal`) | Next.js, TypeScript | Approvals, event stream, positions, graph, shadows, notes, calendar, kill switch | No; calls the approvals API |
| Risk gate (`services/riskgate`) | Go | Loads the rulebook, validates proposals, requests approval, submits orders, writes the ledger, kill switch, drawdown halt | **Yes, the only component** |
| Agent runner (`services/agents`) | Python, Claude Agent SDK | Runs research, signal scoring, bear-case, portfolio, review and forecaster agents on a schedule; writes proposals and notes | No |
| Analytics (`services/analytics`) | Python, FastAPI | Causal tests, forecasting, graph metrics, shadow pricing, backtests; exposed to agents as tools | No |
| SurrealDB | n/a | Tables (events, prices, ledger, shadows, notes) and the layered graph; live queries feed the terminal | n/a |
| Monitoring app | LGTM stack | OpenTelemetry collector, Loki, Grafana, Tempo, Mimir; alerting; outside health check | No |
| ntfy app | ntfy | Phone push for `pm-approvals`, `pm-critical`, `pm-info`, `pm-build` | No |

The Claude Agent SDK is Python and TypeScript only, so the agent runner is Python. Go is kept for the risk gate, where simple, auditable code matters most.

## Weekly loop

1. Ingestion jobs keep events, prices and signals current (point-in-time).
2. The weekly run starts the agents: research, then signal scoring, then bear case, then portfolio.
3. The portfolio agent writes order proposals with a thesis link, signals, bear case, exit condition, confidence and expected outcome.
4. The risk gate checks every proposal against `config/rulebook.yaml` and the graph's shared-exposure counts. Failures are rejected with reasons.
5. Passing proposals go to the approvals queue and ntfy `pm-approvals`. Tony approves in the terminal with a fresh passkey check.
6. The gate submits approved limit orders, records fills, and forks the shadow books.
7. The weekly review agent writes the review note: return split into market, sector and remainder; the three benchmarks; verdicts.

## Agents and tools

| Agent | Reads | Writes |
| --- | --- | --- |
| Research | Events, filings, prices, graph, Tony's field notes | Research notes, hypotheses |
| Signal scoring | Research notes, thesis signals | Signal scores against the thesis |
| Bear case | Proposals in draft, graph contagion paths | Bear-case section of each proposal |
| Portfolio | Scores, bear cases, positions, rulebook | Order proposals only |
| Weekly review | Ledger, shadows, benchmarks | Review note, verdicts, proposed rule changes |
| Forecaster | Graph, causal-tested edges, events, signals | Forecasts with ranges by horizon |

Tools are MCP servers exposed by `services/agents` and `services/analytics`: read-only SurrealDB queries, graph queries, causal tests, forecast runs, notes writer, and read-only broker data. No tool can reach an order endpoint (L1, L2).

Models are pinned by exact ID in `services/agents/models.yaml`. Routine jobs (event scoring) use a cheaper model; the portfolio, review and forecaster agents use a stronger one. Claude usage runs on an API key from the Console organization linked to the Foundation's Claude plan, so the plan's monthly credits apply; usage beyond them is billed and capped.

## Data model (SurrealDB)

| Area | Tables or records | Notes |
| --- | --- | --- |
| Events | `event`, `event_cluster` | `known_at` on every row (L11) |
| Market data | `price_bar`, `corporate_action`, `market_calendar` | Adjusted for splits and dividends |
| Ledger | `proposal`, `rule_check`, `approval`, `order`, `fill`, `lot` | Append-only (L10); lots carry cost basis for Form 990-PF |
| Shadows | `shadow_book`, `shadow_position`, `shadow_value` | Stayed-the-course, benchmark, rules-only, rejected ideas, alternative models, Edward Jones |
| Graph | Nodes with a `layer` field; `structural`, `impact` edges | Impact edges carry `causal_label`: correlation, tested or refuted |
| Notes | `note`, `note_link` | Markdown from Tiptap; system sections and Tony's sections kept apart |
| Audit | `audit_event` | Every login, approval, rule change proposal and kill switch use |
| Agent runs | `agent_run`, `tool_call` | Agent, prompt version, model version, tokens, cost (L13) |

Graph layers: markets; operations (airports, routes, fleets, suppliers, ports, marinas); macro; geography and weather; people and events. Keep to five to seven layers.

## Deployment

- One Docker image on Fly.io holds the terminal, risk gate, agent runner, analytics service and SurrealDB, started by a process supervisor (s6-overlay, supervisord or a short Go launcher).
- SurrealDB writes to a Fly volume, with a nightly export to object storage and a monthly restore drill.
- The monitoring stack (LGTM) runs as a separate Fly.io app, so it can alert when the main app is down. It doubles as the outside health check.
- ntfy runs as its own small Fly.io app, token-protected, anonymous access off.
- Services talk over Fly's private network. Each service has its own least-privilege SurrealDB user.
- Secrets live in Fly secrets. Only the risk gate can read broker keys.

## Authentication and access

| Layer | Approach |
| --- | --- |
| Network | Terminal, Grafana and SurrealDB behind Tailscale; not reachable from the public internet |
| Login | Passkeys through Better Auth, hardware key as backup, no passwords |
| Step-up | Fresh passkey check for every approval, rule-change proposal and kill-switch reset |
| Roles | Tony: full. Backup person: kill switch only. Agents: no terminal login |
| Sessions | Short; every login and approval in the audit log; `pm-critical` alert on a new device |

If ntfy sits behind Tailscale, iPhone push needs ntfy's upstream relay setting.

## Telemetry

Every service emits OpenTelemetry traces, metrics and logs to the collector. One agent run is traceable from trigger to tool calls to the record it wrote.

| Dashboard | Tracks |
| --- | --- |
| Agent performance | Runs, failures, duration, tokens and cost per agent and model |
| Tool calls | Calls per tool, errors, slow queries, data-source failures |
| Decision quality | Proposals made, passed or rejected by the gate, approved or rejected by Tony, reasons |
| Learning loop | Shadow verdicts, forecast hit rate by horizon, event-scoring precision |
| System health | Process uptime, supervisor restarts, volume space, backup success |

## Alerts

| ntfy topic | Content | Priority |
| --- | --- | --- |
| `pm-approvals` | Orders waiting; tap opens the approval screen | High |
| `pm-critical` | Drawdown halt, main app down, broker or Claude outage, new device login, key failure | Highest |
| `pm-info` | High-impact event on a holding, cost warnings, failed jobs | Low |
| `pm-build` | Phase reports and the daily digest | Low |

Approval never happens inside a notification. The tap opens the terminal for a passkey confirmation.

## Data sources

| Source | Use | Cost |
| --- | --- | --- |
| Alpaca market data and News API (Benzinga) | Prices, news | Free basic; Algo Trader Plus $99/mo once live |
| Financial Modeling Prep | Fundamentals, earnings calendar, call transcripts | Transcripts need Ultimate, $99/mo billed annually |
| SEC EDGAR, FRED, EIA, TSA, BTS, FAA, NOAA, National Hurricane Center | Filings, macro, jet fuel, passenger counts, airline data, weather | Free |
| X API | Optional sentiment | Pay per use |

Paid sources are gate G2. Prices were checked Dec 10, 2026.

## Libraries

| Area | Choice |
| --- | --- |
| Terminal | Next.js, Better Auth, Tiptap (open-source editor), Cytoscape.js and Sigma.js with Graphology; react-force-graph for the later 3D view |
| Go | Standard library first; SurrealDB Go SDK; OpenTelemetry Go |
| Python service | FastAPI, Pydantic, Polars or pandas, NumPy, SciPy |
| Causal | DoWhy, EconML, statsmodels |
| Forecasting | StatsForecast, MAPIE |
| Graph analysis | NetworkX on data read with the SurrealDB Python SDK |
| Data feeds | alpaca-py, edgartools, fredapi |
| Backtesting | vectorbt or a custom point-in-time replay |
| Agents | Claude Agent SDK (Python) |
