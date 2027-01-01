# SMC W-D-4H Forward Paper — Corrected Evidence v2

Generated: 2027-01-01T03:53:54.963Z

Frozen strategy rules are unchanged. This v2 changes evidence integrity, candle completion/timing, and account valuation only.
The pre-audit v1 snapshot remains preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

## Strategy outcomes

| Metric | Raw | +0.03R cost | +0.05R cost |
|---|---:|---:|---:|
| Closed trades | 29 | 29 | 29 |
| Win rate | 48.3% | 48.3% | 44.8% |
| PF | 0.940 | 0.868 | 0.822 |
| Avg R | -0.023 | -0.053 | -0.073 |

## $1,000 paper account — realized vs marked

Realized-only equity: $983.77; realized return: -1.6%.
Marked equity: $982.69; marked return: -1.7%; mark quality: fresh.
Unrealized P/L: $-1.08.
Realized-event max drawdown: -5.0%; observed marked max drawdown: -5.1%.
Marked-equity observation coverage starts: 2026-10-04T14:55:43.524Z; first complete marked-equity observation: 2026-10-04T14:55:43.524Z; this is not historical intraday drawdown coverage.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions with marks

| Symbol | Dir | Entry | Mark | Mark time | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---|---:|
| POW.TO | Long | 96.160 | 95.000 | 2026-12-31T21:30:00.000Z | fresh | $-2.97 |
| AEM.TO | Short | 241.930 | 239.860 | 2026-12-31T21:30:00.000Z | fresh | $2.10 |
| CM.TO | Short | 148.340 | 148.470 | 2026-12-31T21:30:00.000Z | fresh | $-0.22 |

## Evidence integrity

Legacy trades without first-observation provenance: 2.
Prospective entries: 5; reconstructed entries: 25; pending signals: 1.
This run discrepancies: 9; prior records not re-observed: 10; candle/data diagnostics: 33.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 3 | 33.3% | -0.321 | 0.451 |
| reconstructed | 24 | 50.0% | -0.086 | 0.775 |
| legacy unprovenanced | 2 | 50.0% | 0.450 | 1.857 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 9 | 33.3% | -0.199 | 0.615 |
| medium | 13 | 53.8% | 0.025 | 1.078 |
| low | 7 | 57.1% | -0.093 | 0.793 |
| unavailable | 0 | n/a | n/a | n/a |

## Execution qualifications

- New exits are timestamped at bar completion. Legacy closed exit timestamps remain immutable and are conservatively delayed for corrected portfolio availability when their convention is unknown.
- Same-bar stop/target collisions remain stop-first.
- Gap-through-stop/target events retain the frozen strategy-level R result but are flagged because true execution price is unknown.
- Momentum is recorded only as shadow evidence and does not affect any trade decision.

## Fetch/data gaps

- No fetch failures this run.
- Data diagnostic: {"symbol":"RY.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"TD.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"BMO.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"BNS.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CM.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"AEM.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"WPM.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"ABX.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"LUN.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CNQ.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"SU.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"TRP.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CNR.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CP.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"SHOP.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"NTR.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"MFC.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"BCE.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"NA.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"SLF.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"POW.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"ENB.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"IMO.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"TOU.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"FNV.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"K.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"FTS.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"EMA.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"WCN.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CSU.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"ATD.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"MRU.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"L.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
