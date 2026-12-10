# Rulebook

The risk gate loads `config/rulebook.yaml` and `config/universe.yaml` at start-up and refuses to run if either is missing or invalid. Both files are Tony-owned (gate G3). Agents may propose changes with `/decide`; they never edit these files.

B1 creates the two files from the defaults below. Values marked "proposed" need Tony's confirmation before going live.

## config/rulebook.yaml (proposed defaults)

```yaml
version: 1
account:
  type: cash                 # L4: no margin, borrowing or short selling
  mode: paper                # paper | live; live only via gate G4
sleeve:
  total_usd: 25000           # proposed
  live_start_usd: 10000      # proposed first live funding
allocation:
  core_ballast:
    symbol: VOO
    target_pct: 40
  max_position_pct: 8
  max_layer_pct: 25          # layers: distribution, lodging, aviation, leisure_marine
  min_cash_pct: 5
  shared_path_counts_toward_layer: true   # two holdings sharing a supplier or hub count together
instruments:
  allowed: [stock, etf]
  forbidden: [option, future, crypto, margin, short]
orders:
  type: limit
  session: regular_hours
  cadence: weekly            # trades only in the weekly run (L6)
  max_new_positions_per_week: 2
  unapproved_orders_expire: end_of_weekly_run
proposal_requires:
  - thesis_link
  - signal
  - bear_case
  - exit_condition
  - confidence
  - expected_outcome
halts:
  drawdown_from_peak_pct: 15   # stop all buying; Tony restarts
  on_dependency_failure: fail_closed   # L8
approval:
  required: true             # until gate G4 enables auto-approval inside limits
  step_up_auth: passkey
benchmark:
  market: VOO
  thesis_basket: equal_weighted_universe
  blend: { market_pct: 40, thesis_basket_pct: 60 }
  also_compare: edward_jones_shadow
kill_criteria_12_months:
  trail_benchmark_by_pct: 5
  picks_no_better_than_random_same_layer: true
  fallback: hold_equal_weighted_basket
```

## config/universe.yaml (illustrative, not recommendations)

```yaml
version: 1
status: proposed            # Tony approves before any live trade
layers:
  distribution: [BKNG, EXPE, ABNB, SABR]
  lodging: [MAR, HLT, H]
  aviation: [HEI, TDG, GE, AER]
  leisure_marine: [RCL, VIK, BC, HZO]
core: [VOO]
```

## Rules for the gate's code

- Every rule above has at least one passing and one failing test, plus fuzzed inputs.
- A rule check writes a `rule_check` record whether it passes or fails, with the rule ID and the values compared.
- If the rulebook cannot be loaded or validated, the gate starts in halted mode and alerts `pm-critical`.
- Wash sales: flag a purchase of a symbol sold at a loss within the previous 30 days; the CPA confirms treatment.
- Settlement: in a cash account, never spend unsettled sale proceeds (T+1).
