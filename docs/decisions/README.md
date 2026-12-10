# Decisions

Two kinds of record live here. Numbers are sequential and never reused.

| Kind | File | When |
| --- | --- | --- |
| Decision record | `DEC-####-<slug>.md` | Any judgement call Claude makes without Tony (L24): unclear requirement, design choice, library pick, parked scenario, proposed rule or constitution change |
| Architecture decision record | `ADR-####-<slug>.md` | A lasting structural choice that later work must follow |

Records are append-only. To change one, write a new record that supersedes it and set the old one's `status` to `superseded`.

`index.md` lists every record, newest first, one line each. Update it in the same commit.

## Decision record template

```markdown
---
id: DEC-0001
date: YYYY-MM-DD
type: choice | parked | proposal | amendment
status: active | overturned | superseded
spec: <spec id or none>
laws: [L24]
reversible: yes | no
supersedes: none
---

# <Short title>

## Context
What was unclear and why it came up.

## Options
1. <option>: pros, cons
2. <option>: pros, cons

## Choice
Which option, and the one-line reason, citing laws or earlier records.

## How to undo
What Tony would need to change if he overturns this.
```

`type: proposal` is for changes Claude cannot make itself: rulebook, universe or limits (G3). `type: amendment` is for proposed constitution changes. Both also need a `/gate` request.

## ADR template

```markdown
---
id: ADR-0001
date: YYYY-MM-DD
status: accepted | superseded
supersedes: none
---

# <Title>

## Context
## Decision
## Consequences
## Alternatives considered
```
