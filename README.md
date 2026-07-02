# Walmart Store Sales Analysis

## Overview
Analysis of weekly sales data across 45 Walmart stores from 2010–2012, covering exploratory 
data analysis and sales forecasting. The goal was to identify revenue drivers, seasonal patterns, 
store performance characteristics, and test the predictability of weekly sales.

## Dataset
- 6,435 records across 45 stores and ~143 weeks
- Features: weekly sales, holiday flag, temperature, fuel price, CPI, unemployment rate
- Source: [Kaggle - Walmart Store Sales](https://www.kaggle.com/datasets/yasserh/walmart-dataset)

## Notebooks
- `01_walmart_eda.ipynb` — exploratory data analysis answering 6 business questions
- `02_walmart_forecasting.ipynb` — time series forecasting using linear regression

## Key Findings
- Store 20 is the highest revenue generator — over 6x the revenue of the lowest performing store
- Holiday weeks drive a 7.8% average sales uplift
- December is consistently the strongest month across all three years
- Temperature has no meaningful impact on sales
- Higher unemployment areas show slightly lower sales ceilings
- Store 35 is the most volatile, Store 37 the most predictable
- Linear regression alone is insufficient for sales forecasting — seasonal patterns require 
  more sophisticated time series models such as Prophet or SARIMA

## Tools
Python, pandas, matplotlib, seaborn, scikit-learn

## Files
- `notebooks/01_walmart_eda.ipynb` — full EDA notebook
- `notebooks/02_walmart_forecasting.ipynb` — forecasting notebook
- `data/walmart_store_sales.csv` — raw dataset