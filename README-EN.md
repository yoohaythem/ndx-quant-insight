# NASDAQ-100 Quantitative Timing Strategy Platform

<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/e3508481-aeb3-4f8f-b69b-e92d22c498ab" />
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/ada59574-d426-4d87-8a94-08e69a75780d" />
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/af8e61b0-20a9-4841-84a2-a7a958988d9e" />
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/d171127f-c131-4d4d-a2b9-997b2216894c" />
<img width="1131" height="1600" alt="image" src="https://github.com/user-attachments/assets/9defb529-ffc9-4b06-9eab-bfc4e9e93954" />



## 1. Strategy Overview

V10 is the flagship rotation release of the **NASDAQ-100 Quantitative Timing Strategy Platform**. Built within a strictly unleveraged framework, it orchestrates **9 strongly correlated market indicators across 17 strategy gates** to capture primary uptrends while compressing tail drawdowns and enhancing risk-adjusted returns.

* **Core Positioning**: A three-state "Offense – Defense – Safe Haven" rotation architecture that dynamically shifts capital among the NASDAQ-100, gold, and USD cash.
* **Decision Architecture**
  * **Primary Gates & Confirmation**: Multi-condition joint validation paired with next-day execution confirmation to filter out short-term market noise and false triggers.
  * **Risk Veto & Release Valves**: Proactively restricts equity exposure during market shocks or repressive macro regimes to avoid riding out severe liquidity or sentiment drawdowns.
  * **Tiered Re-entry & Exemption Channels**: Separates standard recovery signals from strong fundamental acceleration scenarios, balancing dip-buying with trend continuation to minimize missed rallies.
  * **Safe-Haven Fallback & Rotation**: When equities are not cleared for entry, the system evaluates gold trend strength and rate environments for defensive rotation before defaulting to cash.
* **Risk Control & Execution Profile**
  * Operates strictly with zero leverage, clear priority ordering across state transitions, transaction cost awareness, and next-day transition alerts.
  * Emphasizes tolerance during earnings-acceleration phases and downside containment, maintaining a high Calmar ratio and smooth equity curve across multi-decade backtests.

---

## 2. Overfitting & Regression Testing

To guard against in-sample illusion caused by rule complexity, V10 went through a dedicated **overfitting regression and robustness validation** process prior to finalization:

* **Multi-Regime Consistency**: Splits the 21-year dataset (2006–2026) into three distinct market regimes (financial crisis and recovery, low-volatility secular bull market, and high-inflation / elevated-rate volatility) to verify cross-regime durability rather than reliance on a single era.
* **Parameter Perturbation & Sensitivity**: Applies perturbation tests to core gate thresholds to confirm smooth return and drawdown surfaces rather than isolated "knife-edge" optima.
* **Execution Lag & Friction Stress**: Incorporates next-day confirmation lags alongside elevated fee and slippage assumptions to evaluate turnover drag on net performance.
* **Zero-Leverage Constraint**: All backtests are executed at a 100% capital cap (no leverage), eliminating artificially magnified returns.

---

## 3. V10 Segmented Backtest Results (2006–2026)

> **Date Range**: `2006-01-04` ~ `2026-12-29` (5,280 trading days)  
> **Assumptions**: Initial capital `10,000`, zero leverage, one-way rebalance fee `0.00005`; `Allocation` reflects average time-in-market (`NDX / Gold / Cash`); `BH` denotes NASDAQ-100 Buy & Hold benchmark.

### 3.1 Full-Sample & Sub-Period Summary

| Period | Trading Days | V10 Total Return | V10 CAGR | BH CAGR | V10 MDD | BH MDD | Sharpe | Calmar | Rebalances | Allocation (NDX/GLD/Cash) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **06–26 (Full Sample)** | 5,280 | +164,495.9% | **42.3%** | 14.3% | **-17.02%** | -53.71% | 1.94 | 2.49 | 335 | 69.0% / 22.0% / 9.1% |
| **06–12 (Crisis & Recovery)** | 1,760 | +913.4% | **39.3%** | 6.7% | **-15.69%** | -53.71% | 1.69 | 2.50 | 142 | 57.6% / 33.0% / 9.4% |
| **13–19 (Low-Vol Bull)** | 1,763 | +537.9% | **30.3%** | 18.0% | **-13.29%** | -22.99% | 1.95 | 2.28 | 63 | 84.3% / 11.2% / 4.5% |
| **20–26 (High-Vol & Rates)** | 1,757 | +2,387.2% | **58.4%** | 17.8% | **-17.02%** | -35.56% | 2.25 | 3.43 | 129 | 64.9% / 21.7% / 13.3% |

### 3.2 Regime-by-Regime Highlights

