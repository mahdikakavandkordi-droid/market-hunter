# SMC W-D-4H Forward — tsx-extra — Corrected Evidence v2

Generated: 2026-12-23T03:40:40.216Z; forward start: 2026-10-01; universe: 37.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 35 | 35 |
| Win rate | 54.3% | 54.3% |
| PF | 2.383 | 2.102 |
| Avg R | 0.370 | 0.320 |

## Realized vs marked paper account

Realized-only equity $1053.07; return 5.3%; realized-event max DD -3.0%.
Marked equity $1046.05; return 4.6%; observed marked max DD -3.2%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:45.085Z; first complete marked-equity observation 2026-10-04T14:55:45.085Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| FM.TO | Short | 26.600 | 27.860 | fresh | $-4.68 |
| STN.TO | Long | 130.500 | 129.320 | fresh | $-2.34 |

## Evidence integrity

Legacy provenance unknown 2; prospective 7; reconstructed 33; pending 0.
This run discrepancies 13; prior not re-observed 4; candle/data diagnostics 3.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 6 | 50.0% | 0.644 | 3.870 |
| reconstructed | 27 | 55.6% | 0.216 | 1.698 |
| legacy unprovenanced | 2 | 50.0% | 0.748 | 4.290 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 14 | 50.0% | 0.315 | 2.380 |
| medium | 16 | 62.5% | 0.487 | 3.040 |
| low | 5 | 40.0% | -0.201 | 0.681 |
| unavailable | 0 | n/a | n/a | n/a |

## Fetch/data gaps

- Fetch failure ARX.TO: empty
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"GSY.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-10-26","segment":1,"expected":[4,5,6],"present":[5,6]}
