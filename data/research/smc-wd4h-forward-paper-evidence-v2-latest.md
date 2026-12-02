# SMC W-D-4H Forward Paper — Corrected Evidence v2

Generated: 2026-12-02T18:22:15.073Z

Frozen strategy rules are unchanged. This v2 changes evidence integrity, candle completion/timing, and account valuation only.
The pre-audit v1 snapshot remains preserved at research commit 1523e4adde5f3be5ff3d08a36fa79f1ba06d5c28.

## Strategy outcomes

| Metric | Raw | +0.03R cost | +0.05R cost |
|---|---:|---:|---:|
| Closed trades | 17 | 17 | 17 |
| Win rate | 47.1% | 47.1% | 47.1% |
| PF | 0.930 | 0.866 | 0.825 |
| Avg R | -0.030 | -0.060 | -0.080 |

## $1,000 paper account — realized vs marked

Realized-only equity: $983.74; realized return: -1.6%.
Marked equity: $979.01; marked return: -2.1%; mark quality: fresh.
Unrealized P/L: $-4.73.
Realized-event max drawdown: -4.2%; observed marked max drawdown: -3.9%.
Marked-equity observation coverage starts: 2026-10-04T14:55:43.524Z; first complete marked-equity observation: 2026-10-04T14:55:43.524Z; this is not historical intraday drawdown coverage.
Missing/invalid marks: none; stale marks: none.
Cost accounting: 0.05R is charged once when a trade settles; open marked equity does not assume or double-charge a future exit cost.

### Open positions with marks

| Symbol | Dir | Entry | Mark | Mark time | Mark status | Unrealized P/L |
|---|---:|---:|---:|---|---|---:|
| WCN.TO | Long | 266.610 | 260.120 | 2026-12-01T21:30:00.000Z | fresh | $-4.73 |

## Evidence integrity

Legacy trades without first-observation provenance: 2.
Prospective entries: 2; reconstructed entries: 14; pending signals: 0.
This run discrepancies: 10; prior records not re-observed: 1; candle/data diagnostics: 67.

### Performance by evidence provenance

| Evidence class | Closed | Win rate | Avg R after 0.05R cost | PF after 0.05R cost |
|---|---:|---:|---:|---:|
| prospective | 2 | 50.0% | -0.130 | 0.753 |
| reconstructed | 13 | 46.2% | -0.154 | 0.649 |
| legacy unprovenanced | 2 | 50.0% | 0.450 | 1.857 |

## Momentum shadow (observational only)

| Bucket | Closed | Win rate | Avg R after cost | PF after cost |
|---|---:|---:|---:|---:|
| high | 6 | 33.3% | 0.015 | 1.035 |
| medium | 5 | 60.0% | -0.028 | 0.933 |
| low | 6 | 50.0% | -0.219 | 0.584 |
| unavailable | 0 | n/a | n/a | n/a |

## Execution qualifications

- New exits are timestamped at bar completion. Legacy closed exit timestamps remain immutable and are conservatively delayed for corrected portfolio availability when their convention is unknown.
- Same-bar stop/target collisions remain stop-first.
- Gap-through-stop/target events retain the frozen strategy-level R result but are flagged because true execution price is unknown.
- Momentum is recorded only as shadow evidence and does not affect any trade decision.

## Fetch/data gaps

- No fetch failures this run.
- Data diagnostic: {"symbol":"RY.TO","type":"off_session_grid","date":"2026-12-02","t":1796235731000}
- Data diagnostic: {"symbol":"RY.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"TD.TO","type":"off_session_grid","date":"2026-12-02","t":1796235731000}
- Data diagnostic: {"symbol":"TD.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"BMO.TO","type":"off_session_grid","date":"2026-12-02","t":1796235731000}
- Data diagnostic: {"symbol":"BMO.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"BNS.TO","type":"off_session_grid","date":"2026-12-02","t":1796235731000}
- Data diagnostic: {"symbol":"BNS.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"CM.TO","type":"off_session_grid","date":"2026-12-02","t":1796235731000}
- Data diagnostic: {"symbol":"CM.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"AEM.TO","type":"off_session_grid","date":"2026-12-02","t":1796235730000}
- Data diagnostic: {"symbol":"AEM.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"WPM.TO","type":"off_session_grid","date":"2026-12-02","t":1796235715000}
- Data diagnostic: {"symbol":"WPM.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"ABX.TO","type":"off_session_grid","date":"2026-12-02","t":1796235736000}
- Data diagnostic: {"symbol":"ABX.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"LUN.TO","type":"off_session_grid","date":"2026-12-02","t":1796235735000}
- Data diagnostic: {"symbol":"LUN.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"CNQ.TO","type":"off_session_grid","date":"2026-12-02","t":1796235720000}
- Data diagnostic: {"symbol":"CNQ.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"SU.TO","type":"off_session_grid","date":"2026-12-02","t":1796235736000}
- Data diagnostic: {"symbol":"SU.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"TRP.TO","type":"off_session_grid","date":"2026-12-02","t":1796235735000}
- Data diagnostic: {"symbol":"TRP.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"CNR.TO","type":"off_session_grid","date":"2026-12-02","t":1796235731000}
- Data diagnostic: {"symbol":"CNR.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"CP.TO","type":"off_session_grid","date":"2026-12-02","t":1796235740000}
- Data diagnostic: {"symbol":"CP.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"SHOP.TO","type":"off_session_grid","date":"2026-12-02","t":1796235736000}
- Data diagnostic: {"symbol":"SHOP.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"NTR.TO","type":"off_session_grid","date":"2026-12-02","t":1796235704000}
- Data diagnostic: {"symbol":"NTR.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"MFC.TO","type":"off_session_grid","date":"2026-12-02","t":1796235741000}
- Data diagnostic: {"symbol":"MFC.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"BCE.TO","type":"off_session_grid","date":"2026-12-02","t":1796235731000}
- Data diagnostic: {"symbol":"BCE.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"NA.TO","type":"off_session_grid","date":"2026-12-02","t":1796235715000}
- Data diagnostic: {"symbol":"NA.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"SLF.TO","type":"off_session_grid","date":"2026-12-02","t":1796235738000}
- Data diagnostic: {"symbol":"SLF.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"POW.TO","type":"off_session_grid","date":"2026-12-02","t":1796235731000}
- Data diagnostic: {"symbol":"POW.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"ENB.TO","type":"off_session_grid","date":"2026-12-02","t":1796235740000}
- Data diagnostic: {"symbol":"ENB.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"IMO.TO","type":"off_session_grid","date":"2026-12-02","t":1796235730000}
- Data diagnostic: {"symbol":"IMO.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"TOU.TO","type":"off_session_grid","date":"2026-12-02","t":1796235719000}
- Data diagnostic: {"symbol":"TOU.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
- Data diagnostic: {"symbol":"FNV.TO","type":"off_session_grid","date":"2026-12-02","t":1796235562000}
- Data diagnostic: {"symbol":"FNV.TO","type":"live_incomplete_exchange_bar_dropped","date":"2026-12-02","segment":0,"endT":1796236200000}