* **2006–2012 (Severe Bear Market & Choppy Recovery)**
  * Benchmark returned `+56.9%` cumulative (`6.7%` CAGR) with a `-53.71%` max drawdown.
  * V10 reduced NDX exposure to `57.6%` and lifted gold safe-haven allocation to `33.0%`, delivering **`39.3%` CAGR** while capping max drawdown at **`-15.69%`**.
* **2013–2019 (Low-Volatility Secular Bull Market)**
  * Benchmark returned `+218.0%` cumulative (`18.0%` CAGR) with a `-22.99%` max drawdown.
  * V10 automatically increased equity participation to `84.3%` with its lowest turnover (only **63 rebalances** over 7 years), outperforming the benchmark while cutting max drawdown to **`-13.29%`**.
* **2020–2026 (High Volatility, Inflation & Elevated Rates)**
  * Benchmark returned `+214.7%` cumulative (`17.8%` CAGR) with a `-35.56%` max drawdown.
  * V10 maintained a balanced dynamic mix of **`64.9%` NDX / `21.7%` Gold / `13.3%` Cash**, achieving **`58.4%` CAGR**, a **`3.43` Calmar ratio**, and a max drawdown of **`-17.02%`**.

### 3.3 Year-by-Year Comparison (USD $)

| Year | Strategy Return | Benchmark Return | Excess (pp) | Ending / Latest Equity | Benchmark Equity |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 2006 | 17.90% | 3.60% | 14.30 | $11,790.39 | $10,360.12 |
| 2007 | 30.74% | 18.50% | 12.23 | $15,216.44 | $12,294.45 |
| 2008 | 63.41% | -40.89% | 104.29 | $25,517.63 | $7,144.88 |
| 2009 | 86.02% | 47.21% | 38.81 | $49,506.84 | $10,969.91 |
| 2010 | 24.72% | 17.55% | 7.17 | $62,988.82 | $13,078.32 |
| 2011 | 53.43% | 1.05% | 52.38 | $96,744.59 | $13,431.95 |
| 2012 | 2.75% | 14.60% | -11.84 | $101,335.65 | $15,691.02 |
| 2013 | 32.40% | 30.79% | 1.61 | $135,200.89 | $21,181.37 |
| 2014 | 20.65% | 18.88% | 1.77 | $161,831.25 | $24,980.57 |
| 2015 | 21.61% | 8.58% | 13.03 | $196,523.43 | $27,085.67 |
| 2016 | 19.78% | 8.13% | 11.65 | $235,394.93 | $28,679.88 |
| 2017 | 30.24% | 30.24% | 0.00 | $309,581.11 | $37,718.52 |
| 2018 | 31.96% | -2.79% | 34.74 | $415,847.57 | $37,326.62 |
| 2019 | 55.22% | 37.29% | 17.93 | $651,390.95 | $51,497.32 |
| 2020 | 126.96% | 45.27% | 81.69 | $1,501,940.03 | $75,999.83 |
| 2021 | 28.33% | 28.56% | -0.23 | $1,979,780.01 | $96,236.53 |
| 2022 | 85.47% | -33.71% | 119.18 | $3,671,883.27 | $64,509.77 |
| 2023 | 41.06% | 54.90% | -13.83 | $5,143,186.43 | $99,219.44 |
| 2024 | 30.34% | 27.01% | 3.33 | $6,591,315.91 | $123,904.93 |
| 2025 | 48.09% | 20.38% | 27.71 | $9,950,296.00 | $148,893.76 |
| 2026 | 67.58% | 10.78% | 56.80 | $16,459,592.50 | $164,666.45 |
---

## 4. Metric Definitions

* **Total Return**: Cumulative percentage gain over the specified period (heavily amplified by compounding over long horizons).
* **CAGR**: Compound Annual Growth Rate, standardizing returns across periods of differing lengths.
* **Max Drawdown (MDD)**: Largest peak-to-trough decline over the period, measuring real-world holding stress.
* **Sharpe Ratio**: Excess return earned per unit of total volatility; higher values indicate smoother equity curves.
* **Calmar Ratio**: `CAGR / |MDD|`, measuring return efficiency relative to tail drawdown risk.
* **Rebalances / Allocation**: Reflects turnover frequency and average time-in-market across `NDX / Gold / Cash`.


<img width="1475" height="868" alt="c396e88ff11da6f35347f196edac137d" src="https://github.com/user-attachments/assets/62fb5682-cc45-4a77-ab09-78105ce83d6b" />

<img width="1393" height="520" alt="647d46c7b92104d7ea700c6020a50288" src="https://github.com/user-attachments/assets/615377d7-03b6-4905-a181-2f0c30455006" />
