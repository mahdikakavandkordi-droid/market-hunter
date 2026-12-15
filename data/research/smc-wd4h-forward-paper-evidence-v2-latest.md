# SMC W-D-4H Forward Paper — Corrected Evidence v2

Generated: 2026-12-15T16:54:46.636Z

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
Marked equity: $985.14; marked return: -1.5%; mark quality: fresh.
Unrealized P/L: $16.72.
Realized-event max drawdown: -4.5%; observed marked max drawdown: -5.1%.
Marked-equity observation coverage starts: 2026-10-04T14:55:43.524Z; first complete marked-equity observation: 2026-10-04T14:55:43.524Z; this is not historical intraday drawdown coverage.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions with marks

| Symbol | Dir | Entry | Mark | Mark time | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---|---:|
| FTS.TO | Long | 85.610 | 85.220 | 2026-12-14T21:30:00.000Z | fresh | $-1.11 |
| ABX.TO | Short | 50.120 | 48.610 | 2026-12-14T21:30:00.000Z | fresh | $3.38 |
| AEM.TO | Short | 249.510 | 240.170 | 2026-12-14T21:30:00.000Z | fresh | $6.45 |
| CM.TO | Short | 151.540 | 146.030 | 2026-12-14T21:30:00.000Z | fresh | $7.99 |

## Evidence integrity

Legacy trades without first-observation provenance: 2.
Prospective entries: 3; reconstructed entries: 23; pending signals: 0.
This run discrepancies: 15; prior records not re-observed: 3; candle/data diagnostics: 66.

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
- Data diagnostic: {"symbol":"RY.TO","type":"off_session_grid","date":"2026-12-15","t":1797353668000}
- Data diagnostic: {"symbol":"RY.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"TD.TO","type":"off_session_grid","date":"2026-12-15","t":1797353683000}
- Data diagnostic: {"symbol":"TD.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"BMO.TO","type":"off_session_grid","date":"2026-12-15","t":1797353649000}
- Data diagnostic: {"symbol":"BMO.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"BNS.TO","type":"off_session_grid","date":"2026-12-15","t":1797353682000}
- Data diagnostic: {"symbol":"BNS.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"CM.TO","type":"off_session_grid","date":"2026-12-15","t":1797353682000}
- Data diagnostic: {"symbol":"CM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"AEM.TO","type":"off_session_grid","date":"2026-12-15","t":1797353650000}
- Data diagnostic: {"symbol":"AEM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"WPM.TO","type":"off_session_grid","date":"2026-12-15","t":1797353675000}
- Data diagnostic: {"symbol":"WPM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"ABX.TO","type":"off_session_grid","date":"2026-12-15","t":1797353684000}
- Data diagnostic: {"symbol":"ABX.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"LUN.TO","type":"off_session_grid","date":"2026-12-15","t":1797353686000}
- Data diagnostic: {"symbol":"LUN.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"CNQ.TO","type":"off_session_grid","date":"2026-12-15","t":1797353683000}
- Data diagnostic: {"symbol":"CNQ.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"SU.TO","type":"off_session_grid","date":"2026-12-15","t":1797353649000}
- Data diagnostic: {"symbol":"SU.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"TRP.TO","type":"off_session_grid","date":"2026-12-15","t":1797353682000}
- Data diagnostic: {"symbol":"TRP.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"CNR.TO","type":"off_session_grid","date":"2026-12-15","t":1797353649000}
- Data diagnostic: {"symbol":"CNR.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"CP.TO","type":"off_session_grid","date":"2026-12-15","t":1797353668000}
- Data diagnostic: {"symbol":"CP.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"SHOP.TO","type":"off_session_grid","date":"2026-12-15","t":1797353671000}
- Data diagnostic: {"symbol":"SHOP.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"NTR.TO","type":"off_session_grid","date":"2026-12-15","t":1797353669000}
- Data diagnostic: {"symbol":"NTR.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"MFC.TO","type":"off_session_grid","date":"2026-12-15","t":1797353689000}
- Data diagnostic: {"symbol":"MFC.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"BCE.TO","type":"off_session_grid","date":"2026-12-15","t":1797353680000}
- Data diagnostic: {"symbol":"BCE.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"NA.TO","type":"off_session_grid","date":"2026-12-15","t":1797353689000}
- Data diagnostic: {"symbol":"NA.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"SLF.TO","type":"off_session_grid","date":"2026-12-15","t":1797353677000}
- Data diagnostic: {"symbol":"SLF.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"POW.TO","type":"off_session_grid","date":"2026-12-15","t":1797353645000}
- Data diagnostic: {"symbol":"POW.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"ENB.TO","type":"off_session_grid","date":"2026-12-15","t":1797353688000}
- Data diagnostic: {"symbol":"ENB.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"IMO.TO","type":"off_session_grid","date":"2026-12-15","t":1797353503000}
- Data diagnostic: {"symbol":"IMO.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"TOU.TO","type":"off_session_grid","date":"2026-12-15","t":1797353693000}
- Data diagnostic: {"symbol":"TOU.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"FNV.TO","type":"off_session_grid","date":"2026-12-15","t":1797353673000}
- Data diagnostic: {"symbol":"FNV.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
