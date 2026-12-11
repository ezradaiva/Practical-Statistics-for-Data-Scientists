# Chapter 5 – Classification

**Overview**

This chapter introduces classification, a supervised learning task used to predict categorical outcomes. It explains how models estimate class membership and how probability scores can be converted into decisions using a selected cutoff.

**Learning Objectives**

After completing this chapter, students should be able to:
- Explain classification and propensity scores.
- Describe and apply Naive Bayes.
- Explain discriminant analysis, covariance matrices, and Fisher's linear discriminant.
- Fit logistic regression and interpret logit coefficients and odds ratios.
- Explain logistic regression as a generalized linear model.
- Evaluate models using confusion matrices and classification metrics.
- Interpret precision, recall, specificity, ROC curves, AUC, and lift.
- Recognize the rare-class problem.
- Compare undersampling, oversampling, class weighting, and synthetic data generation.
- Apply cost-based classification and explore predicted probabilities.

**Main Topics**

1. Naive Bayes
2. Why Exact Bayesian Classification Is Impractical
3. The Naive Solution and Numeric Predictors
4. Discriminant Analysis
5. Covariance Matrix
6. Fisher's Linear Discriminant
7. Logistic Regression
8. Logistic Response Function and Logit
9. Logistic Regression and Generalized Linear Models
10. Predicted Values, Coefficients, and Odds Ratios
11. Assessing the Model
12. Confusion Matrix and the Rare Class Problem
13. Precision, Recall, and Specificity
14. ROC Curve, AUC, and Lift
15. Strategies for Imbalanced Data
16. Undersampling, Oversampling, and Up/Down Weighting
17. Data Generation
18. Cost-Based Classification
19. Exploring the Predictions
Python Implementation
The notebook uses NumPy, Pandas, Matplotlib, Seaborn, scikit-learn, and Statsmodels. It demonstrates Gaussian Naive Bayes, Linear Discriminant Analysis, logistic regression, a binomial GLM, classification metrics, ROC/AUC, lift, resampling, class weighting, synthetic minority examples, and cost-based thresholds.

**Note:** The practical examples use simulated data for learning and reproducibility. They are not presented as the original datasets from the book. Resampling and synthetic data generation are demonstrated on training data only; the test set remains unchanged for evaluation.

**Notebook**
Chapter_05_Classification.ipynb

The notebook includes theoretical explanations, Python implementations, code explanations, outputs, interpretations, analysis, and a conclusion.
Conclusion
Classification helps data scientists predict categorical outcomes and prioritize cases using estimated probabilities. Appropriate evaluation requires attention to class imbalance, threshold choice, error costs, and multiple performance measures rather than accuracy alone.
