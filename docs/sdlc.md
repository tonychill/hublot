# SDLC: autonomous build

Claude builds this system on its own, phase by phase. Specs are grouped into phases. Each phase runs until its done criteria pass, and work stops for Tony only at the human gates in `CONSTITUTION.md` Article 6.

## Roles

| Role | Who | Does |
| --- | --- | --- |
| Owner | Tony | Approves the constitution and each phase's spec bundle (G1), handles G2 to G5, reads the daily digest |
| Builder | Claude Code session running `/build-phase` | Writes specs, tests and code; records decisions; never grades its own work |
| Reviewer | `reviewer` subagent, fresh context | Checks each spec's work against the constitution and acceptance criteria |

## Artifacts

| Artifact | Location | Notes |
| --- | --- | --- |
| Spec | `docs/specs/<phase>-<slug>/spec.md` | Pain point, brief, stories, BDD scenarios with security and performance criteria |
| Phase bundle | `docs/specs/<phase>-bundle.md` | List of specs in the phase, order, done criteria; Tony approves once (G1) |
| Decision record | `docs/decisions/DEC-####-<slug>.md` | Every judgement call made without Tony |
| ADR | `docs/decisions/ADR-####-<slug>.md` | Lasting architecture choices |
| Gate request | `docs/gates/GATE-####-<slug>.md` | What Tony must do, why, and what is parked meanwhile |
| Postmortem | `docs/postmortems/PM-####-<slug>.md` | Incident or bug, cause, fix, new tests, eval cases, runbook entries |
| Runbook | `docs/runbooks/<topic>.md` | How to operate and recover |
| Phase report | `docs/phases/<phase>-report.md` | What shipped, decisions made, open gates, metrics |

## Build phases

| Phase | Specs | Done when |
| --- | --- | --- |
| **B0 Foundation** | Repo skeleton and Make targets; CI; SurrealDB schema and migrations; append-only ledger and audit tables; point-in-time storage; seeded fixture dataset; Docker image with process supervisor; Fly.io dev and staging; LGTM monitoring app with OpenTelemetry collector; ntfy app and topics | Clean deploy to staging; traces, metrics and logs reach Grafana; a test alert reaches the phone |
| **B1 Safety core** | Risk gate and rulebook loader; Alpaca paper adapter; approvals API with step-up auth; kill switch; drawdown halt; outage handling (fail closed); audit log | Every rule, halt and outage path has a passing test, including fuzzed and adversarial orders |
| **B2 Data** | Ingestion from Alpaca (prices, news), SEC EDGAR, FRED, EIA, TSA, NOAA, FMP; event store; duplicate grouping; corporate actions and market calendar | Feeds run on schedule; a point-in-time replay returns only what was known then |
| **B3 Agents** | Agent runner on the Claude Agent SDK; MCP tools; research, signal scoring, bear-case and portfolio agents; eval set and graders; cost caps; prompt and model versioning | Eval scores meet the bar; caps enforced; no agent can reach an order endpoint |
| **B4 Terminal v1** | Auth (Tailscale, passkeys, roles); approvals queue; positions and exposure; event stream; command bar; kill switch; calendar; installable phone app with web push | Full weekly loop runs end to end on Alpaca paper, approved from the phone |
| **B5 Learning loop** | Shadow books including Edward Jones; delta attribution; verdicts; notes panel (Tiptap) with generated notes; trade replay | The June Edward Jones backfill is explained correctly |
| **B6 Graph and causal** | Layered knowledge graph; structural link extraction; impact edges; causal tests (event study, difference-in-differences, DoWhy); Cytoscape and Sigma views | Saved views work; every impact edge carries a causal label |
| **B7 Forecaster** | Forecaster agent; forecast scoring against baselines; fan charts; thesis board. Fast follow: 3D graph | Forecasts saved and scored; horizons that fail the baseline show as context only |

Every phase builds and tests against Alpaca paper. Live trading is a separate step after B4 and needs gate G4.

## How a phase runs

1. **Bundle.** Write `docs/specs/<phase>-bundle.md` and each spec in it with `/spec`. Request G1 with `/gate`. While waiting, research and prototype on a throwaway branch; nothing merges.
2. **Order.** After approval, order the specs by dependency, then by risk: the riskiest unknowns first.
3. **Build.** For each spec, create a branch `<phase>/<slug>`. For each scenario, run `/tdd`. Independent specs may run in parallel sessions.
4. **Review.** When a spec's scenarios pass, invoke the `reviewer` subagent with the spec path and diff. Fix every blocking finding, then review again.
5. **Merge.** Open a PR per spec, CI green, merge to `main`. Deploy to staging.
6. **Verify.** Check the phase done criteria on staging. Record the evidence in the phase report.
7. **Report.** Write `docs/phases/<phase>-report.md` and publish a summary to the ntfy `pm-build` topic.
8. **Next.** Start the next phase's bundle. Stop only at a gate.

## When things go wrong

| Situation | What to do |
| --- | --- |
| Unclear requirement or design choice | Pick the option most consistent with the constitution and earlier decisions, prefer reversible, `/decide`, continue |
| Need something only Tony can do | `/gate`, park the item, continue with other specs or scenarios |
| Stuck on a failing test | Change approach at most three times, each recorded in the decision log; then park the scenario with a decision record and move on |
| A choice conflicts with an existing ADR | Follow the ADR. If the ADR seems wrong, record a superseding proposal with `/decide` and keep following the ADR until Tony accepts it |
| Bug found after merge | `/postmortem`: failing test first, then fix, then an eval case or runbook entry if relevant |

Never wait idle for an answer. The decision log is how Tony steers after the fact.

## Daily digest

Once a day, publish a digest to ntfy `pm-build` and write it to `docs/phases/digest/<date>.md`:

- Decisions made since the last digest, each in one line with a link
- Gates waiting on Tony
- Specs and scenarios completed, parked or in progress
- CI, eval and staging health
- Claude spend against the caps

## Environments

| Environment | Broker | Data | Purpose |
| --- | --- | --- | --- |
| Local | Mock adapter | Recorded fixtures | Unit and integration tests |
| Fly.io dev | Mock adapter | Recorded fixtures | Branch previews in mock mode; never merged with mocks (L17) |
| Fly.io staging | Alpaca paper | Live feeds | Every merge deploys here; Playwright runs here |
| Fly.io production | Alpaca paper until G4, then live | Live feeds | The real system |

## Testing stack

| Layer | Tools |
| --- | --- |
| Next.js terminal | Vitest for unit tests; Playwright for end-to-end |
| Go services | Standard library `testing` with `go-cmp`; native fuzzing on the risk gate |
| SurrealDB in tests | testcontainers-go and testcontainers-python start the SurrealDB image on demand |
| Python services | pytest; Hypothesis for property tests; VCR.py or respx for recorded API responses |
| Shared | One seeded SurrealDB fixture dataset used by Go, Python and Playwright |
| Agent behaviour | The eval set in CI (`make eval`) |
| Load, later | k6 on the event stream and approvals |

## Definition of done for a scenario

- A test that failed before the change now passes.
- Security and performance acceptance criteria from the spec are tested.
- Telemetry exists for the new path (L20).
- No new secret, mock or unpinned dependency reaches `main`.
- The reviewer has no blocking findings.
