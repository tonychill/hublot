# Postmortems

Blameless. Write one with `/postmortem` for any bug that reached `main`, failed deploy, data error, missed alert, cost overrun or trade that broke a rule or surprised Tony.

## Template

```markdown
---
id: PM-0001
date: YYYY-MM-DD
severity: sev1 (money or compliance at risk) | sev2 (feature broken) | sev3 (minor)
status: open | fixed
laws: []
---

# <What happened, in one line>

## Impact
What Tony, the account or the data saw. Dollar amounts if any.

## Timeline
Times in ET, from first sign to fix.

## Cause
The root cause, then any contributing causes.

## Why tests and review missed it

## Fix
Commits and PRs.

## Prevention
- [ ] Failing test reproducing it (now passing)
- [ ] Eval case added, if an agent was involved
- [ ] Alert or dashboard added or changed
- [ ] Runbook entry
- [ ] Rule change proposed (G3), if needed
```
