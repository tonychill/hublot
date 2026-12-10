# Agentic portfolio manager: final approach

Dec 10, 2026 · @me

## Bottom line

Build it, but redesign who supplies the edge. The best 2026 research finds LLM trading agents earn market exposure, not stock-picking skill, yet follow written rules very reliably. So the agents should run Tony's thesis, data pipeline and rulebook, not invent trades.

- **Edge comes from Tony:** the travel-and-mobility thesis plus alternative data agents collect and score.
- **Agents do the labour:** research, scoring, bear-case debate, order drafting, journaling.
- **Code enforces the rules:** a deterministic risk gate sits between the agents and the broker. No model can place an order the gate has not passed.
- **Broker:** an account for Tony's nonprofit education foundation at Alpaca, which runs paper and live trading on the same API, once Alpaca confirms it accepts nonprofit foundations. tastytrade and Interactive Brokers corporate accounts are the fallbacks. Robinhood has no corporate accounts, and broker-run autonomy features are individual-only, so the risk gate itself provides the autonomy.
- **Money:** keep the $25K sleeve, live with $10K first, and judge results against a matched benchmark, not raw return.

*Not financial advice. This is a build and governance plan, and the open decisions at the end need Tony's call and, on tax and account type, a CPA.*

## What carries over from earlier work

Two earlier chats set the starting point, and most of their structure still holds.

