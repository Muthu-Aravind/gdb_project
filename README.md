# Predicting GDP from Economic Indicators

**Project:** Udacity Data Science Blog Post Project  
**Author:** (Your Name) — replace with your name before submission  
**Date:** YYYY-MM-DD

## Motivation
This project demonstrates the CRISP-DM data science workflow by predicting a country's GDP (current US$) using common macroeconomic indicators. The aim is to identify the most important features, evaluate a model, and present a short scenario-driven prediction.

## Files
- `notebook.ipynb` — Jupyter notebook with full analysis (EDA, cleaning, modeling, scenario).
- `data/gdp_indicators.csv` — **Place your dataset here before running the notebook.**
- `images/` — folder for figures (optional).
- `README.md` — this file.
- `blog.md` — the public-facing blog post.

## Dataset (source)
Download country-year indicators from the World Bank Databank (https://data.worldbank.org/). Required columns (or adapt notebook variable names):
- `country`, `year`, `gdp_current_usd`, `population`, `inflation_rate`, `unemployment_rate`, `fdi_net_inflows`, `exports_percent_gdp`, `imports_percent_gdp`

You can either:
1. Download relevant indicators and combine into `data/gdp_indicators.csv`, or
2. Use your own cleaned CSV with comparable columns and place it at `data/gdp_indicators.csv`.

## How to run
1. Clone the repository.
2. Place dataset at `data/gdp_indicators.csv`.
3. Open `notebook.ipynb` and run all cells top-to-bottom in Jupyter (or JupyterLab).
4. The notebook trains models, prints RMSE/R² for baseline and Random Forest, displays feature importances, and runs a creative scenario.

## Reproducibility notes
- The notebook uses `RandomForestRegressor` (sklearn). It saves the trained model as `gdp_model_rf.joblib`.
- If running in a fresh environment install the required packages: `pandas numpy scikit-learn matplotlib seaborn joblib`.

## Acknowledgements / Plagiarism statement
- Data: World Bank Databank.
- Analysis: original work. If you used small snippets/examples from online references (for syntax), cite them here.
