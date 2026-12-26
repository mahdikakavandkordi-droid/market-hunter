# SMC W-D-4H Forward — tsx-extra — Corrected Evidence v2

Generated: 2026-12-26T03:24:32.359Z; forward start: 2026-10-01; universe: 37.

Frozen strategy rules are unchanged. Pre-audit v1 is preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

| Metric | Raw | +0.05R cost |
|---|---:|---:|
| Closed trades | 40 | 40 |
| Win rate | 47.5% | 47.5% |
| PF | 2.012 | 1.760 |
| Avg R | 0.281 | 0.231 |

## Realized vs marked paper account

Realized-only equity $1038.07; return 3.8%; realized-event max DD -3.0%.
Marked equity $1041.21; return 4.1%; observed marked max DD -3.2%; quality fresh.
Marked-series coverage begins 2026-10-04T14:55:45.085Z; first complete marked-equity observation 2026-10-04T14:55:45.085Z; no historical intraday marked DD is implied.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions

| Symbol | Dir | Entry | Mark | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---:|
| STN.TO | Long | 130.500 | 130.560 | fresh | $0.12 |
| BAM.TO | Long | 74.270 | 75.130 | fresh | $3.02 |

## Evidence integrity

Legacy provenance unknown 2; prospective 7; reconstructed 35; pending 3.
This run discrepancies 13; prior not re-observed 6; candle/data diagnostics 35.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 7 | 42.9% | 0.541 | 3.656 |
| reconstructed | 31 | 48.4% | 0.127 | 1.384 |
| legacy unprovenanced | 2 | 50.0% | 0.748 | 4.290 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 16 | 43.8% | 0.192 | 1.676 |
| medium | 19 | 52.6% | 0.377 | 2.608 |
| low | 5 | 40.0% | -0.201 | 0.681 |
| unavailable | 0 | n/a | n/a | n/a |

## Fetch/data gaps

- Fetch failure ARX.TO: empty
- Data diagnostic: {"symbol":"RCI-B.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"T.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"QSR.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CCL-B.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"GIB-A.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"DOL.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"TRI.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"IFC.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"GWO.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"BAM.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"BN.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"PPL.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"KEY.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CVE.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"GIL.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"WCP.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CCO.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"TECK-B.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"FM.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"PAAS.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"AGI.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"EDV.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"MG.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"TFII.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"STN.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CAE.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CTC-A.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"GSY.TO","type":"incomplete_or_missing_exchange_bar","date":"2026-10-26","segment":1,"expected":[4,5,6],"present":[5,6]}
- Data diagnostic: {"symbol":"GSY.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"SAP.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"WSP.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"TIH.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"OTEX.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"H.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
- Data diagnostic: {"symbol":"CU.TO","type":"historical_session_tail_absent","date":"2026-12-24","note":"could be shortened session or missing tail; no second 4H bar emitted"}
