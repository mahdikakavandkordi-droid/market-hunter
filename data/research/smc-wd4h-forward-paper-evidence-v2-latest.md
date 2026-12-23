# SMC W-D-4H Forward Paper — Corrected Evidence v2

Generated: 2026-12-23T03:28:19.249Z

Frozen strategy rules are unchanged. This v2 changes evidence integrity, candle completion/timing, and account valuation only.
The pre-audit v1 snapshot remains preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

## Strategy outcomes

| Metric | Raw | +0.03R cost | +0.05R cost |
|---|---:|---:|---:|
| Closed trades | 26 | 26 | 26 |
| Win rate | 46.2% | 46.2% | 42.3% |
| PF | 0.742 | 0.683 | 0.647 |
| Avg R | -0.110 | -0.140 | -0.160 |

## $1,000 paper account — realized vs marked

Realized-only equity: $972.26; realized return: -2.8%.
Marked equity: $972.26; marked return: -2.8%; mark quality: fresh.
Unrealized P/L: $0.00.
Realized-event max drawdown: -5.0%; observed marked max drawdown: -5.1%.
Marked-equity observation coverage starts: 2026-10-04T14:55:43.524Z; first complete marked-equity observation: 2026-10-04T14:55:43.524Z; this is not historical intraday drawdown coverage.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions with marks

| Symbol | Dir | Entry | Mark | Mark time | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---|---:|
| None | | | | | | |

## Evidence integrity

Legacy trades without first-observation provenance: 2.
Prospective entries: 3; reconstructed entries: 23; pending signals: 0.
This run discrepancies: 5; prior records not re-observed: 4; candle/data diagnostics: 0.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 3 | 33.3% | -0.321 | 0.451 |
| reconstructed | 21 | 47.6% | -0.196 | 0.544 |
| legacy unprovenanced | 2 | 50.0% | 0.450 | 1.857 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 8 | 25.0% | -0.251 | 0.568 |
| medium | 11 | 54.5% | -0.137 | 0.624 |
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
