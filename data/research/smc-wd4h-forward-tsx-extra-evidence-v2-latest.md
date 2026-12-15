# SMC W-D-4H Forward — tsx-extra — Corrected Evidence v2

Generated: 2026-12-15T17:04:16.849Z; forward start: 2026-10-01; universe: 37.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 30 | 30 |
| Win rate | 53.3% | 53.3% |
| PF | 2.080 | 1.828 |
| Avg R | 0.297 | 0.247 |

## Realized vs marked paper account

Realized-only equity $1033.16; return 3.3%; realized-event max DD -3.1%.
Marked equity $1039.85; return 4.0%; observed marked max DD -3.2%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:45.085Z; first complete marked-equity observation 2026-10-04T14:55:45.085Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| GIL.TO | Short | 48.090 | 48.230 | fresh | $-0.35 |
| TECK-B.TO | Short | 77.520 | 73.470 | fresh | $7.75 |
| CCO.TO | Short | 90.960 | 91.800 | fresh | $-2.10 |
| FM.TO | Short | 26.600 | 26.220 | fresh | $1.39 |

## Evidence integrity

Legacy provenance unknown 2; prospective 7; reconstructed 29; pending 1.
This run discrepancies 8; prior not re-observed 2; candle/data diagnostics 74.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 4 | 50.0% | 0.901 | 13.142 |
| reconstructed | 24 | 54.2% | 0.096 | 1.282 |
| legacy unprovenanced | 2 | 50.0% | 0.748 | 4.290 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 13 | 53.8% | 0.420 | 3.547 |
| medium | 12 | 58.3% | 0.247 | 1.810 |
| low | 5 | 40.0% | -0.201 | 0.681 |
| unavailable | 0 | n/a | n/a | n/a |

## Fetch/data gaps

- Fetch failure ARX.TO: empty
- Data diagnostic: {"symbol":"RCI-B.TO","type":"off_session_grid","date":"2026-12-15","t":1797354231000}
- Data diagnostic: {"symbol":"RCI-B.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"T.TO","type":"off_session_grid","date":"2026-12-15","t":1797354243000}
- Data diagnostic: {"symbol":"T.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"QSR.TO","type":"off_session_grid","date":"2026-12-15","t":1797354220000}
- Data diagnostic: {"symbol":"QSR.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"CCL-B.TO","type":"off_session_grid","date":"2026-12-15","t":1797354108000}
- Data diagnostic: {"symbol":"CCL-B.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"GIB-A.TO","type":"off_session_grid","date":"2026-12-15","t":1797354249000}
- Data diagnostic: {"symbol":"GIB-A.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"DOL.TO","type":"off_session_grid","date":"2026-12-15","t":1797354232000}
- Data diagnostic: {"symbol":"DOL.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"TRI.TO","type":"off_session_grid","date":"2026-12-15","t":1797354253000}
- Data diagnostic: {"symbol":"TRI.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"IFC.TO","type":"off_session_grid","date":"2026-12-15","t":1797354073000}
- Data diagnostic: {"symbol":"IFC.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"GWO.TO","type":"off_session_grid","date":"2026-12-15","t":1797354257000}
- Data diagnostic: {"symbol":"GWO.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"BAM.TO","type":"off_session_grid","date":"2026-12-15","t":1797354240000}
- Data diagnostic: {"symbol":"BAM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"BN.TO","type":"off_session_grid","date":"2026-12-15","t":1797354251000}
- Data diagnostic: {"symbol":"BN.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"BEP-UN.TO","type":"off_session_grid","date":"2026-12-15","t":1797354132000}
- Data diagnostic: {"symbol":"BEP-UN.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"PPL.TO","type":"off_session_grid","date":"2026-12-15","t":1797354246000}
- Data diagnostic: {"symbol":"PPL.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"KEY.TO","type":"off_session_grid","date":"2026-12-15","t":1797354251000}
- Data diagnostic: {"symbol":"KEY.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"CVE.TO","type":"off_session_grid","date":"2026-12-15","t":1797354273000}
- Data diagnostic: {"symbol":"CVE.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"GIL.TO","type":"off_session_grid","date":"2026-12-15","t":1797354266000}
- Data diagnostic: {"symbol":"GIL.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"WCP.TO","type":"off_session_grid","date":"2026-12-15","t":1797354255000}
- Data diagnostic: {"symbol":"WCP.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"CCO.TO","type":"off_session_grid","date":"2026-12-15","t":1797354272000}
- Data diagnostic: {"symbol":"CCO.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"TECK-B.TO","type":"off_session_grid","date":"2026-12-15","t":1797354200000}
- Data diagnostic: {"symbol":"TECK-B.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"FM.TO","type":"off_session_grid","date":"2026-12-15","t":1797354256000}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"PAAS.TO","type":"off_session_grid","date":"2026-12-15","t":1797354252000}
- Data diagnostic: {"symbol":"PAAS.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"AGI.TO","type":"off_session_grid","date":"2026-12-15","t":1797354276000}
- Data diagnostic: {"symbol":"AGI.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"EDV.TO","type":"off_session_grid","date":"2026-12-15","t":1797354076000}
- Data diagnostic: {"symbol":"EDV.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
- Data diagnostic: {"symbol":"MG.TO","type":"off_session_grid","date":"2026-12-15","t":1797354259000}
- Data diagnostic: {"symbol":"MG.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-15","segment":0,"expected":[0,1,2,3],"present":[0,1,2]}
