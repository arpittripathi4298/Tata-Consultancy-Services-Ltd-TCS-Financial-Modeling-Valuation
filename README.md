# Tata-Consultancy-Services-Ltd-TCS-Financial-Modeling-Valuation
## 📌 Project Overview

This repository contains a comprehensive **Equity Research & Valuation Model** for **Tata Consultancy Services Limited (TCS)** (`TCS.xlsx`). The workbook integrates historical financial statements, regression-based Beta estimation, Comparable Company Analysis (COMP), and a 10-year Discounted Cash Flow (DCF) model to determine the intrinsic value of TCS equity.

---

## 📁 Repository & Workbook Structure

* **`TCS.xlsx`**: The complete dynamic Excel financial model containing historical statements, forecasting schedules, WACC & Beta calculations, and valuation summaries.
* **Model Visuals / Exports**:
  * `BETA Calculation.png`: Regression analysis of TCS weekly returns against the Nifty 500 benchmark.
  * `COMP Analysis.png`: Relative valuation comparing TCS against top Indian IT peers.
  * `DCF Model.png`: WACC computation, 10-year Free Cash Flow to Firm (FCFF) projections, and intrinsic share price derivation.

---

## 📊 Valuation Methodology & Key Outputs

### 1. Beta Calculation (`BETA Calculation`)
* **Benchmark Index:** Nifty 500
* **Observation Period:** December 1, 2021 – December 1, 2026 (Weekly returns)
* **Statistical Metrics:**
  * Correlation ($\gamma_{s,m}$): `0.4392`
  * Market Standard Deviation ($\sigma_m$): `0.0198`
  * Stock Standard Deviation ($\sigma_s$): `0.0316`
  * Raw Beta ($\beta_{s,m}$): `0.7024`
  * **Blume Adjusted Beta ($\text{Adj. }\beta_{s,m}$):** **`0.8016`** *(Used in DCF WACC calculation)*

### 2. Discounted Cash Flow (DCF) Valuation (`DCF Model`)
* **WACC Inputs & Assumptions:**
  * Risk-Free Rate ($R_f$): `7.3%`
  * Expected Market Return ($R_m$): `10.1%`
  * Adjusted Beta ($\beta$): `0.80`
  * Cost of Equity ($K_e$): `9.6%` (Weight: `99%`)
  * Cost of Debt ($K_d$): `7.0%` (Weight: `1%`, Effective Tax Rate: `25%`)
  * **Weighted Average Cost of Capital (WACC):** **`10%`**
  * Perpetuity Growth Rate ($g$): `6.3%` (aligned with India's inflation rate of `6.09%`)
* **Valuation Summary (₹ in Crores, except per-share data):**
  * Forecast Horizon: 10 Years (`2027–2036`)
  * Cumulative Present Value of FCFF: `₹13,05,623 Cr`
  * Enterprise Value (EV): `₹17,61,055 Cr`
  * Less: Net Debt: `(₹1,625) Cr` *(Net Cash position)*
  * Implied Market Capitalization: `₹17,62,680 Cr`
  * Outstanding Shares: `362 Cr`
  * **Implied Intrinsic Share Price:** **`₹4,872`** *(Indicating **Undervalued** relative to current market price)*

### 3. Comparable Company Analysis (`COMP Analysis`)
Evaluates TCS (`CMP: ₹2,525`) against leading Indian IT services peers (**Infosys**, **HCL Technologies**, **Wipro**, and **Tech Mahindra**) across key trading multiples:

| Valuation Multiple | Peer Median (50th Percentile) | Peer Average | Implied TCS Share Price (Median) | Valuation Status vs. CMP (`₹2,525`) |
| :--- | :---: | :---: | :---: | :---: |
| **EV / Revenue** | `2.66x` | `2.64x` | `₹1,954` | Trading at a **Premium** |
| **EV / EBITDA** | `12.12x` | `13.41x` | `₹2,688` | Trading at a **Discount** |
| **EV / EBIT** | `14.68x` | `16.50x` | `₹3,053` | Trading at a **Discount** |
| **P / E Ratio** | `19.33x` | `22.53x` | `₹3,080` | Trading at a **Discount** |

---

## ⚠️ Disclaimer

*This financial model has been built strictly for **educational, academic, and portfolio demonstration purposes**. It does not constitute investment advice or a recommendation to buy or sell securities.*
