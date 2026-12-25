# SMC W-D-4H Forward Paper — Corrected Evidence v2

Generated: 2026-12-25T03:16:42.719Z

Frozen strategy rules are unchanged. This v2 changes evidence integrity, candle completion/timing, and account valuation only.
The pre-audit v1 snapshot remains preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

## Strategy outcomes

| Metric | Raw | +0.03R cost | +0.05R cost |
|---|---:|---:|---:|
| Closed trades | 28 | 28 | 28 |
| Win rate | 46.4% | 46.4% | 42.9% |
| PF | 0.761 | 0.698 | 0.659 |
| Avg R | -0.095 | -0.125 | -0.145 |

## $1,000 paper account — realized vs marked

Realized-only equity: $972.26; realized return: -2.8%.
Marked equity: $974.53; marked return: -2.5%; mark quality: fresh.
Unrealized P/L: $2.27.
Realized-event max drawdown: -5.0%; observed marked max drawdown: -5.1%.
Marked-equity observation coverage starts: 2026-10-04T14:55:43.524Z; first complete marked-equity observation: 2026-10-04T14:55:43.524Z; this is not historical intraday drawdown coverage.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions with marks

| Symbol | Dir | Entry | Mark | Mark time | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---|---:|
| POW.TO | Long | 96.160 | 97.060 | 2026-12-24T18:30:00.000Z | fresh | $2.27 |

## Evidence integrity

Legacy trades without first-observation provenance: 2.
Prospective entries: 4; reconstructed entries: 23; pending signals: 1.
This run discrepancies: 5; prior records not re-observed: 4; candle/data diagnostics: 0.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 3 | 33.3% | -0.321 | 0.451 |
| reconstructed | 23 | 47.8% | -0.174 | 0.561 |
| legacy unprovenanced | 2 | 50.0% | 0.450 | 1.857 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 9 | 33.3% | -0.199 | 0.615 |
| medium | 12 | 50.0% | -0.136 | 0.606 |
| low | 7 | 57.1% | -0.093 | 0.793 |
| unavailable | 0 | n/a | n/a | n/a |

## Execution qualifications

- New exits are timestamped at bar completion. Legacy closed exit timestamps remain immutable and are conservatively delayed for corrected portfolio availability when their convention is unknown.
- Same-bar stop/target collisions remain stop-first.
- Gap-through-stop/target events retain the frozen strategy-level R result but are flagged because true execution price is unknown.
- Momentum is recorded only as shadow evidence and does not affect any trade decision.

## Fetch/data gaps

- No fetch failures this run.
- No candle/data diagnostics this run.
