---
id: <phase>-<slug>            # e.g. B1-kill-switch
phase: B0 | B1 | B2 | B3 | B4 | B5 | B6 | B7
status: draft | approved | building | done | parked
owner: claude
depends_on: []                # other spec ids
laws: []                      # constitution laws this spec touches, e.g. [L1, L7, L8]
---

# <Title>

## Pain point

One or two sentences: what goes wrong for Tony or the Foundation today without this.

## Brief

What this spec delivers, in plain language. What is in scope and what is out of scope.

## Stories

- As Tony, I am able to <capability>, so that <outcome>.
- As the backup person, I am able to <capability>, so that <outcome>.
- As the risk gate, I am able to <capability>, so that <outcome>.

## Scenarios

Each scenario becomes one red-green-refactor cycle with `/tdd`. Keep scenario ids stable; tests reference them.

### S1. <name>

```gherkin
Given <starting state>
When <action>
Then <observable result>
And <record written / alert sent / metric emitted>
```

Acceptance:
- Security: <who may do this, what must be refused, what is logged>
- Performance: <latency, volume or cost bound>
- Telemetry: <span, metric or log line that proves it ran>

### S2. <name>

```gherkin
Given ...
When ...
Then ...
```

Acceptance:
- Security: ...
- Performance: ...
- Telemetry: ...

## Failure scenarios

At least one scenario per dependency this spec touches (broker, data feed, Claude, database, clock), showing it fails closed (L8).

## Data

Tables, fields and graph edges created or changed. Note `known_at` for anything time-based (L11) and confirm append-only tables stay append-only (L10).

## Test plan

| Scenario | Layer | Test file | Tools |
| --- | --- | --- | --- |
| S1 | Go unit | `services/riskgate/.../x_test.go` | testing, go-cmp |
| S2 | Integration | ... | testcontainers |

## Open questions

Anything unresolved. Each one either gets a `/decide` record or a `/gate` request; none are left here at build time.
