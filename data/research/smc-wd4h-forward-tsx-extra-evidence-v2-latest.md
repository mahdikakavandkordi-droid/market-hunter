# SMC W-D-4H Forward — tsx-extra — Corrected Evidence v2

Generated: 2026-12-22T04:18:25.925Z; forward start: 2026-10-01; universe: 37.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 32 | 32 |
| Win rate | 50.0% | 50.0% |
| PF | 1.833 | 1.610 |
| Avg R | 0.244 | 0.194 |

## Realized vs marked paper account

Realized-only equity $1020.65; return 2.1%; realized-event max DD -3.1%.
Marked equity $1025.86; return 2.6%; observed marked max DD -3.2%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:45.085Z; first complete marked-equity observation 2026-10-04T14:55:45.085Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| TECK-B.TO | Short | 77.520 | 72.140 | fresh | $10.30 |
| FM.TO | Short | 26.600 | 27.990 | fresh | $-5.09 |
| STN.TO | Long | 130.500 | 130.500 | fresh | $0.00 |

## Evidence integrity

Legacy provenance unknown 2; prospective 7; reconstructed 32; pending 0.
This run discrepancies 8; prior not re-observed 4; candle/data diagnostics 3.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 5 | 40.0% | 0.511 | 2.896 |
| reconstructed | 25 | 52.0% | 0.086 | 1.257 |
| legacy unprovenanced | 2 | 50.0% | 0.748 | 4.290 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 14 | 50.0% | 0.315 | 2.380 |
| medium | 13 | 53.8% | 0.215 | 1.732 |
| low | 5 | 40.0% | -0.201 | 0.681 |
| unavailable | 0 | n/a | n/a | n/a |

## Fetch/data gaps

- Fetch failure ARX.TO: empty
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"GSY.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-10-26","segment":1,"expected":[4,5,6],"present":[5,6]}
