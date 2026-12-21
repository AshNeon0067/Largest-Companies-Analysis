# Largest Companies Analysis & Visualization

[![Validate ML Notebook](https://github.com/AshNeon0067/Largest-Companies-Analysis/actions/workflows/validate-notebook.yml/badge.svg)](https://github.com/AshNeon0067/Largest-Companies-Analysis/actions/workflows/validate-notebook.yml)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AshNeon0067/Largest-Companies-Analysis/blob/main/Largest_Companies_Analysis.ipynb)

End-to-end Data Science Life Cycle (DSLC) analysis, machine learning modeling, and interactive business intelligence dashboard across 2,001 global enterprises.

## Power BI Dashboard

An interactive executive summary built in Power BI Desktop using a custom **Matcha & Ink** light-mode JSON theme.

![Global Companies Overview Dashboard](dashboard-overview.png)

* **KPIs:** Unified Card (new) displaying Total Revenue (`$51,703.19B`), Total Profit (`$4,499.55B`), Profit Margin (`8.70%`), and Total Companies (`2,001`).
* **Visuals:** Top 20 Industries Treemap and a scrollable Company Financial Matrix with conditional formatting on `Profit Margin %` (terracotta for losses, forest green for profits).
* **Slicer:** Interactive Country filter.

## Model Benchmarks (Target: Market Value)
| Model | R² Score | MAE | RMSE |
| :--- | :---: | :---: | :---: |
| **Random Forest Regressor** | **0.78** | 26.49 | 84.05 |
| **Linear Regression** | **0.69** | 26.30 | 50.36 |
| **KNN Regressor ($k=5$)** | **0.64** | 21.97 | 54.30 |

## Files
- `Largest_Companies_Analysis.ipynb` — Complete notebook with separate cells for 10 EDA queries, 10 visualizations, and 3 regression models.
- `Largest-Companies.csv` — Offline-ready dataset (2,001 rows, 12 columns, values in USD Billions).
- `Largest-Companies.pbix` — Interactive Power BI Desktop dashboard.
- `matcha-ink-light.json` — Custom Power BI light-mode theme ("Matcha & Ink").
- `dashboard-overview.png` — Preview screenshot of the Overview dashboard page.
