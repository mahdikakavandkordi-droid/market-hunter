# SMC W-D-4H Forward — us-75 — Corrected Evidence v2

Generated: 2026-12-19T02:43:17.252Z; forward start: 2026-10-01; universe: 75.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 54 | 54 |
| Win rate | 38.9% | 37.0% |
| PF | 0.844 | 0.756 |
| Avg R | -0.076 | -0.126 |

## Realized vs marked paper account

Realized-only equity $1003.43; return 0.3%; realized-event max DD -4.0%.
Marked equity $991.18; return -0.9%; observed marked max DD -3.0%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:54.783Z; first complete marked-equity observation 2026-10-04T14:55:54.783Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| AXP | Short | 315.700 | 302.270 | fresh | $10.29 |
| TGT | Long | 170.655 | 166.840 | fresh | $-2.90 |
| AVGO | Short | 306.990 | 391.360 | fresh | $-13.30 |
| LOW | Long | 231.395 | 218.210 | fresh | $-6.34 |

## Evidence integrity

Legacy provenance unknown 1; prospective 9; reconstructed 59; pending 0.
This run discrepancies 40; prior not re-observed 11; candle/data diagnostics 150.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 8 | 12.5% | -0.673 | 0.140 |
| reconstructed | 45 | 44.4% | -0.008 | 0.983 |
| legacy unprovenanced | 1 | 0.0% | -1.050 | 0.000 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 23 | 52.2% | 0.134 | 1.387 |
| medium | 19 | 31.6% | -0.225 | 0.645 |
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
