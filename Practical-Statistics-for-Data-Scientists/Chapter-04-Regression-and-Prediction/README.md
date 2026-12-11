# Chapter 4 – Regression and Prediction
**Overview**

This chapter introduces regression as a statistical method for describing relationships between a response variable and one or more predictors. It covers regression for explanation and prediction, model assessment, factor variables, regression diagnostics, and methods for representing nonlinear relationships.

**Learning Objectives**

After completing this chapter, students should be able to:
- Explain response and predictor variables.
- Fit and interpret simple and multiple linear regression.
- Understand fitted values, residuals, and least squares.
- Distinguish prediction from explanation.
- Assess model fit using residuals and validation methods.
- Explain cross-validation, model selection, and weighted regression.
- Use confidence intervals and prediction intervals appropriately.
- Understand categorical and ordered factor variables.
- Recognize correlated predictors, multicollinearity, and confounding.
- Interpret interactions and main effects.
- Identify outliers, influential values, heteroskedasticity, and nonlinearity.
- Describe polynomial regression, splines, and generalized additive models.

**Main Topics**

1. Simple Linear Regression
2. The Regression Equation, Fitted Values, and Residuals
3. Least Squares
4. Prediction Versus Explanation
5. Multiple Linear Regression
6. Assessing the Model
7. Cross-Validation
8. Model Selection and Stepwise Regression
9. Weighted Regression
10. Prediction and the Dangers of Extrapolation
11. Confidence and Prediction Intervals
12. Factor Variables, Dummy Variables, and Ordered Factors
13. Correlated Predictors and Multicollinearity
14. Confounding Variables
15. Interactions and Main Effects
16. Regression Diagnostics: Outliers and Influential Values
17. Heteroskedasticity, Non-Normality, and Correlated Errors
18. Partial Residual Plots and Nonlinearity
19. Polynomial and Spline Regression
20. Generalized Additive Models
**Python Implementation**

The notebook uses NumPy, Pandas, Matplotlib, Seaborn, Statsmodels, and scikit-learn. It demonstrates simple and multiple regression, categorical predictors, interactions, model-fit measures, residual diagnostics, prediction intervals, train-test evaluation, cross-validation, AIC model comparison, weighted least squares, influence diagnostics, heteroskedasticity testing, polynomial regression, and an optional GAM example.

Note: The practical examples use simulated data for learning and reproducibility. They are not presented as the original datasets from the book. The GAM example is optional and requires the pygam package.
Notebook
Chapter_04_Regression_and_Prediction.ipynb

The notebook includes theoretical explanations, Python implementations, code explanations, outputs, interpretations, analysis, and a conclusion.
Conclusion
Regression provides a foundation for describing statistical relationships and making predictions. Reliable use requires careful interpretation of coefficients, diagnostic checks, attention to model assumptions, and evaluation on data not used for fitting.
