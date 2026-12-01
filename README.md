# Global-climate-indicators-regression-analysis
Regression modelling, year-coding diagnostics, and polynomial model selection on Global Climate Indicators (2000–2020).

# Global Climate Indicators Analysis (2000–2020)

Statistical modeling and trend evaluation of global climate indicators from **2000 to 2020**, examining variable relationships, year-coding effects in regression, and polynomial model selection using the bias-variance tradeoff.

---

## 1. What the Experiment Was About

Using annual global sea level observations from **2000 to 2020** (`n = 21` years) with coded calendar years (`t = 0` for 2000 through `t = 20` for 2020), this experiment tested four polynomial regression specifications to model how **Sea Level Rise (`Sea_Level_Rise_mm`)** progressed over the two-decade period:

![image](gd1.png)

Each specification was evaluated using **MAE** (Mean Absolute Error), **MSE** (Mean Squared Error), and **RMSE** (Root Mean Squared Error) to balance model accuracy against parameter complexity (the bias-variance tradeoff).

---
![image](gd2.png)
![image](gd4.png)

## 2. Model Evaluation Summary

| Model Specification | MAE (mm) | MSE (mm²) | RMSE (mm) |
| :--- | :--- | :--- | :--- |
| **Polynomial Degree 1 (Linear)** | `2.0343` | `5.0822` | `2.2544` |
| **Polynomial Degree 2 (Quadratic)** | `0.4369` | `0.3107` | `0.5574` |
| **Polynomial Degree 3 (Cubic)** | `0.3730` | `0.2116` | `0.4600` |
| **Polynomial Degree 4 (Quartic)** | `0.2555` | `0.0978` | `0.3128` |

---

## 3. Final Conclusions

- **Sea Level Rise Accelerated Between 2000 and 2020:** A simple linear trend (`RMSE = 2.2544 mm`, `MAE = 2.0343 mm`) underfits the data because global sea levels rose at an accelerating pace rather than a constant yearly increment.
- **Quadratic Model Provides the Best Fit:** Introducing a quadratic term (**Degree 2**) captures the underlying curvature and reduces prediction error by roughly **75%** (`RMSE` drops from `2.2544 mm` to `0.5574 mm`; `MAE` drops from `2.0343 mm` to `0.4369 mm`).
- **Higher-Degree Polynomials Add Unnecessary Complexity:** Although **Degree 3** (`RMSE = 0.4600 mm`) and **Degree 4** (`RMSE = 0.3128 mm`) yield slightly smaller in-sample errors, the gains are marginal compared to the jump from Degree 1 to Degree 2. On a 21-year series, the **Degree 2 (Quadratic)** specification offers the most reliable, generalizable representation of sea level acceleration without overfitting.

