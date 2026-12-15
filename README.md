# Do Machine Learning Models Beat Classical Benchmarks at Forecasting U.S. Recessions, Output, and Inflation?

**Author:** Dolat (MS in Data Science and Quantitative Economics, Fordham University)
**Course:** CISC 5800 Machine Learning, Fall 2026 (Faculty Advisor: Professor Juntao Chen)

## Project summary

This project tests whether machine learning models forecast U.S. macroeconomic outcomes better than simple classical benchmarks, using strict out-of-sample (expanding window) evaluation.

**Targets**
- Recession onset within 3 and 6 months (NBER dates)
- Real GDP growth, 1, 2 and 4 quarters ahead (annualized q/q)
- CPI inflation, 1, 3, 6 and 12 months ahead (annualized)

**Models:** ridge, lasso, elastic net, random forest, XGBoost, against an AR model, the historical mean, a yield-curve probit and the base rate.

**Evaluation:** forecasts start in 1975 (headline window 1985 onward), relative RMSE and MAE versus AR, Diebold-Mariano and Clark-West tests, AUC and Brier score for recessions, SHAP for interpretation. Robustness: real-time data vintages, time-aware hyperparameter tuning, sub-periods, results excluding 2019-2020 origins, 8 alternative recession-classifier settings, and a multiple-testing count.

## Main findings

- **CPI:** lasso and elastic net beat AR by about 5% at 1 month; random forest and XGBoost by about 10% at 6 and 12 months (1985 onward). The long-horizon gains are concentrated in 2008-2019 and are weak in real time and without 2019-2020.
- **GDP:** random forest cuts RMSE by about 14-16% one quarter ahead. Much of the gain comes from 1975-84 and 2020, and nothing beats AR at 4 quarters.
- **Recessions:** the yield-curve probit ranks risk better (higher AUC) than every ML classifier. ML models have lower Brier scores, mostly because they shrink toward the base rate.
- **Overall:** only 19 of 105 Diebold-Mariano tests are significant at 10%, and most sit in two places. ML is a useful complement to simple benchmarks, not a replacement.

![Relative RMSE heatmap](results/figures/fig_heatmap.png)

## Repository structure

```
notebooks/   Dolat_ML_Project.ipynb   full analysis (Google Colab)
data/        raw and processed data (see data/README.md)
results/     predictions, tables, figures
requirements.txt
```

## How to reproduce

1. Open `notebooks/Dolat_ML_Project.ipynb` in Google Colab.
2. Get a free FRED API key at https://fred.stlouisfed.org/docs/api/api_key.html and save it in Colab Secrets as `FRED_API_KEY`.
3. Download FRED-MD and FRED-QD (2026-10 vintage) into your Drive working folder (see `data/README.md`). The notebook uses `/content/drive/MyDrive/macro-forecast` as its working folder, so change that path if yours differs.
4. Run the notebook from top to bottom. The full run takes a while because of the expanding-window refits and the real-time and tuning sections.

To run locally instead, `pip install -r requirements.txt`, replace the Colab-specific cells (Drive mount and `google.colab.userdata`) with local paths and an environment variable for the key.

## AI use disclosure

I used Claude (Anthropic) as a coding assistant for debugging and structuring Python code, and to help understand the output results. I designed the research question, performed all experiments in my own Colab notebook, and verified all reported results against those outputs. The report, presentation, and all other material are my own work.

## Limitations

Only six recessions fall in the out-of-sample period (four after 1985), NBER dates are not known in real time, the real-time sample is short (18-29 quarters), tuning grids are small, and SHAP values describe association, not causation. See Section VII of the final report (submitted separately on Blackboard).

## References

The full reference list is in the final report, which is submitted separately on Blackboard.
