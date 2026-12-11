# SMC W-D-4H Forward — metals-5 — Corrected Evidence v2

Mode: stock; generated 2026-12-11T14:57:45.657Z; start 2026-10-01; universe 5.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed | 6 | 6 |
| Win rate | 100.0% | 100.0% |
| PF | n/a | n/a |
| Avg R | 1.488 | 1.438 |

## Realized vs marked paper account

Realized-only equity $1081.61; return 8.2%; realized-event max DD -0.0%.
Marked equity $1085.60; return 8.6%; observed marked max DD -0.6%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:48.473Z; first complete marked-equity observation 2026-10-04T14:55:48.473Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark time | Mark status | Unrealized P/L |
|---|---:|---:|---|---|---:|
| PPLT | Short | 11.929 | 11.840 | 2026-12-10T21:30:00.000Z | fresh | $1.57 |
| SLV | Short | 39.840 | 39.280 | 2026-12-10T21:30:00.000Z | fresh | $2.42 |

## Evidence integrity

Legacy provenance unknown 0; prospective 0; reconstructed 8; pending 0.
This run discrepancies 0; prior not re-observed 0; candle/data diagnostics 20.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 0 | n/a | n/a | n/a |
| reconstructed | 6 | 100.0% | 1.438 | n/a |
| legacy unprovenanced | 0 | n/a | n/a | n/a |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 1 | 100.0% | 1.950 | n/a |
| medium | 4 | 100.0% | 1.182 | n/a |
| low | 1 | 100.0% | 1.950 | n/a |
| unavailable | 0 | n/a | n/a | n/a |

## Fetch/data gaps

- No fetch failures this run.
- Data diagnostic: {"symbol":"GLD","mode":"stock","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"GLD","mode":"stock","type":"off_session_grid","date":"2026-12-11","t":1797001064000}
- Data diagnostic: {"symbol":"GLD","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"GLD","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-12-11","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"SLV","mode":"stock","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"SLV","mode":"stock","type":"off_session_grid","date":"2026-12-11","t":1797001060000}
- Data diagnostic: {"symbol":"SLV","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"SLV","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-12-11","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"CPER","mode":"stock","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"CPER","mode":"stock","type":"off_session_grid","date":"2026-12-11","t":1797001000000}
- Data diagnostic: {"symbol":"CPER","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"CPER","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-12-11","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"PPLT","mode":"stock","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"PPLT","mode":"stock","type":"off_session_grid","date":"2026-12-11","t":1797001063000}
- Data diagnostic: {"symbol":"PPLT","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"PPLT","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-12-11","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"PALL","mode":"stock","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"PALL","mode":"stock","type":"off_session_grid","date":"2026-12-11","t":1797000952000}
- Data diagnostic: {"symbol":"PALL","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"PALL","mode":"stock","type":"incomplete_or_missing_exchange_bar","date":"2026-12-11","segment":0,"expected":[0,1,2,3],"present":[0]}
