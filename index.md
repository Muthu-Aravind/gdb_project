---
title: "What Really Moves a Country’s GDP? A Data Story"
---

# What Really Moves a Country’s GDP? A Data Story

GDP is a number everyone hears about, but what truly drives the size of a country’s economy?  
For this project, I used open data from the World Bank and built a simple machine learning model to explore which economic indicators matter the most for predicting GDP (current US$).

The aim of the project was not to build a perfect forecasting model.  
Instead, the goal was to draw meaningful, easy-to-understand insights that help explain **why some countries grow faster than others**.  

---

## 🔍 Key Insight #1 — Exports and Foreign Investment Matter the Most

From the model’s feature importance results, two indicators consistently came out on top:

- **Exports (% of GDP)**  
- **Foreign Direct Investment (FDI) net inflows**

Countries that export more and attract international investment tend to have stronger and larger economies.  
This makes sense—trade opens markets, while investment brings capital, jobs, and technology.

These variables had noticeably stronger influence compared to inflation or unemployment.

---

## 📊 Key Insight #2 — The Model Predicts GDP Reasonably Well

A Random Forest Regressor performed the best in this project.  
I evaluated the model using:

- **RMSE** on log-transformed GDP  
- **R² score**  

The model performed well enough to give meaningful comparisons and insights, even though it’s not a tool for forecasting precise future GDP.

---

## 🌍 Creative Scenario — What Happens If Exports Increase?

To make the project more interesting, I ran a “what-if” scenario:

> **If a country increases its exports by 10%, how much does its GDP change?**

The model predicted a notable increase in GDP for a typical country in the dataset.  
This shows how even a simple ML model can provide an intuitive way to explore policy-related questions.

---

## ⚠️ Limitations (Important for Interpretation)

- Economic shocks (e.g., pandemics, wars) are not modeled.  
- GDP relationships can vary between countries; the model doesn’t capture deep structural differences.  
- **Correlation ≠ causation.**  
  The model shows relationships, not reasons.

---

## 📁 Want to See the Full Code?

The complete analysis, notebook, dataset, CRISP-DM workflow, and model training steps are available here:

👉 **GitHub Repository:**  
https://github.com/Muthu-Aravind/gdb_project

---

## 🏁 Summary

This project demonstrates how open data and simple machine learning techniques can turn complex economic indicators into easy-to-grasp insights.

Even non-technical readers can understand:
- what drives GDP,  
- how strongly these indicators matter,  
- and how scenario-based thinking helps explore possible outcomes.

A small project, but a powerful example of how data science can make economics more accessible.

---

*© Muthu Aravind — 2025*
