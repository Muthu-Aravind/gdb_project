# What Really Moves a Country's GDP? A Data Story

GDP is a headline number everyone notices — but what actually drives it? I used public economic indicators (population, inflation, unemployment, foreign investment, and trade) to build a simple machine learning model that predicts GDP (current US$). My goal was not to make perfect forecasts, but to uncover which features matter most and to show how a short “what-if” scenario can be useful for non-technical readers.

**Key takeaways**
- **Top drivers.** Exports and foreign direct investment (FDI) emerged as among the most influential features for predicting GDP. That aligns with common sense: countries that export more relative to their economy and attract investment tend to have larger economies.
- **Model performance.** I used a Random Forest model and reported RMSE and R² in the full analysis. The model performs well enough to compare scenarios and highlight drivers, but it’s not a short-term forecasting engine.
- **A practical scenario.** A “what-if” experiment showed that increasing exports by 10% for a typical country in the data results in a noticeable GDP uplift. This kind of insight helps policymakers and business leaders think about the potential impact of trade and investment decisions.
- **Limitations.** Models can’t capture everything. This analysis doesn’t fully account for shocks (pandemics, wars), policy differences, or institutional factors. Correlation does not imply causation — the model highlights relationships that deserve further study.

If you want the full reproducible code, visualizations, and step-by-step analysis, check the GitHub repo (link). You can re-run the notebook, swap in your own country data, and test other scenarios. Data science can turn public numbers into accessible stories — and this project is a small example of that.
