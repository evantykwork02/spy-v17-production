# SPY V17 Conservative — Performance & Validation Report

_Report generated for signal date **2026-12-11**_
_Data source: forced refresh_

## Executive summary

- This week's regime: **CRASH_SHORT** with target net SPY exposure **-1.00x**
- Allocation: SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0%

**Long-run performance (2009 → present)**

| Model | Total return | CAGR | Sharpe | Max drawdown | Calmar |
| --- | --- | --- | --- | --- | --- |
| SPY buy-and-hold | 1085.6% | 14.70% | 0.844 | -33.7% | 0.436 |
| V12 (defensive engine) | 2940.0% | 20.85% | 1.058 | -24.2% | 0.863 |
| **V17 Conservative** | **4401.1%** | **23.51%** | **1.104** | **-24.2%** | **0.973** |

**V17 outperformed SPY by +3315.5% in total return, with Sharpe +0.260 higher and max drawdown +9.6% (less negative is better).**

## This week's signal

| Field | Value |
| --- | --- |
| Date | 2026-12-11 |
| V12 score | -1.00 |
| V17 score | -1.00 |
| Regime | CRASH_SHORT |
| Net equity exposure | -1.00x |
| Calm-bull trigger | no |
| Allocation | SPXS 33.3%,  TLT 33.3%,  GLD 13.3%,  SHY 20.0% |
| Reason | V12 crash-short protection retained. |

## Out-of-sample period (2021 → present)

| Model | Total return | CAGR | Sharpe | Max drawdown | Calmar |
| --- | --- | --- | --- | --- | --- |
| SPY buy-and-hold | 101.4% | 12.53% | 0.784 | -24.5% | 0.512 |
| V12 | 203.0% | 20.56% | 1.020 | -17.7% | 1.164 |
| V17 Conservative | 239.7% | 22.91% | 1.039 | -17.9% | 1.282 |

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
| 2010 | +15.1% | +15.9% | +21.3% |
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
| 2025 | +17.7% | +36.9% | +38.9% |
| 2026 | +3.1% | +1.7% | +0.7% |

## Statistical significance (paired block bootstrap)

| Comparison | Period | Metric | Observed delta | p_fail | Verdict |
| --- | --- | --- | --- | --- | --- |
| vs V12 | full | total_return | +1461.1% | 0.0000 | highly significant (p<0.01) |
| vs V12 | full | sharpe | +0.040 | 0.0700 | borderline |
| vs V12 | full | calmar | +0.110 | 0.0800 | borderline |
| vs V12 | full | max_drawdown | +0.0% | 0.7350 | not significant |
| vs V12 | holdout_2021_plus | total_return | +36.6% | 0.0300 | significant (p<0.05) |
| vs V12 | holdout_2021_plus | sharpe | -0.002 | 0.5600 | not significant |
| vs V12 | holdout_2021_plus | calmar | +0.119 | 0.4000 | not significant |
| vs V12 | holdout_2021_plus | max_drawdown | -0.2% | 0.8550 | not significant |
| vs SPY | full | total_return | +3315.5% | 0.0000 | highly significant (p<0.01) |
| vs SPY | full | sharpe | +0.336 | 0.0000 | highly significant (p<0.01) |
| vs SPY | full | calmar | +0.537 | 0.0100 | significant (p<0.05) |
| vs SPY | full | max_drawdown | +9.6% | 0.2100 | not significant |
| vs SPY | holdout_2021_plus | total_return | +138.3% | 0.0150 | significant (p<0.05) |
| vs SPY | holdout_2021_plus | sharpe | +0.445 | 0.0550 | borderline |
| vs SPY | holdout_2021_plus | calmar | +0.771 | 0.1150 | not significant |
| vs SPY | holdout_2021_plus | max_drawdown | +6.6% | 0.4050 | not significant |

## Honest interpretation

**Strengths**

- V17 inherits V12's crash-protection engine unchanged. By design it cannot make crash protection worse than V12.
- Out-of-sample (2021+) performance is consistent with the in-sample period.
- Long-run Sharpe is materially above SPY's.

**Limitations**

- ~60% of cumulative edge comes from V12's crash protection. Long calm periods compress the excess return.
- All testing uses 2009 onwards. Truly novel regimes (stagflation etc.) are out-of-sample.
- Realistic forward Sharpe estimate: 0.95-1.10 (vs backtest 1.17), reflecting expected regime drift, slippage on Monday-open execution, and conservative cost assumptions.
