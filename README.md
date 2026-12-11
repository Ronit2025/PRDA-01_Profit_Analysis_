# Startup Profit Analysis (Regression Project) - PRDA-01

Capstone 1, Certified Data Analyst program.

## Objective
Find out how **R&D**, **Administration** and **Marketing** spend affect a startup's **Profit**, and predict profit for two new startups.

## Dataset
- Source: MySQL database table `startup` (exported to `startup_data.csv`)
- 50 startups, 5 columns: `RD_Spend`, `Administration`, `Marketing_Spend`, `State`, `Profit`
- No missing values, no duplicates

## Tools
Python (pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels), Jupyter Notebook, Power BI

## Method
1. Loaded data from the database and saved a CSV copy
2. Checked data quality
3. Exploratory analysis (histograms, scatter plots, correlation heatmap, profit by state)
4. Multiple linear regression (80/20 train-test split) plus OLS for coefficients and p-values
5. Predicted profit for two given startups
6. Built a Power BI dashboard

## Key results
| Metric | Value |
|---|---|
| R-squared (all data) | 0.951 |
| Adjusted R-squared | 0.948 |
| Test-set R-squared | 0.90 |
| MAE / RMSE (test) | about 6,979 / 8,996 |

| Variable | Coefficient | p-value | Significant |
|---|---|---|---|
| RD_Spend | 0.806 | 0.000 | Yes |
| Administration | -0.027 | 0.602 | No |
| Marketing_Spend | 0.027 | 0.105 | No (5% level) |

**Predictions**

| RD_Spend | Administration | Marketing_Spend | Predicted Profit |
|---|---|---|---|
| 21,892.92 | 81,910.77 | 164,270.70 | 70,037.90 |
| 23,940.93 | 96,489.63 | 137,001.10 | 70,554.57 |

## Insights
- R&D spend is the main driver of profit (correlation 0.97).
- Administration and Marketing are not statistically significant once R&D is included.
- R&D and Marketing are correlated (0.72), so their separate effects are hard to separate.

## Limitations
Only 50 startups; regression shows association, not causation; errors are larger for the lowest-profit startups.

## Repository contents
- `src/` - analysis code (`profit_analysis.ipynb` notebook, `profit_analysis.py`)
- `data/` - `startup_data.csv` (dataset) and `predictions.csv` (predicted profits)
- `outputs/` - charts (`scatter.png`, `heatmap.png`, `model_fit.png`) and `regression_output.txt` (OLS summary)
- `dashboard/` - Power BI file (`.pbix`) and dashboard screenshots
- `presentation/` - `Startup_Profit_Analysis.pptx`
- `reports/` - `Profit_Analysis_Report.docx`

## Note
Database credentials are not included in this repository.
