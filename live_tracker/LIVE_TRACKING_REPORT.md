# V17 Live Paper Tracker

This tracker is duplicate-safe. Rerunning during the same signal week updates reports but does **not** append a duplicate or fake future Friday signal.

## Current summary

| Field | Value |
| --- | --- |
| Start signal date | 2026-05-01 |
| Latest signal date | 2026-12-11 |
| Last data date | 2026-12-14 |
| Tracker action | updated_existing_signal_no_duplicate |
| Tracked weeks | 33 |
| Closed weeks | 32 |
| Pending next-week signals | 0 |
| Signal rows in ledger | 33 |
| Capital injected (SGD) | 200.00 |
| Net capital contributed (SGD) | 10,200.00 |
| Model equity (SGD) | 9,771.30 |
| SPY equity (SGD) | 9,916.02 |
| Model total return | -4.2% |
| SPY total return | -2.7% |
| Excess return | -1.4% |
| Model Sharpe | -0.523 |
| SPY Sharpe | -0.433 |
| Model MaxDD | -17.7% |
| SPY MaxDD | -11.5% |
| Latest target allocation | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |

## Latest signal ledger rows

| Signal date | Trade date | Status | Regime | Signal | Allocation |
| --- | --- | --- | --- | --- | --- |
| 2026-10-23 | 2026-10-26 | ACTIVE | NORMAL | 1.00 | SPY 100.0% |
| 2026-10-30 | 2026-11-02 | ACTIVE | NORMAL | 1.00 | SPY 100.0% |
| 2026-11-06 | 2026-11-09 | ACTIVE | NERVOUS_MARKET | 1.30 | SPY 85.0%,  SPXL 15.0% |
| 2026-11-13 | 2026-11-16 | ACTIVE | NORMAL | 1.00 | SPY 100.0% |
| 2026-11-20 | 2026-11-23 | ACTIVE | CRASH_SHORT | -1.00 | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |
| 2026-11-27 | 2026-11-30 | ACTIVE | CRASH_SHORT | -1.00 | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |
| 2026-12-04 | 2026-12-07 | ACTIVE | CRASH_SHORT | -1.00 | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |
| 2026-12-11 | 2026-12-14 | ACTIVE | CRASH_SHORT | -1.00 | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |

## Recent signal-period results

| Signal | Trade | Status | Regime | Model | SPY | Excess |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-10-23 | 2026-10-26 | CLOSED | NORMAL | -0.6% | -0.6% | +0.0% |
| 2026-10-30 | 2026-11-02 | CLOSED | NORMAL | -2.7% | -2.7% | +0.0% |
| 2026-11-06 | 2026-11-09 | CLOSED | NERVOUS_MARKET | +3.3% | +2.6% | +0.7% |
| 2026-11-13 | 2026-11-16 | CLOSED | NORMAL | -8.6% | -8.6% | +0.0% |
| 2026-11-20 | 2026-11-23 | CLOSED | CRASH_SHORT | -5.0% | +5.6% | -10.6% |
| 2026-11-27 | 2026-11-30 | CLOSED | CRASH_SHORT | +0.5% | -0.0% | +0.5% |
| 2026-12-04 | 2026-12-07 | CLOSED | CRASH_SHORT | +3.6% | -3.1% | +6.7% |
| 2026-12-11 | 2026-12-14 | OPEN | CRASH_SHORT | +1.2% | -1.1% | +2.3% |

## Files written

- `live_signal_ledger.csv`: one row per Friday signal; duplicate-safe
- `live_equity_curve.csv`: daily model/SPY live-paper equity curve
- `live_signal_periods.csv`: return attribution by signal period
- `live_summary.csv` / `live_summary.json`: compact dashboard summary
- `current_effective_weights.csv`: currently effective tracked weights
