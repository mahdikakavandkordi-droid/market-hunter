# SMC W-D-4H Forward — us-75 — Corrected Evidence v2

Generated: 2026-12-24T03:44:06.455Z; forward start: 2026-10-01; universe: 75.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 63 | 63 |
| Win rate | 41.3% | 38.1% |
| PF | 0.834 | 0.737 |
| Avg R | -0.073 | -0.123 |

## Realized vs marked paper account

Realized-only equity $1003.43; return 0.3%; realized-event max DD -4.0%.
Marked equity $984.80; return -1.5%; observed marked max DD -3.0%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:54.783Z; first complete marked-equity observation 2026-10-04T14:55:54.783Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| AXP | Short | 315.700 | 302.470 | fresh | $10.14 |
| TGT | Long | 170.655 | 160.390 | fresh | $-7.80 |
| AVGO | Short | 306.990 | 399.360 | fresh | $-14.56 |
| LOW | Long | 231.395 | 218.090 | fresh | $-6.40 |

## Evidence integrity

Legacy provenance unknown 1; prospective 11; reconstructed 61; pending 1.
This run discrepancies 44; prior not re-observed 15; candle/data diagnostics 151.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 9 | 11.1% | -0.639 | 0.132 |
| reconstructed | 53 | 47.2% | -0.017 | 0.958 |
| legacy unprovenanced | 1 | 0.0% | -1.050 | 0.000 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 27 | 51.9% | 0.091 | 1.283 |
| medium | 22 | 31.8% | -0.230 | 0.607 |
| low | 14 | 35.7% | -0.366 | 0.350 |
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
- Data diagnostic: {"symbol":"EOG","type":"incomplete_or_missing_exchange_bar","date":"2026-12-23","segment":1,"expected":[4,5,6],"present":[4,5]}
- Data diagnostic: {"symbol":"OXY","type":"off_session_grid","date":"2026-11-27","t":1795802400000}
