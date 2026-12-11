# Practical Statistics for Data Scientists

Reproduction and study notes based on *Practical Statistics for Data Scientists: 50+ Essential Concepts Using R and Python* (Second Edition) by Peter Bruce, Andrew Bruce, and Peter Gedeck, published by O'Reilly Media (2020).

## Project objective
This repository accompanies an individual enrichment assignment. It organizes chapter-by-chapter Python implementations, theoretical explanations, code walkthroughs, outputs, interpretation, and conclusions.

## Contents

| Chapter | Topic | Notebook |
|---|---|---|
| 1 | Exploratory Data Analysis | `Introduces structured data types and the first step of any data project: summarizing and visualizing data. Covers estimates of location (mean, trimmed mean, median), estimates of variability (standard deviation, IQR, MAD), data distributions (histograms, boxplots, density plots), binary/categorical data, correlation, and exploring two or more variables.` |
| 2 | Data and Sampling Distributions | `Explains why sampling matters even in the era of big data. Covers random sampling and bias, selection bias, regression to the mean, the sampling distribution of a statistic, the central limit theorem, the bootstrap, confidence intervals, and common distributions (normal, t, binomial, chi-square, F, Poisson, exponential, Weibull).` |
| 3 | Statistical Experiments and Significance Testing | `Focuses on designing experiments and testing hypotheses. Covers A/B testing, null and alternative hypotheses, resampling/permutation tests, p-values and their pitfalls, t-tests, multiple testing, degrees of freedom, ANOVA, chi-square tests, multi-arm bandits, and power and sample size.` |
| 4 | Regression and Prediction | `Covers simple and multiple linear regression, model assessment (RMSE, R², t-statistics), cross-validation, model selection and stepwise regression, factor (dummy) variables, interpreting coefficients, confounding and interactions, regression diagnostics (outliers, influential values, heteroskedasticity), and polynomial and spline regression.` |
| 5 | Classification | `Introduces methods for predicting categorical outcomes: Naive Bayes, discriminant analysis, and logistic regression. Covers model evaluation with confusion matrices, precision, recall, ROC curves, and AUC, as well as strategies for imbalanced data (undersampling, oversampling, SMOTE).` |
| 6 | Statistical Machine Learning | `Covers data-driven predictive methods: K-Nearest Neighbors, decision trees, and ensemble methods including bagging, random forests, and boosting (XGBoost). Discusses hyperparameter tuning, regularization, and avoiding overfitting.` |
| 7 | Unsupervised Learning | `Explores finding structure in data without labeled outcomes. Covers Principal Component Analysis (PCA), correspondence analysis, K-means clustering, hierarchical clustering, model-based clustering (Gaussian mixture models), and scaling and handling categorical variables.` |

## Environment
The notebooks are designed to run in **Google Colab** with Python. Each notebook will contain its own imports and any data-loading instructions needed for that chapter.

Optional local installation:

```bash
pip install -r requirements.txt
```

## Notebook format
Each chapter notebook follows this structure:
1. Introduction and learning objectives
2. Theoretical explanation
3. Python implementation
4. Code explanation
5. Output and visualization
6. Analysis and interpretation
7. Chapter summary and conclusion

## How to use in Google Colab
1. Open [Google Colab](https://colab.research.google.com/).
2. Choose **File → Upload notebook** and upload a chapter `.ipynb` file, or open the notebook from GitHub.
3. Run cells from top to bottom.
4. Save changes back to GitHub using **File → Save a copy in GitHub** (or download the notebook and commit it through GitHub).

## Reference
Bruce, P., Bruce, A., & Gedeck, P. (2020). *Practical Statistics for Data Scientists: 50+ Essential Concepts Using R and Python* (2nd ed.). O'Reilly Media.

This repository is an educational study and code-reproduction project. Explanations are written in the student's own words; code is implemented and annotated for learning. The book remains the intellectual property of its authors and publisher.
