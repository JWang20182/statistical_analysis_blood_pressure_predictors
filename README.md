# Blood Pressure Analysis Dashboard

This repository contains a statistical analysis and dashboard project examining factors associated with **systolic blood pressure** using NHANES-based data.

## Project Overview

The project tests whether systolic blood pressure is associated with:

- diastolic blood pressure
- glycohemoglobin (HbA1c)
- age
- gender

The work includes data cleaning, exploratory analysis, linear regression modeling, model diagnostics, prediction error evaluation, and dashboard-style presentation of results.

## Files

- `Blog1(1).qmd` — Quarto source file for the written report
- `Blog1(1).html` — rendered HTML report
- `Dashboard4(1).qmd` — Quarto source file for the dashboard
- `Dashboard4(1).html` — rendered HTML dashboard

## Folders

- `data/` — project data files
- `blog/` — supporting report assets
- `Dashboard4(1)_files/` — rendered dashboard assets
- `Dashboard4--1-_files/` — additional rendered assets

## Methods

The analysis workflow includes:

- data ingestion and cleaning
- exploratory data summaries and visualizations
- training/test split
- outcome transformation assessment
- multiple linear regression models
- model comparison using R², adjusted R², AIC, BIC, and ANOVA
- regression assumption checks
- prediction error comparison using MAPE, RMSPE, max error, and median absolute prediction error

## Main Result

Among the candidate models, the model including **diastolic blood pressure, age, HbA1c, and gender** performed best overall in terms of fit quality and prediction accuracy.

## Tools Used

- **R**
- **Quarto**

## Notes

This repository is shared as a portfolio example of:

- statistical modeling
- regression diagnostics
- predictive model evaluation
- dashboard/report development in Quarto