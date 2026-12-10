# Macroeconomic Regression Analysis: Empirical Keynesian Consumption Function

An empirical Ordinary Least Squares (OLS) econometric study testing the Keynesian consumption function ($C = \beta_0 + \beta_1 (Y - G) + \epsilon$) across longitudinal time-series data (1950–2023) and a global cross-section (2020) using Penn World Table (PWT 11.0) data.

## Methodology & Model Specification
* **Dependent Variable ($C$):** Household consumption per capita (`csh_c * cgdpo / pop`), measured in constant 2017 USD.
* **Independent Variable ($Y - G$):** Output net of government spending per capita (`(1 - csh_g) * cgdpo / pop`), serving as a proxy for disposable income.
* **Estimation Method:** Ordinary Least Squares (OLS) regression in Microsoft Excel (`Data Analysis ToolPak`), evaluating the Marginal Propensity to Consume ($\text{MPC} = \hat{\beta}_1$) and autonomous consumption ($\hat{\beta}_0$).

---

## 1. Longitudinal Time-Series Analysis (1950–2023)
Estimated separate OLS regressions ($n = 74$ annual observations per country) across six economies: the United States (`USA`), United Kingdom (`GBR`), India (`IND`), Luxembourg (`LUX`), Norway (`NOR`), and Ireland (`IRL`).

![Time-Series Keynesian Consumption Function](time_series_consumption.png)

| Country | Intercept ($\hat{\beta}_0$) | MPC Slope ($\hat{\beta}_1$) | Slope Std. Error | $p$-value | $R^2$ | Observations |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **United States (`USA`)** | -2,211.11 | **0.8189** | 0.0058 | < 0.0001 | 0.9964 | 74 |
| **United Kingdom (`GBR`)** | 1,344.63 | **0.7553** | 0.0086 | < 0.0001 | 0.9908 | 74 |
| **India (`IND`)** | 266.28 | **0.6450** | 0.0070 | < 0.0001 | 0.9917 | 74 |
| **Luxembourg (`LUX`)** | 7,157.18 | **0.4178** | 0.0176 | < 0.0001 | 0.8862 | 74 |
| **Norway (`NOR`)** | 5,156.35 | **0.3215** | 0.0085 | < 0.0001 | 0.9520 | 74 |
| **Ireland (`IRL`)** | 8,046.94 | **0.1802** | 0.0129 | < 0.0001 | 0.7295 | 74 |

**Key Findings:**
* Large domestic-demand economies (`USA`, `GBR`, `IND`) exhibit high, tightly fitting Marginal Propensities to Consume ($0.65\text{--}0.82$, $R^2 > 0.99$), consistent with Keynesian theory.
* Small, open, or resource/multinational-skewed economies (`IRL`, `NOR`, `LUX`) show substantially lower estimated MPCs ($0.18\text{--}0.42$), reflecting the divergence between domestic GDP and resident household disposable income (e.g., multinational profit shifting in Ireland and sovereign wealth oil revenues in Norway).

---

## 2. Global Cross-Sectional Analysis (2020)
Evaluated cross-country consumption behavior in 2020 across $n = 51$ economies, then tested sensitivity by excluding the three structural high-income outliers (`IRL`, `LUX`, `NOR`).

![2020 Cross-Sectional Regression](cross_section_2020.png)

| Sample Specification | Intercept ($\hat{\beta}_0$) | MPC Slope ($\hat{\beta}_1$) | Slope Std. Error | $p$-value | $R^2$ | Observations |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **All Countries (2020)** | 6,401.79 | **0.3918** | 0.0377 | < 0.0001 | 0.6879 | 51 |
| **Excl. Outliers (`IRL`, `LUX`, `NOR`)** | 2,535.24 | **0.5855** | 0.0243 | < 0.0001 | 0.9267 | 48 |

**Key Findings:**
* Removing the three high-leverage outliers increases the cross-sectional MPC estimate from **0.3918** to **0.5855** and improves model explanatory power ($R^2$) from **0.6879** to **0.9267**.

---

## Repository Structure
* `macroeconomic-regression-analysis.xlsx` — Complete workbook containing raw PWT data (`Data`), filtered 6-country panel (`Data (6)`), full Excel ANOVA/OLS outputs (`REG results`), 2020 cross-section (`CS_2020`), summary comparison tables (`Table 1 2`), and sheet documentation (`explanation`).
* `time_series_consumption.png` — Multi-panel scatter and OLS fit visualization across all six longitudinal economies.
* `cross_section_2020.png` — 2020 cross-country regression comparing full-sample vs. outlier-adjusted slopes.
