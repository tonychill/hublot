# Gate requests

A gate request asks Tony to do something only he can do (`CONSTITUTION.md` Article 6). Write one with `/gate`, then keep working on anything not blocked by it.

`open.md` lists open requests, oldest first. The daily digest repeats it.

## Template

```markdown
---
id: GATE-0001
date: YYYY-MM-DD
gate: G1 | G2 | G3 | G4 | G5
status: open | done | declined
blocks: [<spec ids or scenario ids>]
---

# <What Tony needs to do, as an action>

## Why
One or two sentences.

## Exactly what to do
Numbered steps Tony can follow from his phone or laptop. Never ask him to paste a secret into chat, an issue or the repo; secrets go into Fly secrets or the broker's own site.

## What is parked meanwhile
The specs or scenarios waiting, and what Claude is working on instead.

## When done
How Claude will verify it (for example: "the staging health check sees the Alpaca paper key").
```
