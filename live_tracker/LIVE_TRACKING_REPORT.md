# V17 Live Paper Tracker

This tracker is duplicate-safe. Rerunning during the same signal week updates reports but does **not** append a duplicate or fake future Friday signal.

## Current summary

| Field | Value |
| --- | --- |
| Start signal date | 2026-05-01 |
| Latest signal date | 2027-01-01 |
| Last data date | 2026-12-31 |
| Tracker action | appended_new_signal |
| Tracked weeks | 35 |
| Closed weeks | 34 |
| Pending next-week signals | 1 |
| Signal rows in ledger | 36 |
| Capital injected (SGD) | 200.00 |
| Net capital contributed (SGD) | 10,200.00 |
| Model equity (SGD) | 9,210.07 |
| SPY equity (SGD) | 10,318.94 |
| Model total return | -9.7% |
| SPY total return | 1.2% |
| Excess return | -10.9% |
| Model Sharpe | -0.975 |
| SPY Sharpe | -0.050 |
| Model MaxDD | -17.7% |
| SPY MaxDD | -11.6% |
| Latest target allocation | SPY 60.0%,  TLT 20.0%,  GLD 8.0%,  SHY 12.0% |

## Latest signal ledger rows

| Signal date | Trade date | Status | Regime | Signal | Allocation |
| --- | --- | --- | --- | --- | --- |
| 2026-11-13 | 2026-11-16 | ACTIVE | NORMAL | 1.00 | SPY 100.0% |
| 2026-11-20 | 2026-11-23 | ACTIVE | CRASH_SHORT | -1.00 | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |
| 2026-11-27 | 2026-11-30 | ACTIVE | CRASH_SHORT | -1.00 | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |
| 2026-12-04 | 2026-12-07 | ACTIVE | CRASH_SHORT | -1.00 | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |
| 2026-12-11 | 2026-12-14 | ACTIVE | CRASH_SHORT | -1.00 | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |
| 2026-12-18 | 2026-12-21 | ACTIVE | NORMAL | 1.00 | SPY 100.0% |
| 2026-12-25 | 2026-12-28 | ACTIVE | NORMAL | 1.00 | SPY 100.0% |
| 2027-01-01 | pending | PENDING_EXECUTION | DEFENSIVE | 0.60 | SPY 60.0%,  TLT 20.0%,  GLD 8.0%,  SHY 12.0% |

## Recent signal-period results

| Signal | Trade | Status | Regime | Model | SPY | Excess |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-11-06 | 2026-11-09 | CLOSED | NERVOUS_MARKET | +3.3% | +2.6% | +0.7% |
| 2026-11-13 | 2026-11-16 | CLOSED | NORMAL | -8.6% | -8.6% | +0.0% |
| 2026-11-20 | 2026-11-23 | CLOSED | CRASH_SHORT | -5.0% | +5.6% | -10.6% |
| 2026-11-27 | 2026-11-30 | CLOSED | CRASH_SHORT | +0.5% | -0.0% | +0.5% |
| 2026-12-04 | 2026-12-07 | CLOSED | CRASH_SHORT | +3.6% | -3.1% | +6.7% |
| 2026-12-11 | 2026-12-14 | CLOSED | CRASH_SHORT | -4.1% | +3.5% | -7.6% |
| 2026-12-18 | 2026-12-21 | CLOSED | NORMAL | +1.8% | +1.8% | +0.0% |
| 2026-12-25 | 2026-12-28 | OPEN | NORMAL | -2.3% | -2.3% | +0.0% |

## Pending next signal

| Signal | Trade | Regime | Signal | Allocation |
| --- | --- | --- | --- | --- |
| 2027-01-01 | pending | DEFENSIVE | 0.6 | SPY 60.0%,  TLT 20.0%,  GLD 8.0%,  SHY 12.0% |

## Files written

- `live_signal_ledger.csv`: one row per Friday signal; duplicate-safe
- `live_equity_curve.csv`: daily model/SPY live-paper equity curve
- `live_signal_periods.csv`: return attribution by signal period
- `live_summary.csv` / `live_summary.json`: compact dashboard summary
- `current_effective_weights.csv`: currently effective tracked weights
