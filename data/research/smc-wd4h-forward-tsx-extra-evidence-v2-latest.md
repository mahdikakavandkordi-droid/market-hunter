# SMC W-D-4H Forward — tsx-extra — Corrected Evidence v2

Generated: 2026-12-04T11:41:19.860Z; forward start: 2026-10-01; universe: 37.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 27 | 27 |
| Win rate | 48.1% | 48.1% |
| PF | 1.759 | 1.549 |
| Avg R | 0.232 | 0.182 |

## Realized vs marked paper account

Realized-only equity $1029.34; return 2.9%; realized-event max DD -3.1%.
Marked equity $1032.74; return 3.3%; observed marked max DD -3.2%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:45.085Z; first complete marked-equity observation 2026-10-04T14:55:45.085Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| QSR.TO | Long | 111.210 | 113.900 | fresh | $3.40 |

## Evidence integrity

Legacy provenance unknown 2; prospective 4; reconstructed 24; pending 0.
This run discrepancies 9; prior not re-observed 0; candle/data diagnostics 4.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 4 | 50.0% | 0.901 | 13.142 |
| reconstructed | 21 | 47.6% | -0.009 | 0.977 |
| legacy unprovenanced | 2 | 50.0% | 0.748 | 4.290 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 11 | 45.5% | 0.303 | 2.554 |
| medium | 11 | 54.5% | 0.236 | 1.709 |
| low | 5 | 40.0% | -0.201 | 0.681 |
| unavailable | 0 | n/a | n/a | n/a |

## Fetch/data gaps

- Fetch failure ARX.TO: empty
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"GSY.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-10-26","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"WSP.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-22","segment":1,"expected":[4,5,6],"present":[4,6]}
