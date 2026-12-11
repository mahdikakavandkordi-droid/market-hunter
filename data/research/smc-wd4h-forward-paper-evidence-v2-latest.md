# SMC W-D-4H Forward Paper — Corrected Evidence v2

Generated: 2026-12-11T12:11:20.670Z

Frozen strategy rules are unchanged. This v2 changes evidence integrity, candle completion/timing, and account valuation only.
The pre-audit v1 snapshot remains preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

## Strategy outcomes

| Metric | Raw | +0.03R cost | +0.05R cost |
|---|---:|---:|---:|
| Closed trades | 19 | 19 | 19 |
| Win rate | 42.1% | 42.1% | 42.1% |
| PF | 0.731 | 0.682 | 0.650 |
| Avg R | -0.132 | -0.162 | -0.182 |

## $1,000 paper account — realized vs marked

Realized-only equity: $968.42; realized return: -3.2%.
Marked equity: $969.46; marked return: -3.1%; mark quality: fresh.
Unrealized P/L: $1.04.
Realized-event max drawdown: -4.5%; observed marked max drawdown: -5.1%.
Marked-equity observation coverage starts: 2026-10-04T14:55:43.524Z; first complete marked-equity observation: 2026-10-04T14:55:43.524Z; this is not historical intraday drawdown coverage.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions with marks

| Symbol | Dir | Entry | Mark | Mark time | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---|---:|
| FTS.TO | Long | 85.610 | 85.300 | 2026-12-10T21:30:00.000Z | fresh | $-0.88 |
| ABX.TO | Short | 50.120 | 50.300 | 2026-12-10T21:30:00.000Z | fresh | $-0.40 |
| AEM.TO | Short | 249.510 | 248.710 | 2026-12-10T21:30:00.000Z | fresh | $0.55 |
| CM.TO | Short | 151.540 | 150.320 | 2026-12-10T21:30:00.000Z | fresh | $1.77 |

## Evidence integrity

Legacy trades without first-observation provenance: 2.
Prospective entries: 3; reconstructed entries: 20; pending signals: 0.
This run discrepancies: 5; prior records not re-observed: 2; candle/data diagnostics: 1.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 2 | 50.0% | -0.130 | 0.753 |
| reconstructed | 15 | 40.0% | -0.274 | 0.474 |
| legacy unprovenanced | 2 | 50.0% | 0.450 | 1.857 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 7 | 28.6% | -0.137 | 0.733 |
| medium | 6 | 50.0% | -0.198 | 0.622 |
| low | 6 | 50.0% | -0.219 | 0.584 |
| unavailable | 0 | n/a | n/a | n/a |

## Execution qualifications

- New exits are timestamped at bar completion. Legacy closed exit timestamps remain immutable and are conservatively delayed for corrected portfolio availability when their convention is unknown.
- Same-bar stop/target collisions remain stop-first.
- Gap-through-stop/target events retain the frozen strategy-level R result but are flagged because true execution price is unknown.
- Momentum is recorded only as shadow evidence and does not affect any trade decision.

## Fetch/data gaps

- No fetch failures this run.
- Data diagnostic: {"symbol":"CSU.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-21","segment":1,"expected":[4,5,6],"present":[5,6]}
