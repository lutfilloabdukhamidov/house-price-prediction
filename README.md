# House Price Prediction — EDA & Linear Regression

## Overview
Exploratory data analysis and price prediction model built on the
Kaggle House Prices dataset (Ames, Iowa). The goal is to predict
residential home sale prices using structured tabular data.

## Key Findings (EDA)
- Dataset: 1,460 rows × 81 features
- Most homes sold between $100,000 – $200,000
- Top correlated features with SalePrice:
  - OverallQual (0.79) — overall material and finish quality
  - GrLivArea (0.71) — above ground living area
  - GarageCars (0.64) — garage capacity
  - YearBuilt (0.52) — year of construction

## Model
- Algorithm: Linear Regression (scikit-learn)
- Train/Test split: 80/20
- **R² Score: 0.82**

## Tech Stack
Python · Pandas · Scikit-learn · Matplotlib · Seaborn

## Files
- `main.ipynb` — full analysis and model