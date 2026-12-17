# SMC W-D-4H Forward — tsx-extra — Corrected Evidence v2

Generated: 2026-12-17T03:33:51.756Z; forward start: 2026-10-01; universe: 37.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 30 | 30 |
| Win rate | 53.3% | 53.3% |
| PF | 2.080 | 1.828 |
| Avg R | 0.297 | 0.247 |

## Realized vs marked paper account

Realized-only equity $1033.16; return 3.3%; realized-event max DD -3.1%.
Marked equity $1035.87; return 3.6%; observed marked max DD -3.2%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:45.085Z; first complete marked-equity observation 2026-10-04T14:55:45.085Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| GIL.TO | Short | 48.090 | 47.600 | fresh | $1.23 |
| TECK-B.TO | Short | 77.520 | 73.620 | fresh | $7.47 |
| CCO.TO | Short | 90.960 | 93.050 | fresh | $-5.22 |
| FM.TO | Short | 26.600 | 26.810 | fresh | $-0.77 |

## Evidence integrity

Legacy provenance unknown 2; prospective 7; reconstructed 31; pending 0.
This run discrepancies 13; prior not re-observed 2; candle/data diagnostics 3.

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
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"GSY.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-10-26","segment":1,"expected":[4,5,6],"present":[5,6]}
