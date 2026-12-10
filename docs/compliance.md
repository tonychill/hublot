# Foundation compliance

The account belongs to the Foundation, a 501(c)(3) education nonprofit. Tony believes it is a private foundation; the IRS determination letter, or filing Form 990-PF rather than Form 990, confirms it. This repo assumes the private foundation rules apply. Nothing here is legal or tax advice; the CPA and a nonprofit attorney verify each item.

## Regulation library

Before relying on a rule, save the full text of its source into the regulation library (`docs/compliance/library/<source>.md`, mirrored into the terminal's notes) with its URL and retrieval date. Use `/reg-library`. Any rule the code enforces because of law cites the library entry (L31).

## Governing law

| Topic | Primary source | What the system does |
| --- | --- | --- |
| Private foundation or public charity | IRC 509(a) | Assume private foundation until confirmed |
| Jeopardizing investments | IRC 4944; Treas. Reg. 53.4944-1; IRS "jeopardizing investments defined" | Cash only, no margin or futures (L4); every decision, rule check and approval recorded as evidence of prudence (L29) |
| Self-dealing | IRC 4941; Treas. Reg. 53.4941(d)-2 and -3 | No code pays or bills Tony, jouvae or any disqualified person (L28); vendors bill the Foundation directly |
| Tax on net investment income | IRC 4940 (1.39%) | Ledger computes net investment income and realized gains (L30) |
| Minimum payout | IRC 4942 (about 5% of average investment assets) | Weekly review reports progress toward the year's payout |
| Unrelated business income | IRC 511 to 514 | No borrowing, so no debt-financed income |
| Investment Company Act | 15 U.S.C. 80a-3(c)(10) | Charitable organizations are excluded; attorney confirms |
| State prudent investing law | UPMIFA as adopted in the Foundation's state (Florida: Fla. Stat. 617.2104) | Portfolio judged as a whole; facts verified; records kept |
| Broker eligibility | Alpaca account eligibility | Confirm Alpaca accepts a nonprofit foundation; tastytrade or Interactive Brokers as fallbacks |

## Records the system must produce

- Year-end export for the CPA: lots, cost basis, realized gains and losses, dividends, fees, net investment income.
- Board pack: investment policy, rulebook version history, decision log summary, performance against the three benchmarks.
- Audit trail: every proposal, rule check, approval, rejection, order and fill, append-only.

## Open items for the CPA and attorney

- Confirm private foundation status.
- Confirm Tony and jouvae can build and run the system at no charge without a self-dealing issue.
- Board resolution and written investment policy authorizing the account and automated trading.
- Confirm the Investment Company Act exclusion and state law treatment.
