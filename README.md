# B2B SaaS Churn Analysis
### Data Science for Finance Portfolio Project

![Python](https://img.shields.io/badge/Python-3.9-blue)
![XGBoost](https://img.shields.io/badge/XGBoost-2.1-orange)
![SHAP](https://img.shields.io/badge/SHAP-Explainability-green)

## Overview
End-to-end churn analysis on a synthetic B2B SaaS dataset (20,000 accounts).  
Covers exploratory analysis, financial risk quantification, and predictive modeling.

## Business Questions
- Which customers are most likely to churn?
- What is the financial impact of churn on ARR?
- Which behavioral signals predict churn earliest?
- How do we prioritize retention by revenue risk?

## Project Structure
| Section | Focus |
|---|---|
| 1 | Data Loading & Validation |
| 2 | Univariate Analysis |
| 3 | Bivariate Analysis — Features vs Churn |
| 4 | Segmentation Analysis |
| 5 | Financial Risk Analysis (ARR, NRR, Revenue Churn) |
| 6 | Cohort & Retention Analysis |
| 7 | ML — Logistic Regression & Random Forest |
| 8 | XGBoost + SHAP Explainability |
| 9 | Threshold Optimization — Business Cost Matrix |
| 10 | Executive Summary |

## Key Results
- **Logo churn rate:** ~23% | **Revenue churn rate:** calculated separately
- **Best model:** XGBoost (ROC-AUC ~0.80+)
- **Top churn drivers** identified via SHAP: feature usage rate, utilization, NPS
- **Threshold optimization** based on asymmetric business costs (lost ARR vs retention spend)

## Finance-Specific Analysis
- ARR at risk by segment
- Net Revenue Retention (NRR) by company size and plan
- Revenue churn vs logo churn comparison
- Cohort retention heatmap (acquisition quarter × customer tenure)


## Tech Stack
- Python, pandas, numpy
- matplotlib, seaborn
- scikit-learn
- XGBoost
- SHAP

## Dataset
Synthetic B2B SaaS dataset — 20,000 customer accounts, 51 features.  
Generated with realistic churn logic including seasonality, renewal timing, and competitor signals.

## Important Note on Leakage
Variables such as `health_score`, `churn_probability`, and `revenue_at_risk` are excluded from model training — they are business-facing KPIs derived from the same signals that drive churn, not valid predictive features.
