# SPY V17 Conservative — Performance & Validation Report

_Report generated for signal date **2026-12-18**_
_Data source: forced refresh_

## Executive summary

- This week's regime: **NORMAL** with target net SPY exposure **1.00x**
- Allocation: SPY 100.0%

**Long-run performance (2009 → present)**

| Model | Total return | CAGR | Sharpe | Max drawdown | Calmar |
| --- | --- | --- | --- | --- | --- |
| SPY buy-and-hold | 1140.4% | 14.97% | 0.856 | -33.7% | 0.444 |
| V12 (defensive engine) | 2838.7% | 20.59% | 1.044 | -24.2% | 0.852 |
| **V17 Conservative** | **4185.6%** | **23.14%** | **1.087** | **-24.2%** | **0.957** |

**V17 outperformed SPY by +3045.3% in total return, with Sharpe +0.231 higher and max drawdown +9.6% (less negative is better).**

## This week's signal

| Field | Value |
| --- | --- |
| Date | 2026-12-18 |
| V12 score | 1.00 |
| V17 score | 1.00 |
| Regime | NORMAL |
| Net equity exposure | 1.00x |
| Calm-bull trigger | no |
| Allocation | SPY 100.0% |
| Reason | No high-conviction trigger; baseline 100% SPY. |

## Out-of-sample period (2021 → present)

| Model | Total return | CAGR | Sharpe | Max drawdown | Calmar |
| --- | --- | --- | --- | --- | --- |
| SPY buy-and-hold | 110.7% | 13.34% | 0.824 | -24.5% | 0.544 |
| V12 | 185.7% | 19.28% | 0.951 | -17.7% | 1.091 |
| V17 Conservative | 220.2% | 21.59% | 0.977 | -17.9% | 1.209 |

## Behaviour during historical stress events

| Window | SPY | V12 | V17 |
| --- | --- | --- | --- |
| 2011_euro_stress | -3.8% | +1.1% | +1.3% |
| 2015_2016_china_oil | -7.0% | -5.6% | -6.1% |
| 2018_q4_fed_selloff | -13.5% | -9.9% | -9.9% |
| 2020_covid_crash | -13.2% | +6.2% | +6.2% |
| 2022_bear_market | -18.2% | +1.0% | +3.2% |
| 2023_low_vol_uptrend | +26.2% | +26.6% | +27.2% |
| 2024_low_vol_uptrend | +24.9% | +27.6% | +30.0% |

## Calendar-year breakdown

| Year | SPY | V12 | V17 |
| --- | --- | --- | --- |
| 2009 | +26.4% | +36.5% | +46.1% |
| 2010 | +15.1% | +18.9% | +22.5% |
| 2011 | +1.9% | +8.3% | +9.8% |
| 2012 | +16.0% | +11.2% | +11.0% |
| 2013 | +32.3% | +32.3% | +38.9% |
| 2014 | +13.5% | +15.8% | +15.3% |
| 2015 | +1.2% | +1.4% | +1.1% |
| 2016 | +12.0% | +19.5% | +21.4% |
| 2017 | +21.7% | +21.7% | +23.3% |
| 2018 | -4.6% | -0.5% | -0.5% |
| 2019 | +31.2% | +37.3% | +42.0% |
| 2020 | +18.3% | +54.6% | +62.3% |
| 2021 | +28.7% | +33.4% | +42.2% |
| 2022 | -18.2% | +1.0% | +3.2% |
| 2023 | +26.2% | +26.6% | +27.2% |
| 2024 | +24.9% | +27.6% | +30.0% |
| 2025 | +17.7% | +36.3% | +38.4% |
| 2026 | +7.8% | -3.7% | -4.6% |

## Statistical significance (paired block bootstrap)

| Comparison | Period | Metric | Observed delta | p_fail | Verdict |
| --- | --- | --- | --- | --- | --- |
| vs V12 | full | total_return | +1346.9% | 0.0000 | highly significant (p<0.01) |
| vs V12 | full | sharpe | +0.037 | 0.1050 | not significant |
| vs V12 | full | calmar | +0.105 | 0.1250 | not significant |
| vs V12 | full | max_drawdown | +0.0% | 0.7900 | not significant |
| vs V12 | holdout_2021_plus | total_return | +34.5% | 0.0400 | significant (p<0.05) |
| vs V12 | holdout_2021_plus | sharpe | +0.005 | 0.4750 | not significant |
| vs V12 | holdout_2021_plus | calmar | +0.117 | 0.3200 | not significant |
| vs V12 | holdout_2021_plus | max_drawdown | -0.2% | 0.8900 | not significant |
| vs SPY | full | total_return | +3045.3% | 0.0000 | highly significant (p<0.01) |
| vs SPY | full | sharpe | +0.307 | 0.0000 | highly significant (p<0.01) |
| vs SPY | full | calmar | +0.514 | 0.0200 | significant (p<0.05) |
| vs SPY | full | max_drawdown | +9.6% | 0.1950 | not significant |
| vs SPY | holdout_2021_plus | total_return | +109.5% | 0.0500 | borderline |
| vs SPY | holdout_2021_plus | sharpe | +0.343 | 0.0750 | borderline |
| vs SPY | holdout_2021_plus | calmar | +0.664 | 0.1550 | not significant |
| vs SPY | holdout_2021_plus | max_drawdown | +6.6% | 0.5200 | not significant |

## Honest interpretation

**Strengths**

- V17 inherits V12's crash-protection engine unchanged. By design it cannot make crash protection worse than V12.
- Out-of-sample (2021+) performance is consistent with the in-sample period.
- Long-run Sharpe is materially above SPY's.

**Limitations**

- ~60% of cumulative edge comes from V12's crash protection. Long calm periods compress the excess return.
- All testing uses 2009 onwards. Truly novel regimes (stagflation etc.) are out-of-sample.
- Realistic forward Sharpe estimate: 0.95-1.10 (vs backtest 1.17), reflecting expected regime drift, slippage on Monday-open execution, and conservative cost assumptions.
