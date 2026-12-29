# Multilinear Regression — Housing Price Prediction (RFE and Backward Elimination)
**Author:** Sohely Das | The Manhattan Project | Project 1

## Problem statement
Estimate house prices with a parsimonious multiple linear regression model using RFE, p-value elimination and VIF checks.

## Workflow
Data audit, leakage-safe train/test split, EDA, binary/dummy encoding, fold-local MinMax scaling, five-fold CV feature-count tuning, statsmodels OLS, backward elimination, residual diagnostics, held-out evaluation, raw-unit equation and reusable inference.

## Actual findings
- Dataset: 545 properties, 436 training and 109 test.
- Initial encoded predictors: 13; optimal initial RFE count by CV: 12; retained after backward elimination: 10.
- Final features: area, bathrooms, stories, parking, mainroad, basement, hotwaterheating, airconditioning, prefarea, furnishing_unfurnished.
- Final test R²: 0.6480; MAE: 981,869.03; RMSE: 1,333,822.91 (original price units).
- Lowest held-out RMSE benchmark: RFE only, 1,319,171.06. The assignment model is the combined RFE + backward method, not chosen using test performance.
- Jarque–Bera p = 1.304e-48; Breusch–Pagan p = 2.132e-08. Assumptions require caution, not proven by tests.
- Sample house estimate: 7,520,066.98.

## Recommendations and limitations
- Analyze area, amenities and furnishing effects jointly rather than using a simple average price.
- Use residual analysis and robust uncertainty estimates; investigate expensive homes and non-linear effects.
- Add richer location, transaction-date and property-condition variables in future studies.
- Coefficients are conditional associations, not causal effects. The small historical dataset has no location/time details and unknown currency; the model is educational, not a professional valuation.

## Reproduce
Open Multilinear_Regression_RFE_Backward_Elimination.ipynb in Google Colab, upload Housing.csv and choose Runtime > Run all. The notebook regenerates tables and graphs. Dependencies: pandas, numpy, matplotlib, seaborn, scikit-learn, statsmodels.
