# SMC W-D-4H Forward — tsx-extra — Corrected Evidence v2

Generated: 2026-12-02T18:32:46.523Z; forward start: 2026-10-01; universe: 37.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 24 | 24 |
| Win rate | 50.0% | 50.0% |
| PF | 1.910 | 1.684 |
| Avg R | 0.270 | 0.220 |

## Realized vs marked paper account

Realized-only equity $1027.43; return 2.7%; realized-event max DD -3.1%.
Marked equity $1034.49; return 3.4%; observed marked max DD -3.2%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:45.085Z; first complete marked-equity observation 2026-10-04T14:55:45.085Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| GIB-A.TO | Long | 116.290 | 118.440 | fresh | $4.64 |
| DOL.TO | Long | 222.890 | 223.230 | fresh | $0.38 |
| GWO.TO | Long | 94.900 | 95.670 | fresh | $2.04 |

## Evidence integrity

Legacy provenance unknown 2; prospective 4; reconstructed 23; pending 1.
This run discrepancies 9; prior not re-observed 0; candle/data diagnostics 68.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 3 | 66.7% | 1.257 | 30.386 |
| reconstructed | 19 | 47.4% | 0.001 | 1.003 |
| legacy unprovenanced | 2 | 50.0% | 0.748 | 4.290 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 10 | 50.0% | 0.350 | 2.771 |
| medium | 9 | 55.6% | 0.311 | 2.072 |
| low | 5 | 40.0% | -0.201 | 0.681 |
| unavailable | 0 | n/a | n/a | n/a |

## Fetch/data gaps

- Fetch failure ARX.TO: empty
- Data diagnostic: {"symbol":"RCI-B.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"RCI-B.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"T.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"T.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"QSR.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"QSR.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"CCL-B.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"CCL-B.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"GIB-A.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"GIB-A.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"DOL.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"DOL.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"TRI.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"TRI.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"IFC.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"IFC.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"GWO.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"BAM.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"BAM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"BN.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"BN.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"BEP-UN.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"BEP-UN.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"PPL.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"PPL.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"KEY.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"KEY.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"CVE.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"CVE.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"GIL.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"GIL.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"WCP.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"WCP.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"CCO.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"CCO.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"TECK-B.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"TECK-B.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"FM.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"PAAS.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"PAAS.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"AGI.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"AGI.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"EDV.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"MG.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
- Data diagnostic: {"symbol":"MG.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"TFII.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-12-02","segment":1,"expected":[4,5,6],"present":[4]}
- Data diagnostic: {"symbol":"STN.TO","type":"duplicate_hour_slot","date":"2026-12-02","slot":4}