| Source | What it settled | Status now |
| --- | --- | --- |
| [Portfolio optimization and alpha generation](https://claude.ai/chat/516d52ac-43e9-46d6-8c3b-d4c5a3dea9fb) (June to Aug 2026) | A $25K AI-managed brokerage sleeve, separate from the Edward Jones accounts. Three agent roles: research, risk, debate. Paper trade on Alpaca, then live on Robinhood Agentic Trading. Phase 2 live with $10K, max 5% per position, equities only, human approval for sells over $2K. | Structure kept. Broker choice and phase gates re-checked below. |
| [AI-powered portfolio manager thesis](https://claude.ai/chat/4ebad573-df0d-49d3-b355-2f8a45d13e6d) (Oct 2026) | Thesis: "the travel and mobility stack, read by an operator". Layers: distribution, lodging, aviation, leisure and marine. Edge = operator knowledge plus alternative data (TSA throughput, FAA data, hotel rates, earnings-call language). Main risk = travel is one cyclical bet that also overlaps jouvae's income. | Kept as the core thesis, tightened into an agent rulebook below. |

Still open from October: sleeve size and loss tolerance, time horizon, account type (IRA, taxable, or corporate), and trading style. This doc proposes defaults for each and flags them in Open decisions.

## What has changed since June

Agent access went from one beta to a crowded field. In June, Robinhood was the only big US broker with native agent trading. By November, seven of 14 brokers tested by StockBrokers.com ran their own MCP servers, and they differ most in how hard they stop a bad order.

| Broker | How agent orders reach the market | Controls that matter here | Fit for this build |
| --- | --- | --- | --- |
| [Interactive Brokers](https://www.interactivebrokers.com/en/trading/ai-integrations.php?HomeAiBadge=llc) | Agent drafts, Tony submits, by default. Autonomous Trading (Oct 21) lets the agent trade alone inside a cash-funded AI Partition. | Access per single account. Autonomy only after 10 approved AI trades of $100+ over two weeks. Stocks and equity options, no margin or shorting. Individual non-margin accounts only. | Corporate fallback; Autonomous Trading excludes organizational accounts |
| [Robinhood](https://robinhood.com/us/en/agents/external-agents/) | Agent trades directly in a dedicated agentic account. Now covers equities, options and crypto. | Trade approvals toggle exists but is off by default for MCP agents. No order caps or symbol whitelist. Agent can read every Robinhood account you hold. | Out: no corporate accounts |
| [Alpaca](https://docs.alpaca.markets/us/docs/agentic) | MCP server and CLI; defaults to paper trading. | 65 MCP tools, a CLI for scripts and cron, a backtesting skill. Built for developers. | Best fit: paper, backtests and a live business account |
| [Webull](https://www.stockbrokers.com/guides/ai-agent-brokers) | Hosted server waits for confirmation on each order; local server trades within caps. | Order value caps, share caps, symbol whitelist, read-only mode. | Strong guardrails, weak support |
| [Schwab](https://liquidityfinder.com/news/charles-schwab-launches-mcp-server-to-connect-clients-ai-assistants-to-their-accounts) | MCP server launched Nov 12 in pilot, for account data through Claude. | Read access; trading through it not confirmed. | Not ready for this build |

**Corporate account constraint.** The sleeve sits in a corporate account, which narrows the field. Broker autonomy features are individual-only, so the plan relies on a broker with entity accounts and a full trading API.

| Broker | Corporate account | Route for agent-driven trading |
| --- | --- | --- |
| [Alpaca](https://docs.alpaca.markets/docs/account-plans) | Business trading accounts for US corporations and LLCs. A $30K minimum has applied to the beta; confirm current terms against the $25K sleeve. | Trading API, MCP server and CLI. Paper and live share one API, so phase 1 code runs unchanged in phase 2. |
| [tastytrade](https://tastytrade.com/learn/accounts/account-types/entity-account/) | C-corp and S-corp entity accounts | API access included with every account; official MCP server with dry-run checks and a $50K default order cap |
| [Interactive Brokers](https://www.interactivebrokers.com/en/index.php?f=76662) | Corporate accounts available | Autonomous Trading excludes organizational accounts. Standard API works; confirm whether the AI draft-and-approve integration covers corporate accounts. |
| [Robinhood](https://investingintheweb.com/brokers/robinhood-business-accounts/) | None | Not an option |

Three other changes matter:

- **Claude can run unattended.** Claude Managed Agents gained cron-scheduled runs and credential vaults in June, so research and review jobs no longer need a self-hosted scheduler. The vault keeps broker keys away from the model.
- **Adoption is real.** Robinhood reported nearly 100,000 agentic accounts holding over $100M by Q2. Its own 10-Q warns agents may misread instructions or act unexpectedly.
- **Regulation is still principles, not rules.** FINRA's 2026 oversight report flags agent autonomy, scope creep and hard-to-trace decisions. It recommends narrow access, detailed logs and clear shutdown authority. Those apply to firms, but they are a good template for a personal build.

## What the research says

The 2026 evidence is sobering on stock picking and encouraging on discipline. Studies that control for look-ahead (models remembering the period they trade) find no reliable alpha, while rule-following holds up well.

| Study | Setup | Finding | What it means here |
| --- | --- | --- | --- |
| [LLM Trading Agents Earn Beta, Not Alpha](https://arxiv.org/abs/2611.19530) (Nov 2026) | 91 runs, six models, three US markets (rally, bear, crash), news shown only after publication | No significant alpha. Market and style exposure explained a median 78% of returns. Picks did no better than random stocks in the same sector. One cash rule in the prompt cut stock exposure by 30 points. | Supply the edge yourself. Rules in the prompt work. |
| [What LLM Trading Agents Actually Do in Production](https://arxiv.org/pdf/2609.05663) (Sep 2026) | Two live fleets over six months, thousands of user-funded agents | Neither showed a directional edge. The later fleet lost money and trailed its retail benchmark. The operating layer around the model drove behaviour. | The harness and rules matter more than the model. |
| [From Knowing to Doing](https://arxiv.org/html/2605.28359v1) (2026) | Ten frontier agents, CSI300, names masked vs shown | Returns came from passive market and style exposure, not persistent stock selection. | Leaderboard returns overstate skill. |
| [LiveOption](https://arxiv.org/pdf/2609.33470) (2026) | Agents trading 0DTE, earnings and overlay options | Typical returns negative in every task. Removing portfolio state roughly tripled drawdowns. | Keep options out until much later. |
| [When Agents Trade](https://www.alphaxiv.org/abs/2510.11695v1) | Live multi-market benchmark | Agent framework shaped behaviour more than the model. All agents misjudged one sudden reversal. | Design the framework carefully; expect shared blind spots. |

The August plan leaned on a study showing AI-picked stocks roughly doubling a benchmark. Look-ahead-free work since then does not support that kind of result, so this plan does not count on it.

Practical consequences:

- **Measure alpha, not return.** Every report splits return into market exposure, sector exposure and the remainder, and compares picks to random same-sector picks.
- **Rules go in code and prompt both.** Prompts shape behaviour well; code makes the limits absolute.
- **Run many paper periods.** Two runs of one model differed by 5.2 points on seed alone, so one good month proves nothing.

## Thesis and agent rulebook

The thesis stays "the travel and mobility stack, read by an operator", now written as a rulebook the agents load and the risk gate enforces. Numbers below are proposed defaults; Open decisions lists the ones Tony must confirm.

**Hypothesis.** Operator knowledge of aviation, lodging, distribution and marine, plus alternative data the agents collect, spots demand shifts before generalist analysts. Three sub-theses to test: who captures margin as AI agents book travel; aviation supply bottlenecks favouring aftermarket, maintenance and lessors; and high-end leisure and marine demand.

**Universe (illustrative, not recommendations).** Distribution: Booking, Expedia, Airbnb, Sabre. Lodging: Marriott, Hilton, Hyatt. Aviation: HEICO, TransDigm, GE Aerospace, AerCap. Leisure and marine: Royal Caribbean, Viking, Brunswick, MarineMax. Plus one broad US index ETF as ballast. Agents may not trade anything outside the list; Tony changes the list, never an agent.

**Signals agents track.** TSA throughput, airline capacity filings and FAA data; hotel rate and occupancy trends; cruise and charter pricing; OTA vs direct-channel web traffic and app ranks; earnings-call language scored across the universe; Tony's own field notes from jouvae and the charter market.

| Rule | Default | Enforced by |
| --- | --- | --- |
| Core ballast in VOO (S&P 500) | 40% of sleeve | Risk gate |
| Max single position | 8% of sleeve | Risk gate |
| Max per layer (distribution, lodging, aviation, marine) | 25% of sleeve | Risk gate |
| Minimum cash | 5% | Risk gate |
| Instruments | US stocks and ETFs only. No options, margin, shorting or crypto. | Risk gate and broker account type |
| Order type | Limit orders only, regular hours | Risk gate |
| Trading cadence | Trades go out once a week, never daily (decided Dec 10, 2026); new positions at most 2 per week. Only risk actions (the drawdown halt and the kill switch) act between weekly runs. | Risk gate |
| Holding style | Position trades, weeks to months | Prompt and weekly review |
| Every buy needs | A written thesis link, the signal behind it, a bear case, and an exit condition | Prompt; gate rejects proposals missing fields |
| Drawdown halt | Stop all buying at -15% from peak; Tony restarts | Risk gate |
| Kill switch | One command disconnects agents and cancels open orders | Tony |

**Benchmark.** The sleeve is judged against 40% VOO plus 60% an equal-weighted basket of the whole universe. Beating that basket is the only proof the picks add anything; beating the S&P 500 in a travel boom is not.

**Kill criteria at 12 months.** If the sleeve trails the benchmark by more than 5 points, or picks score no better than random same-layer picks, stop discretionary picking. Fall back to holding the equal-weighted basket on a schedule, which keeps the thesis at near-zero effort.

## Architecture

Four Claude agents run on a schedule and can only propose; a small deterministic service is the one component that can trade.

&#91;embedded content: system architecture · four agents, one risk gate\]

- **Agents:** run as Claude Managed Agents scheduled deployments (or Claude Code routines). Broker MCP servers give them read access for research; they never get an order tool.
- **Risk gate:** a small Go or Python service. It validates each proposal against the rulebook, rejects anything missing a thesis link, bear case or exit, and submits through the broker API.
- **Ledger:** an append-only SurrealDB table of every proposal, decision and fill, so every trade traces back to its reasoning.
- **Weekly review:** a scheduled agent reads the ledger and reports return split into market, sector and remainder, plus any rule breaches.

**Deployment (architectural note, Dec 10, 2026).** Everything except monitoring ships as one Docker image deployed to Fly.io: the Next.js terminal, the Go risk gate and agent runner, the Python causal service, and SurrealDB.

- **Process supervisor:** one container normally runs one program, so a small supervisor (s6-overlay, supervisord, or a short Go launcher) starts each service, restarts any that crash, and stops them cleanly on deploy.
- **Storage:** SurrealDB writes to a Fly volume, with a nightly export to object storage so the ledger and graph survive a lost volume.
- **Secrets:** broker and data keys live in Fly secrets, readable only by the risk gate and data jobs.
- **Fails safe:** if the container goes down, nothing can trade. An outside health check alerts Tony's phone so approvals and halts are never silently missed.
- **Room to split later:** if one service needs its own scaling, Fly can run the same image as separate machines per process without a rebuild.

**Telemetry (Dec 10, 2026).** Monitoring runs on the LGTM stack as a separate Fly.io app, apart from the main container: Loki for logs, Grafana for dashboards and alerts, Tempo for traces and Mimir for metrics. An OpenTelemetry collector at its front receives data over Fly's private network and routes each kind to its store, which keeps its data on its own volume or object storage. Every service emits OpenTelemetry metrics, logs and traces, so one agent run can be followed from trigger to tool calls to the record it wrote.

| Dashboard | What it tracks |
| --- | --- |
| Agent performance | Runs, failures, run time, tokens and cost per agent and per model |
| Tool calls | Calls per tool, errors, slow SurrealDB queries, data-source failures |
| Decision quality | Proposals made, passed or rejected by the risk gate, approved or rejected by Tony, and why |
| Learning loop | Shadow verdict counts, forecast hit rate by horizon, event-scoring precision and dismiss rate |
| System health | Uptime of each process, restarts by the supervisor, volume space, backup success |

- Grafana alerts cover slow or failing agents, cost spikes, and a stale event feed.
- Because Grafana runs separately, it keeps working when the main container fails, so it also serves as the outside health check: if the main container stops answering or sending data, Grafana alerts Tony's phone. The two also cannot compete for memory.

**Phone alerts with ntfy (decided Dec 10, 2026).** All phone alerts go through ntfy, self-hosted as a small Fly.io app beside the monitoring stack so alert content stays private. Access needs a token; anonymous publishing and reading are off.

| Topic | What goes there | Priority |
| --- | --- | --- |
| pm-approvals | Orders waiting for approval | High; tapping opens the approval screen |
| pm-critical | Drawdown halt, main container down, broker or Claude outage | Highest, so it breaks through Do Not Disturb where the phone allows |
| pm-info | High-impact event on a holding, cost warnings, failed jobs | Low |

**Setup.**

1. Deploy ntfy on Fly.io, create a user and an access token, and subscribe to the three topics in the ntfy phone app.
2. In Grafana Alerting, add one webhook contact point per topic, pointing at the topic URL with ntfy's Grafana message template and the token as the authorization header.
3. Label every Grafana alert rule with a severity, and use notification policies to route critical to pm-critical and the rest to pm-info.
4. The risk gate publishes to pm-approvals directly, with a link that opens the order in the terminal.
5. Use each contact point's test button to confirm the phone buzzes.

Approving never happens inside the notification. The tap only opens the terminal, where Tony confirms with two-factor, so a stray lock-screen tap cannot place an order.

**Python service and libraries (Dec 10, 2026).** Python runs the causal, forecasting and analytics tools; Go runs the risk gate and agent runner. The Python service exposes its tools to the agents and never holds broker credentials.

| Job | Libraries |
| --- | --- |
| Service and types | FastAPI, Pydantic |
| Tables and maths | Polars or pandas, NumPy, SciPy |
| Causal analysis | DoWhy for causal graphs and refutation tests; EconML for effect sizes |
| Statistics | statsmodels for event studies, regressions and Granger causality tests |
| Forecasting | StatsForecast for baseline models; MAPIE for prediction intervals behind the fan charts |
| Graph analysis | NetworkX for paths, centrality and exposure, on data read from SurrealDB with its Python SDK |
| Data feeds | alpaca-py for prices and news, edgartools for SEC filings, fredapi for macro data |
| Backtesting | vectorbt for quick replays, or a small custom replay on the point-in-time data |
| Telemetry | OpenTelemetry Python SDK, reporting to the LGTM stack |

Dependencies are pinned in a lockfile so the evaluation set and backtests stay reproducible.

**Authentication and access (added Dec 10, 2026).**

| Layer | Approach |
| --- | --- |
| Network | The terminal, Grafana and SurrealDB sit behind Tailscale and are not reachable from the public internet. Tony's phone and laptop run the Tailscale app. |
| Login | Passkeys (Face ID or Touch ID) through Better Auth in Next.js, with a hardware security key as backup. No passwords. |
| Step-up | Every trade approval, risk-limit proposal and kill-switch reset asks for a fresh passkey check, even within a live session. |
| Roles | Tony: full access. Backup person: kill switch only; their ntfy link opens just that screen. Agents: no login to the terminal at all. |
| Service to service | Next.js, the agent runner, the Python service and the risk gate talk over Fly's private network. Each has its own least-privilege SurrealDB user; only the risk gate holds broker keys. |
| Sessions | Short sessions, every login and approval written to the audit log, and a pm-critical alert on any new device. |

If ntfy also sits behind Tailscale, iPhone push needs ntfy's upstream relay setting; confirm during B0 setup.

## Shadow portfolios and the learning loop

Every real decision forks a shadow: what the sleeve would hold if that decision had not been made. Shadows are repriced nightly by code, and the weekly review explains the gap between actual and each shadow, trade by trade.

| Shadow book | What it holds | Question it answers |
| --- | --- | --- |
| Stayed the course | The portfolio as it stood before each trade, left untouched | Did changing direction help or hurt? |
| Benchmark | 40% VOO plus 60% equal-weighted universe | Did the picks beat simply owning the thesis? |
| Rules only | What the code rules alone would trade, with no agent judgement | Is agent judgement adding anything over the rules? |
| Rejected ideas | Proposals the gate or Tony turned down, tracked as if filled | Are the rejections and overrides good calls? |
| Alternative models | The same pipeline run on a different model or prompt, paper only | Would another setup have done better? |

**Edward Jones shadow (added Dec 10, 2026).** A sixth shadow book answers the question that justifies the whole project: is this beating leaving the money at Edward Jones?

- **Starting point:** the Edward Jones holdings at the moment funds move to the corporate account, tracked forward as if they had stayed.
- **Fees:** the Edward Jones advisory fee, taken from Tony's statements, is deducted from the shadow so the comparison is net of costs on both sides.
- **History:** Tony's full Edward Jones trading history is imported into SurrealDB as a baseline for how their picks performed, and doubles as test data for the June backfill exercise.
- **The three bars:** every review shows the sleeve against VOO, the travel universe basket and the Edward Jones shadow.

**Decision record.** When a trade is proposed, the ledger freezes a snapshot: the holdings, the signals, the thesis link, the bear case, the confidence, the expected outcome, and the exit condition. That record is what the delta gets compared against later.

**Explaining the delta.** For each closed trade or month, the gap between actual and a shadow is split into parts, then matched to the reasons in the decision record.

- **Market and sector moves:** the part both books would have felt anyway.
- **Selection:** the stock chosen versus the one held or skipped.
- **Timing and sizing:** when, and how much.
- **Costs and overrides:** trading costs, and changes Tony made by hand.

Each trade then gets one of four verdicts: right reason and good result, right reason but bad luck, wrong reason but lucky, or wrong reason and bad result. Only repeated wrong-reason verdicts change the rulebook, and Tony approves every change. One losing trade never rewrites a rule.

**First exercise.** Backfill the June Edward Jones trades: the original holdings as the stayed-the-course shadow, the AI-suggested trades as actual, and the 30-day gap explained the same way. It tests the method on real history before the build starts.

## Knowledge graph

A graph of companies, events and the links between them gives the agents context: when something happens, what else is exposed and how similar links reacted before. It informs research and risk checks; a weight in the graph never triggers a trade on its own.

| Part | What goes in it | Example for this thesis |
| --- | --- | --- |
| Entity nodes | Companies, people, assets, places | Airlines, lessors, engine makers, hotel brands, OTAs, cruise lines, key executives, hub airports, Caribbean islands |
| Structural edges | Links that can be checked in filings and contracts: supplies, customer of, competes with, leases to, operates at, leads | An engine maker supplies an aircraft type that several airlines and lessors depend on |
| Event nodes | Dated things that happen | Earnings, CEO departures, groundings, hurricanes, fuel spikes, route launches, rule changes |
| Impact edges | Event to company, with measured properties | Abnormal return at 1, 5 and 20 days versus the market and sector, the number of similar past events, and a confidence score |

**How the agents use it.**

- **Research:** "A hurricane is forecast for the USVI; which holdings and watchlist names are exposed, and how did similar names move after past storms?"
- **Bear case:** checks contagion paths the buy idea ignores, such as a shared supplier or a common hub airport.
- **Risk gate:** counts hidden concentration. Two positions that depend on the same supplier count together toward the layer cap.
- **Shadow reviews:** a trade's verdict updates the confidence on the edges its reasoning relied on.

**Guardrails.**

- Impact is measured as abnormal return, net of market and sector moves, so a broad sell-off is not credited to one event.
- One event is one data point. Weights with few comparable events stay at low confidence, and agents must say so when they cite them.
- Structural edges come from verifiable sources; impact edges are always labelled as historical correlation, not cause.

**Build.** Use a graph database from day one, because seeing the graph is part of how Tony learns and decides. SurrealDB is the single database engine (decided Dec 10, 2026): it holds the graph, the event stream, the ledger and the shadow books in one place, has a Go SDK, and its live queries can push new events straight to the terminal. Neo4j's more mature visual tools are given up, so the graph views are built into the terminal app with Cytoscape.js and Sigma.js. Surrealist, SurrealDB's own interface, also has a graph view for ad hoc exploration. A Go or Python job extracts structural links from SEC filings and earnings calls, a nightly job computes impact edges from price data, and agents query the graph through a small read-only tool.

**Saved views for Tony.**

- **Event blast radius:** pick an event and see every company it touched, with links sized by impact and faded by low confidence.
- **Portfolio exposure map:** current holdings and the suppliers, hubs and regions they share, so hidden concentration shows at a glance.
- **Trade reasoning trace:** a trade, the signals and links its reasoning cited, and its outcome and verdict from the shadow review.
- **Verdict overlay:** links coloured by how often reasoning that relied on them turned out right.

## Layered graph

Each node sits on one layer, defined by what it is, and edges run within a layer or across layers. Network science calls this a multilayer network. It is used here for exposure and risk first; any trading edge from it has to prove itself in the shadow books.

| Layer | Nodes | Example cross-layer link |
| --- | --- | --- |
| 1 Markets | Stocks, sectors, indexes | An airline stock depends on a hub airport (to layer 2) |
| 2 Operations | Airports, routes, fleets, suppliers, ports, marinas | A hub airport sits in a hurricane zone (to layer 4) |
| 3 Macro | Fuel prices, interest rates, the dollar, consumer spending | Jet fuel price drives airline costs (to layer 1) |
| 4 Geography and weather | Islands, regions, seasons, storms | A storm closes ports a cruise line uses (to layer 2) |
| 5 People and events | Executives, regulators, rules, news events | A CEO departure hits a company (to layer 1) |

**What the layers make easy.**

- **Cross-layer exposure:** "Which holdings are within two hops of a shock in the weather layer?" A storm reaches an airport, then the airlines and hotels that rely on it.
- **Hidden concentration:** the risk gate counts two positions together when they share a cross-layer path to the same node, such as one hub or one fuel exposure.
- **One angle at a time:** in the visual views, each layer has its own colour and can be switched on or off.

**What the research says.**

| Work | Approach | Relevance |
| --- | --- | --- |
| [Kohan Sefidi, 2025](https://arxiv.org/abs/2505.11019) | Multilayer market network: Granger causality within layers, Random Forest across layers, LSTM to forecast crises | Reports better crisis prediction than traditional models; supports using layers for risk |
| [Systemic Risk Radar, Dec 2025](https://arxiv.org/abs/2512.17185) | Multi-layer graph tested on the Dot-com, 2008 and COVID crashes | Network structure gave useful early warnings, though only the correlation layer was tested |
| [OmniGNN](https://arxiv.org/abs/2510.10775) and [news-company-industry graphs](https://arxiv.org/abs/2512.08567) | Heterogeneous graphs mixing stocks, industries, regulators and news, read by graph neural networks | Closest to this design; used for prediction, with mixed evidence |

Two cautions follow. Most published multilayer work builds layers from price correlations, while this graph builds them from meaning, which is easier to explain but less tested. And the proven value is in contagion and crisis risk, not in finding winners.

**Design rules.**

- Keep to five to seven layers, each with a written definition of what belongs in it.
- A node's layer is what it is; what it measures (prices, rates, counts) goes in properties, not new layers.
- Thousands of dimensions belong in embeddings and machine learning, not in a graph meant to be looked at.
- In SurrealDB each node carries a layer field, so every query and view can filter by layer.

## Causal analysis

Causal methods decide which graph links get called causes. An impact edge starts as a correlation and is upgraded only after it passes causal tests; the label is what agents and Tony see.

| Method | Used for | Caution |
| --- | --- | --- |
| Event study (abnormal returns) | Measuring each event's effect on each company | Reliable for short windows with unpredictable event timing; long windows and volatile periods give unreliable estimates. |
| Comparison groups (difference-in-differences) | Exposed vs unexposed companies, such as airlines at a closed hub vs airlines elsewhere | Needs a fair comparison group; the graph helps pick it. |
| [DoWhy](https://github.com/py-why/dowhy) causal models | Writing down assumed causes as a causal graph, estimating the effect, then trying to refute it | Refutation tests are the point; an estimate that fails them stays labelled correlation. |

**Where it plugs in.**

- **Graph edges:** each impact edge carries a label of correlation, tested, or refuted, plus its effect size and confidence.
- **Agent hypotheses:** research agents may propose a cause ("fuel spikes hurt lessors through airline defaults"); a nightly Python job tests it and writes the result back. Agents never mark their own hypothesis as causal.
- **Shadow reviews:** the stayed-the-course shadow is the counterfactual for each trade, and the same tests check whether the explanation for a delta holds up.

## Records and notes

Machine records and Tony's notes both live in SurrealDB, so there is nothing to sync. Notes are written and read in the terminal (Obsidian dropped Dec 10, 2026).

| Store | Holds | Why there |
| --- | --- | --- |
| SurrealDB tables | News, prices, signals, proposals, fills, shadow values, review numbers | Queried by code every night; must be exact and complete |
| SurrealDB graph | Companies, events and their links, on layers | Path queries and the terminal's graph views |
| Notes (Markdown, in the terminal) | Trade theses, weekly reviews, trade post-mortems, event and company notes, Tony's field notes | Written, linked and annotated by Tony in the app; notes link to companies, events and trades |

**How notes work.**

- The system writes a note for every trade, weekly review and major event, with numbers pulled from SurrealDB and links to the companies, events and trades it covers.
- Each generated note has a section the system never overwrites, for Tony's own comments.
- Tony's field notes are read by the research agents as a signal source, since they carry the operator knowledge that is the edge.
- Numbers in notes are copies; SurrealDB stays the source of truth. Every edit is versioned, so nothing is lost.

**Notes panel.** Markdown editing, links to companies, events and trades, backlinks, full-text search and quick capture. Notes also appear as nodes in the graph view, so an idea sits next to the data it refers to. The editor is Tiptap (decided Dec 10, 2026): its open-source editor is free, its mentions extension powers the links and backlinks, and notes save as Markdown in SurrealDB. Tiptap's paid cloud features are not needed.

## Forecaster

An analyst agent projects where each thesis, holding and key signal is heading over several horizons, with confidence that decays the further out it looks. It runs when a thesis changes and on the weekly review, and it informs decisions without ever placing a trade.

**What it draws on.** The layered graph, links that passed causal tests, the event history, live thesis signals (TSA throughput, hotel rates, charter pricing), and the lessons from shadow reviews. Every projection cites the drivers behind it and states what would change it.

| Horizon | Output | Confidence |
| --- | --- | --- |
| 2 weeks | Central estimate with a narrow range | Highest |
| 3 months | Central estimate with a wider range | Moderate |
| 12 months | Central estimate with a wide range | Low |
| 2 years | Bull, base and bear scenarios with rough odds, no point forecast | Scenario only |

**Confidence decay, measured not guessed.**

- Every forecast is saved with its range and scored when its horizon arrives: did outcomes land inside the stated ranges as often as claimed.
- That record sets the real decay curve for each horizon. Until there is enough history, ranges start wide.
- Each horizon is compared with a simple baseline, such as "no change" or the market's average return. A horizon where the forecaster cannot beat the baseline is shown as context only.

**Guardrails.**

- Forecasts feed thesis reviews, the bear case and the kill-criteria check. They never trigger an order, and the risk gate ignores them.
- Forecasting the drivers (travel demand, fuel, capacity) comes before forecasting prices, since drivers are where the operator edge is.
- In the terminal, forecasts show as fan charts: a central line with a shaded band that widens with the horizon, plus the forecaster's track record at that horizon.

## The terminal

A Next.js app on SurrealDB that works like a small, personal Bloomberg terminal. The ideas below come from how professional terminals are designed and what traders and portfolio managers say they want.

**What the research says.**

- **Hide complexity, keep it consistent.** Bloomberg's design team describes its job as concealing complexity across thousands of functions, and its users punish even small layout changes. Most users touch only a small share of the functions.
- **Keyboard first.** Power users want to drive everything from the keyboard; Bloomberg's command line and Hudson River Trading's tailored controls both exist to make frequent actions fast.
- **Dense but calm.** Dark mode by default, high contrast, canvas or WebGL for streaming data, and throttled updates so the screen never stutters.
- **Portfolio-aware news.** Traders drown in headlines. Useful feeds score each story for relevance to holdings, group duplicate coverage into one cluster, and attach a source excerpt to every AI summary.
- **See the impact before you click.** Portfolio managers want exposure changes shown before an order goes out, and attribution that explains where returns came from.
- **Journal decision quality, not just results.** Trading journal makers stress rule adherence, emotional notes, and replaying the market as it looked at the moment of decision.

&#91;embedded content: default market-hours layout · every panel follows one focus\]

**Panels.**

| Panel | What it shows | Why |
| --- | --- | --- |
| Approvals queue | Each order that passed the risk gate: thesis, bear case, rule checks, graph paths, exposure before and after | The one decision Tony makes in phase 2; Y approves, N rejects and asks for a reason |
| Event stream | Live events with an impact score, the holdings they touch through the graph, a causal label, and the source quote; duplicates grouped | Portfolio-aware news instead of a firehose; dismissals teach the scorer |
| Positions and exposure | Holdings, P&L, each layer's share against its cap, shared-path concentration, drawdown against the -15% halt | Risk at a glance |
| Graph | Cytoscape.js or Sigma.js, chosen by a toggle over one shared graph format; layers switch on and off; 3D view as a fast follow | Seeing connections is how Tony learns |
| Shadow vs actual | Actual against the five shadow books, the delta split into causes, and each trade's verdict | The learning loop on one screen |
| Thesis board | Each sub-thesis with its live signals (TSA throughput, hotel rates, charter pricing) and progress against the kill criteria | Keeps the operator edge in view |
| Trade replay | The screen as it looked when a decision was made, rebuilt from the decision record | Review without hindsight |
| Agent activity | What each agent ran, when, what it read, and what it cost | Trust and debugging |

**Calendar panel (added Dec 10, 2026).** A week view by default, colour-coded by kind, where clicking an event makes every panel focus on it.

| Kind | Examples |
| --- | --- |
| Market events | Earnings dates for holdings and watchlist, Fed meetings, CPI and jobs reports, holidays and half-days |
| Travel signals | TSA releases, airline traffic reports, hurricane season, peak travel periods |
| System events | The weekly trade run and review, forecast check dates, restore drills, build phase milestones |
| Trade timing | Settlement dates, and the 30-day wash-sale window after each loss sale |

A few days before an earnings date on a holding, the event stream flags it so the weekly run is not surprised.

**Ideas worth building in.**

- **One focus links everything.** Picking a ticker or event anywhere makes every panel follow it.
- **Command bar with mnemonics.** Short codes open functions, such as EV for events, AP for approvals, SH for shadows and GR for the graph, plus a plain-language ask box that queries the agents with the open panels as context.
- **Three alert tiers.** Interrupt by phone only for approvals, a halt, or a high-impact event on a holding. Notify in the app for the rest. Everything else waits for a morning digest. Precision and dismiss rate are tracked so interrupts stay rare.
- **Workspace presets.** Morning (overnight events, digest, approvals), market hours (the layout above), weekly review (shadows, attribution, verdicts, proposed rule changes), and research (graph, thesis board, notes).
- **Quick capture.** One hotkey saves a field note to the notes panel, where the research agents pick it up.
- **Kill switch always visible.** It cancels open orders, then revokes access, from any screen.

**Build order.** Approvals queue, positions and the event stream come first, because phase 2 cannot run without them. The shadow panel and graph follow by the end of paper trading; replay, the thesis board and the 3D graph come after. SurrealDB live queries feed the stream and approvals in real time.

## Data sources and costs

Most of what this system needs is free. Because it trades weekly and holds for weeks or months, it does not need tick-level real-time data, so the paid list stays short. Prices are list prices checked Dec 10, 2026; confirm on each vendor's page before subscribing.

| Source | What it gives | Price | Notes |
| --- | --- | --- | --- |
| [Alpaca market data](https://docs.alpaca.markets/docs/account-plans) | Prices for stocks and options, streaming and history | Basic free; Algo Trader Plus $99/mo | Basic streams only the IEX exchange, about 3% of US volume, for 30 symbols. Plus covers all US exchanges and options. |
| [Alpaca News API](https://alpaca.markets/docs/news-api) (Benzinga) | Real-time and historical company news | Included with Alpaca data | 600 to 900 headlines a day; rate limits follow the data plan |
| [Financial Modeling Prep](https://edgrapi.com/blog/financial-modeling-prep-api-pricing) | Fundamentals, earnings calendars, earnings call transcripts | Free; $19, $49 or $99/mo billed annually ($29, $69, $139 monthly) | Transcripts only on Ultimate, the $99 tier |
| [Massive, formerly Polygon.io](https://massive.com/compare/massive-vs-alpaca) | Deep price history, flat files, news | Free; $29, $79, $199/mo per asset class | Real-time only at $199. Individual plans are personal use; business plans start around $1,599/mo. |
| [Finnhub](https://alltradingtools.com/tools/finnhub/) | News, fundamentals, estimates, alternative data | Free 60 calls/min; $49.99 to $199.99/mo; fundamentals $50 to $200/mo per market | Paid plans billed quarterly or yearly; labelled personal use |
| [X API](https://www.blotato.com/blog/twitter-api-pricing) | Posts for sentiment | Pay per use: $0.005 per post read | No subscriptions; 1,000 reads a day is about $150/mo |
| [Reddit Data API](https://data365.co/blog/reddit-api-pricing) | Subreddit posts | Free for approved non-commercial use; commercial by contract | New free requests closed Oct 31, 2026, and public access ends March 2027. A corporate trading system likely counts as commercial. |
| SEC EDGAR, FRED, EIA, TSA, BTS, FAA, NOAA and National Hurricane Center | Filings, macro data, jet fuel, passenger counts, airline data, weather | Free | Public government data |
| [STR/CoStar hotel data](https://www.costar.com/products/benchmark/resources/faqs) | Hotel occupancy and rates | Quote only | Built for hotels that contribute data; use hotel companies' reported results instead |

**Licensing for a corporate account.** Several self-serve plans are licensed for personal or non-professional use. Exchanges often classify a company's data subscription as professional, which can cost more. Confirm with Alpaca how the corporate account is classified before paying for data.

**Suggested budget.**

| Stage | Sources | Monthly cost |
| --- | --- | --- |
| Paper trading | Alpaca Basic and News, FMP free, all government sources | $0 |
| Live trading | Alpaca Algo Trader Plus, FMP Ultimate for transcripts, a small X budget | About $200 to $250 |
| Later, only if the shadow books show the need | Massive for deep history, Finnhub for alternative data | Up to $200 to $400 more |

Claude API usage for the agents is a separate cost, not included here.

## Risk controls and kill switches

The rulebook limits market risk; these controls limit the ways the system itself can fail.

| Risk | Control |
| --- | --- |
| A model places an order the rules forbid | Agents never hold an order tool. They write proposals; only the risk gate holds broker credentials and submits. |
| Confident wrong reasoning | Debate agent must argue the bear case on every buy; Tony approves every order in phase 2. |
| Prompt injection from news, filings or web pages | Research agents read untrusted text but cannot trade; the gate checks proposals against rules, not against the agent's explanation. |
| Leaked broker keys | Keys live only in the credential vault or the gate's secret store, never in prompts or the repo. |
| Agent sees more than it should | One corporate account used only for this sleeve. Agents get read-only data access; only the risk gate holds trading credentials. |
| Orders left working after shutdown | Kill switch cancels open orders first, then revokes access. Some brokers leave pending orders working when access is revoked. |
| Correlation with jouvae income | A Caribbean tourism downturn hits both. Keep the 40% ballast and the -15% halt; never add to the sleeve from jouvae cash during a travel slump. |
| Silent drift | Every proposal, approval, rejection and fill goes to an append-only ledger; a weekly review report compares behaviour with the rulebook. |

**Further safeguards (added Dec 10, 2026).**

| Gap | What closes it |
| --- | --- |
| Prompt injection | All outside text (news, filings, posts, web pages) is passed to agents marked as data, never as instructions. Agents that read it have no write tools beyond their own notes, and the risk gate checks every proposal regardless of its reasoning. |
| Hindsight in tests | Every record is stored point-in-time, as it was known on that date and minute. Backtests, trade replay and shadow books read only what was known then. A historical replay runs before paper trading starts. |
| Silent regressions | A fixed evaluation set of past events and decisions is re-run on every prompt or model change; a change that scores worse does not ship. |
| Terminal security | Two-factor login, a fresh confirmation for each approval, and an append-only audit log that no one, including Tony, can edit. |
| Runaway AI costs | Daily and monthly Claude spending caps. Near a cap, routine jobs move to a cheaper model; at the cap, agents pause and Tony is alerted. |
| Outages mid-day | If Alpaca, a key data feed or Claude goes down, nothing new trades, open orders are listed for review, and trading resumes only after Tony confirms. |
| Corporate books | The ledger tracks tax lots and cost basis per trade and exports a year-end file for the CPA. |

**Second review (Dec 10, 2026).**

| Gap | What closes it |
| --- | --- |
| Notes ownership | Notes live in SurrealDB and the terminal, with no sync step. The system only ever writes the sections it owns, so Tony's comment section always wins. |
| Account trading rules | The risk gate knows the account type. Cash account: no buying with unsettled funds (T+1), to avoid good-faith violations. The account is cash (decided Dec 10, 2026), so margin day-trade limits do not apply, and weekly trading keeps settlement conflicts rare. Wash sales are flagged before a loss sale is repurchased within 30 days; the CPA confirms treatment for the corporation. |
| Corporate actions and market calendar | Splits, dividends, ticker changes, holidays and half-days are ingested daily and applied to the ledger, shadow books and backtests, so none of them drift. |
| Flattering paper results | Paper fills are adjusted for slippage and fees before they count toward the go-live checklist. |
| An exact benchmark | The benchmark's index sleeve is VOO, and the universe basket is rebuilt from the approved ticker list. |
| Untested backups | A monthly restore drill loads the latest SurrealDB backup into a scratch environment and checks the ledger totals match. |
| Which version made a decision | Every decision record stores the agent, prompt version and model version, so shadow reviews and evals tie results to the right version. |

**Third review (Dec 10, 2026).**

| Gap | What closes it |
| --- | --- |
| Corporate structure | The account belongs to a nonprofit foundation; see Foundation compliance. Investment Company Act section 3(c)(10) excludes charitable organizations, which likely resolves this; the attorney confirms. |
| Tony unavailable | Pending orders expire at the end of the weekly run if not approved, and the system holds. A named backup person can trigger the kill switch but cannot approve trades. |
| Model updates and retirements | Model versions are pinned. Switching models is treated like a prompt change: it ships only after passing the eval set. |
| Key rotation | Broker, Claude and data-feed keys rotate on a schedule. If a key stops working, the system halts cleanly and alerts pm-critical. |
| Data retention | Raw news, prices and agent logs follow a retention schedule so SurrealDB and the LGTM stack do not grow unchecked. Trade records, decision logs and audit logs are kept as long as tax and corporate rules require. |

## Rollout plan

Real money goes in around week 12 at the earliest, and only $10K with every order approved. Each phase ends at a gate with pass criteria; failing a gate means fixing rules and repeating the phase, not moving on.

&#91;embedded content: rollout · four phases, four gates\]

In phase 2 the risk gate holds each order that passes the rules and sends it to Tony's phone for a yes or no before submitting. Phase 3 switches that approval step off for orders inside the limits; anything outside them still waits for Tony.

## Foundation compliance: law and regulation

The account belongs to Tony's nonprofit foundation, which runs technology and business education for young adults, kids and adolescents. Trading returns help pay for its programs. Work starts from the actual statutes and regulations below; the CPA and a nonprofit attorney then review and verify each item. Nothing here is legal or tax advice.

**Start from the source.** Before the CPA and attorney meetings, the full text of every source below is saved into the app's notes as a regulation library, each with its link and retrieval date. Agents and Tony cite those texts, and any rule the system enforces points back to its source.

| Topic | Primary source | What it means for this system |
| --- | --- | --- |
| Private foundation or public charity | IRC 509(a) | Decides which rules below apply; public charities avoid most of the private foundation taxes. Tony believes it is a private foundation; the IRS determination letter, or filing Form 990-PF rather than Form 990, confirms it. This plan assumes private foundation rules. |
| Jeopardizing investments | [IRC 4944](https://uscode.house.gov/us/usc/t26/s4944), Treas. Reg. 53.4944-1, [IRS guidance](https://www.irs.gov/charities-non-profits/private-foundations/private-foundation-jeopardizing-investments-defined) | Managers must show ordinary business care and prudence; the IRS looks closely at margin trading and commodity futures. A jeopardizing investment triggers a 10% tax on the foundation, and managers can be personally liable. The board-approved investment policy, small sleeve, cash-only account, risk gate and audit log are the record of prudence. |
| Self-dealing | [IRC 4941](https://uscode.house.gov/us/usc/t26/s4941), Treas. Reg. 53.4941(d)-2 and -3 | Tony and jouvae are likely disqualified persons. Providing goods, services or facilities between them and the foundation is self-dealing unless provided free and used for exempt purposes. Tony and jouvae can build and run the system at no charge; any payment or reimbursement to them needs the attorney's sign-off first. Vendors (Fly.io, Anthropic, data feeds) bill the foundation directly. |
| Tax on investment income | [IRC 4940](https://uscode.house.gov/us/usc/119-136/t26/s4940/) | 1.39% of net investment income, including capital gains, unchanged by the 2025 tax law. The ledger exports what Form 990-PF needs. |
| Minimum payout | IRC 4942 | A non-operating private foundation distributes about 5% of its average investment assets each year. Returns are meant to help fund this. |
| Unrelated business income | IRC 511 to 514 | Income from borrowed money can be taxable. The cash account means no borrowing. |
| Investment Company Act | [15 U.S.C. 80a-3(c)(10)](https://www.govinfo.gov/link/uscode/15/80a-3) | Charitable organizations under 501(c)(3) are excluded from being treated as investment companies, which likely resolves the earlier structure concern. The attorney confirms. |
| State prudent investing law | UPMIFA as adopted in the foundation's state; Florida's is [Fla. Stat. 617.2104](https://codes.findlaw.com/fl/title-xxxvi-business-organizations/fl-st-sect-617-2104/) | Invest in good faith with the care of an ordinarily prudent person, verify the facts, and judge the portfolio as a whole. |
| Broker eligibility | [Alpaca account eligibility](https://alpaca.markets/learn/account-eligibility/) | Alpaca's business accounts list corporations, LLCs and partnerships; whether it accepts a nonprofit foundation must be confirmed. tastytrade and Interactive Brokers are the fallbacks. |

**Built into the system.** The risk gate already blocks margin, short selling, options and futures. The ledger keeps the records the IRS and the board need: every decision, its reasoning, approvals, and year-end figures for Form 990-PF.

## Building it: autonomous SDLC

Claude builds the system on its own, with as few human checks as possible. Specs are grouped into build phases, and each phase runs until it is done. Work stops for Tony only where this project's constitution says a human is required.

**The constitution.** A short file at the repo root that every build session loads first. It holds the hard rules (agents never touch the broker, outside text is data, versions are pinned, mocks never reach main, no AI attribution in the repo) and the closed list of human gates below. Anything not on that list, Claude decides.

**Human gates (the only stops).**

| Gate | Why a human |
| --- | --- |
| Approve the constitution and each phase's spec bundle once, before the phase starts | Sets what "done" means; after that the phase runs without stops |
| Create accounts, enter credentials, start paid subscriptions (Alpaca corporate account, Fly.io, data plans) | Legal identity and spending money |
| Any change to risk limits, the rulebook or the universe | These define the money at risk; agents can propose but not edit |
| Paper to live, adding funds, and switching on autonomy inside limits | Real money; matches rollout phases 2 and 3 |
| Irreversible production actions, such as deleting the ledger, graph or a volume | Cannot be undone |

**When Claude is unsure.** It never sits idle waiting for an answer. It picks the option most consistent with the constitution and existing decisions, records the choice and its reasoning in a decision log, keeps the choice reversible where it can, and moves on. Tony reviews the decision log in a daily digest and can overturn anything after the fact.

**Build phases.**

| Phase | Specs in it | Done when |
| --- | --- | --- |
| B0 Foundation | Repo, constitution, CI, SurrealDB schema, append-only ledger, point-in-time storage, Docker image with supervisor, Fly.io dev and staging, LGTM monitoring app, ntfy | Deploys cleanly; telemetry and alerts arrive |
| B1 Safety core | Risk gate, kill switch, Alpaca paper adapter, approvals API, audit log, outage handling | Every limit, halt and outage path has a passing test, including adversarial ones |
| B2 Data | Ingestion from Alpaca, EDGAR, FRED, EIA, TSA, NOAA and FMP; event store; duplicate grouping | Feeds run on schedule; point-in-time replay returns only what was known |
| B3 Agents | Agent runner on the Claude Agent SDK, MCP tools, research, scoring, bear-case and portfolio agents, eval set, cost caps | Eval scores meet the bar; caps enforced |
| B4 Terminal v1 | Approvals queue, positions and exposure, event stream, command bar, kill switch, two-factor, phone app install | Full loop works end to end on Alpaca paper |
| B5 Learning loop | Shadow books, delta attribution, verdicts, notes panel, trade replay | June Edward Jones backfill explained correctly |
| B6 Graph and causal | Layered graph, Cytoscape and Sigma views, causal tests, impact edges | Saved views work; edges carry causal labels |
| B7 Forecaster | Forecaster, fan charts, thesis board; 3D graph as fast follow | Forecasts saved and scored against baselines |

**How each phase runs.**

- Per scenario: write the failing test, make it pass, then review and refactor. The risk gate is held to the strictest standard.
- A separate reviewer session that did not write the code checks each spec against the constitution and its acceptance criteria, so the work is not grading itself.
- Code moves from the Fly.io dev environment in mock mode, to staging on Alpaca paper, then to production, still on paper.
- The eval set runs in CI; a prompt or model change that lowers scores does not merge.
- When a phase finishes, Claude posts a summary to an ntfy build topic and starts the next phase, unless the next one has a gate.
- Bugs found later become new tests; incidents become postmortems, runbook entries and eval cases.

**Testing stack (decided Dec 10, 2026).**

| Layer | Tools | Notes |
| --- | --- | --- |
| Next.js terminal | Vitest for unit tests, Playwright for end-to-end | Playwright drives the full approval flow against staging on Alpaca paper |
| Go services | Standard library testing plus go-cmp; Go's built-in fuzzing | No assertion framework, so tests stay plain and auditable. Fuzzing runs on the risk gate so malformed or hostile orders cannot slip through. |
| SurrealDB in tests | testcontainers-go and testcontainers-python start the SurrealDB image on demand | The Go services ship without containers; only tests spin one up |
| Python service | pytest; Hypothesis for property tests; recorded API responses (VCR.py or respx) | Causal and forecast code is checked on synthetic data with a known true effect; tests never call live feeds |
| Shared | One seeded SurrealDB fixture dataset used by Go, Python and Playwright | Every layer tests against the same world |
| Agent behaviour | The eval set, run in CI | A prompt or model change that lowers scores does not merge |
| Load, later | k6 on the event stream and approvals | Added once the terminal is live |

## Open decisions

The sleeve will sit in a corporate account, decided Dec 10, 2026. That puts the live account at a broker with business accounts and a full API, and makes the risk gate, not a broker feature, the source of autonomy.

- [ ] **Foundation account setup:** the foundation opens the account; a board resolution and a written investment policy authorize it and the automated trading; confirm the broker accepts nonprofit foundations.
- [ ] **Sleeve size and loss tolerance:** keep $25K with $10K live first, and confirm Tony could lose the whole $25K without changing plans.
- [ ] **Live broker:** Alpaca business account if its minimum fits the sleeve; otherwise a tastytrade or IBKR corporate account.
- [ ] **Rule defaults:** confirm 40% ballast, 8% position cap, 25% layer cap, -15% halt, weekly cadence.
- [ ] **Universe:** approve the starting ticker list per layer.
- [ ] **Data budget:** which paid feeds, if any, beyond free sources such as TSA, FAA and SEC filings.
- [ ] **Build language:** Go or Python for the risk gate and ledger.

* [ ] **Benchmark ETF, VOO (decided Dec 10, 2026):** the S&P 500 fund holds the 40% core and sets the market bar; the equal-weighted universe basket is the travel-thesis bar.
* [ ] **Cash account (decided Dec 10, 2026):** no borrowing and no short selling, so losses cannot exceed what is in the account; the risk gate enforces settlement before reusing sale proceeds.

- [ ] **Edward Jones history:** Tony exports the full trading history and fee schedule from Edward Jones for import.

* [ ] **Backup person:** name who can trigger the kill switch when Tony is unavailable.
* [ ] **Foundation compliance review:** CPA and nonprofit attorney verify each item in Foundation compliance against the primary sources, starting with private foundation versus public charity status and self-dealing.

## Sources

- [Portfolio optimization and alpha generation](https://claude.ai/chat/516d52ac-43e9-46d6-8c3b-d4c5a3dea9fb), earlier chat
- [AI-powered portfolio manager thesis](https://claude.ai/chat/4ebad573-df0d-49d3-b355-2f8a45d13e6d), earlier chat
- [Best Brokers for Agentic Trading](https://www.stockbrokers.com/guides/ai-agent-brokers), StockBrokers.com, Nov 2, 2026
- [Agentic Trading on Robinhood](https://robinhood.com/us/en/agents/external-agents/)
- [Robinhood agents overview](https://robinhood.com/us/en/support/articles/built-in-trading-agent-overview/)
- [Robinhood Q2 2026 results, Form 8-K exhibit](https://www.sec.gov/Archives/edgar/data/0001783879/000178387926000113/q22026robinhoodexhibit991.htm)
- [Robinhood Form 10-Q, Q2 2026](https://www.sec.gov/Archives/edgar/data/0001783879/000178387926000114/hood-20260630.htm)
- [Interactive Brokers AI integrations](https://www.interactivebrokers.com/en/trading/ai-integrations.php?HomeAiBadge=llc)
- [Alpaca AI agent tools](https://docs.alpaca.markets/us/docs/agentic)
- [Building AI trading applications with Alpaca](https://alpaca.markets/blog/building-ai-trading-applications-with-alpaca/)
- [Schwab launches MCP server](https://liquidityfinder.com/news/charles-schwab-launches-mcp-server-to-connect-clients-ai-assistants-to-their-accounts)
- [Claude Managed Agents: schedules and vaults](https://claude.com/blog/whats-new-in-claude-managed-agents)
- [LLM Trading Agents Earn Beta, Not Alpha](https://arxiv.org/abs/2611.19530)
- [What LLM Trading Agents Actually Do in Production](https://arxiv.org/pdf/2609.05663)
- [From Knowing to Doing](https://arxiv.org/html/2605.28359v1)
- [LiveOption](https://arxiv.org/pdf/2609.33470)
- [When Agents Trade](https://www.alphaxiv.org/abs/2510.11695v1)
- [FINRA: Observations on AI agents](https://www.finra.org/media-center/blog/observations-on-ai-agents)
- [FINRA oversight report puts AI agents under scrutiny](https://www.investmentnews.com/independent-broker-dealers/finra-oversight-report-puts-ai-agents-private-credit-under-scrutiny/269350)

