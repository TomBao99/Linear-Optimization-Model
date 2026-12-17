# Loan Portfolio Allocation & Sensitivity Analysis (Linear Programming)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![OR-Tools](https://img.shields.io/badge/Solver-OR--Tools%20GLOP-green)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-orange)
![Domain](https://img.shields.io/badge/Domain-Financial%20Optimization-purple)

## Objective

Model and optimize annual return across four loan categories for **Fort Mitchell National Bank** using Linear Programming (`GLOP_LINEAR_PROGRAMMING`), subject to portfolio allocation rules and a **$10,000,000** lending limit, while testing sensitivity as the **Commercial loan return rate varies from 2% to 7%**.

## Key Results

| Metric | Value / Finding |
| :--- | :--- |
| **Optimal Annual Return** | **$460,000.00** (at 4% Commercial rate) |
| **Optimal Loan Allocation** | Commercial: **$5,500,000** · Mortgage: **$1,500,000** · Home Equity: **$1,000,000** · Unsecured: **$2,000,000** |
| **Mortgage Allocation Dual** | **-0.01** (1-unit increase in upper bound changes objective by -$0.01) |
| **Sensitivity Rate Range** | **2%–3%:** Flat ($432,500) · **3%–4%:** +$27,500/pt · **4%–7%:** +$55,000/pt (up to $625,000) |

## Model Formulation

- **Decision Variables ($x \ge 0$):** `Commercial`, `Mortgage`, `Home Equity`, `Unsecured`
- **Objective (Maximize):**
  $$\text{Max } Z = 0.04\,\text{Commercial} + 0.03\,\text{Mortgage} + 0.035\,\text{Home Equity} + 0.08\,\text{Unsecured}$$
- **Constraints:**
  - **Mortgage allocation:** $-0.15\,\text{Commercial} + 0.85\,\text{Mortgage} - 0.15\,\text{Home Equity} - 0.15\,\text{Unsecured} \ge 0.0$
  - **Home equity allocation:** $-0.10\,\text{Commercial} - 0.10\,\text{Mortgage} + 0.90\,\text{Home Equity} - 0.10\,\text{Unsecured} \ge 0.0$
  - **Unsecured allocation:** $-0.20\,\text{Commercial} - 0.20\,\text{Mortgage} - 0.20\,\text{Home Equity} + 0.80\,\text{Unsecured} \le 0.0$
  - **Total loans:** $\text{Commercial} + \text{Mortgage} + \text{Home Equity} + \text{Unsecured} \le 10,000,000$

## Sensitivity Analysis (Commercial Rate: 2% to 7%)

![Commercial Rate Sensitivity]([commercial_sensitivity.png](https://github.com/TomBao99/Linear-Optimization-Model/blob/ee1b39811c4ac3ac95035fa40ec6d5146c2b0359/commercial%20sensivity.png))

- From **2% to 3%**, the optimal objective value remains flat at **$432,500.00**.
- Moving from **3% to 4%** increases the optimal value at a rate of **$27,500** per percentage point (to **$460,000.00**).
- Beyond **4%** (up to **7%**), the optimal value increases at a rate of **$55,000** per percentage point, reaching **$625,000.00** at **7%**.

## Skills Demonstrated

- **Tools & Libraries:** Python, Google OR-Tools (`pywraplp` GLOP), `lptools`, `Matplotlib`
- **Quantitative Skills:** Linear Programming, Constraint & Dual/Shadow Price Analysis, Parametric Sensitivity Sweeps

## Conclusion

Linear programming and sensitivity analysis turn loan-mix decisions into a clear return and rate-risk roadmap—pinpointing a **$460,000** baseline annual return at a 4% commercial rate while quantifying how rate shifts above 4% accelerate gains up to **$625,000** at 7%.
