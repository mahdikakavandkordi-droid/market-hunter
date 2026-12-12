# SMC W-D-4H Forward — us-75 — Corrected Evidence v2

Generated: 2026-12-12T12:30:03.464Z; forward start: 2026-10-01; universe: 75.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 46 | 46 |
| Win rate | 37.0% | 34.8% |
| PF | 0.740 | 0.659 |
| Avg R | -0.126 | -0.176 |

## Realized vs marked paper account

Realized-only equity $999.27; return -0.1%; realized-event max DD -1.5%.
Marked equity $997.80; return -0.2%; observed marked max DD -3.0%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:54.783Z; first complete marked-equity observation 2026-10-04T14:55:54.783Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| AXP | Short | 315.700 | 300.500 | fresh | $11.60 |
| TGT | Long | 170.655 | 164.240 | fresh | $-4.86 |
| AVGO | Short | 306.990 | 350.870 | fresh | $-6.89 |
| LOW | Long | 231.395 | 228.620 | fresh | $-1.33 |

## Evidence integrity

Legacy provenance unknown 1; prospective 9; reconstructed 56; pending 0.
This run discrepancies 44; prior not re-observed 2; candle/data diagnostics 150.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 7 | 14.3% | -0.619 | 0.168 |
| reconstructed | 38 | 42.1% | -0.071 | 0.845 |
| legacy unprovenanced | 1 | 0.0% | -1.050 | 0.000 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 18 | 50.0% | 0.096 | 1.295 |
| medium | 16 | 31.3% | -0.264 | 0.578 |
| low | 12 | 25.0% | -0.467 | 0.289 |
| unavailable | 0 | n/a | n/a | n/a |

## Fetch/data gaps

- No fetch failures this run.
- Data diagnostic: {"symbol":"AAPL","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"AAPL","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"MSFT","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"MSFT","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"NVDA","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"NVDA","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"AMZN","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"AMZN","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"GOOGL","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"GOOGL","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"META","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"META","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"AVGO","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"AVGO","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"TSLA","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"TSLA","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"JPM","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"JPM","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"BAC","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"BAC","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"WFC","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"WFC","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"GS","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"GS","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"MS","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"MS","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"V","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"V","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"MA","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"MA","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"AXP","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"AXP","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"C","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"C","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"SCHW","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"SCHW","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"BLK","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"BLK","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"XOM","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"XOM","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"CVX","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"CVX","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"COP","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"COP","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"SLB","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"SLB","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"EOG","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"EOG","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"OXY","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
- Data diagnostic: {"symbol":"OXY","type":"incomplete_or_missing_exchange_bar","date":"2026-11-27","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
