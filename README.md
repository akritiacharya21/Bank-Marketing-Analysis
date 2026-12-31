# Bank Marketing Data Analysis

A predictive modeling project in R analyzing **45,211 customer records (17 variables)** from Portuguese bank marketing campaigns to understand factors associated with term-deposit subscriptions.

## Project Overview
- **Goal:** Explore demographic and campaign variables, address data distributions, outliers, and class imbalance in term-deposit subscription outcomes, and compare logistic regression models for predicting likely subscribers.
- **Institution / Course:** Meredith College — DS 310 (Spring 2026)
- **Tools & Packages:** R, RStudio, `tidyverse`, `ggplot2`, `broom`, `yardstick`, `pROC`

## Methodology
1. **Exploratory Data Analysis (EDA):** Examined variable distributions, outliers, and class imbalance across customer demographics and campaign features (such as age, account balance, call duration, and job category).
2. **Modeling:** Built and compared four logistic regression models using AIC selection on an 80/20 train/test split.
3. **Evaluation:** Evaluated classification performance and prediction trade-offs using confusion matrices and ROC/AUC analysis.

## Repository Structure
- `analysis/Bank_Marketing_Analysis.Rmd` — Full R Markdown analysis and modeling code
- `Data/bank-full.csv` — Portuguese bank marketing campaign dataset (45,211 observations, 17 variables)
- `Report/bank_marketing_presentation.pptx` — Final project presentation slides
