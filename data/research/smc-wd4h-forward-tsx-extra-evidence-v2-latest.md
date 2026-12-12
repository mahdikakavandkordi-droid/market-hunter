# SMC W-D-4H Forward — tsx-extra — Corrected Evidence v2

Generated: 2026-12-12T12:29:37.032Z; forward start: 2026-10-01; universe: 37.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 29 | 29 |
| Win rate | 51.7% | 51.7% |
| PF | 2.029 | 1.787 |
| Avg R | 0.293 | 0.243 |

## Realized vs marked paper account

Realized-only equity $1029.34; return 2.9%; realized-event max DD -3.1%.
Marked equity $1029.13; return 2.9%; observed marked max DD -3.2%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:45.085Z; first complete marked-equity observation 2026-10-04T14:55:45.085Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| QSR.TO | Long | 111.210 | 114.780 | fresh | $4.52 |
| GIL.TO | Short | 48.090 | 49.480 | fresh | $-3.49 |
| TECK-B.TO | Short | 77.520 | 77.640 | fresh | $-0.23 |
| CCO.TO | Short | 90.960 | 91.360 | fresh | $-1.00 |

## Evidence integrity

Legacy provenance unknown 2; prospective 6; reconstructed 27; pending 1.
This run discrepancies 9; prior not re-observed 1; candle/data diagnostics 4.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 4 | 50.0% | 0.901 | 13.142 |
| reconstructed | 23 | 52.2% | 0.084 | 1.237 |
| legacy unprovenanced | 2 | 50.0% | 0.748 | 4.290 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 13 | 53.8% | 0.420 | 3.547 |
| medium | 11 | 54.5% | 0.236 | 1.709 |
| low | 5 | 40.0% | -0.201 | 0.681 |
| unavailable | 0 | n/a | n/a | n/a |

## Fetch/data gaps

- Fetch failure ARX.TO: empty
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":0,"expected":[0,1,2,3],"present":[0]}
- Data diagnostic: {"symbol":"FM.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-30","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"GSY.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-10-26","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"WSP.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-09-22","segment":1,"expected":[4,5,6],"present":[4,6]}
