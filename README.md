Linear Regression is a statistical method to model the relationship between two numerical variables by fitting a linear equation to the observed data. This calibrated line serves as a predictive model to forecast future outcomes based on input features.


# -Linear-models

1: Simple Linear Regression

2: Multiple Linear Regression

3: Polynomial Regression

4: Ridge and Lasso Regression

5: Elastic Net and model comparison


# 1: Simple Linear Regression

Simple Linear Regression is a supervised machine learning algorithm used to predict a continuous numerical value using one independent variable.

Examples:
- Predict salary based on years of experience.
- Predict house price based on house area.
- Predict sales based on advertising expenditure.
- Predict electricity consumption based on temperature.

What is simple linear regression, and what is its equation?
SLR models the straight-line relationship between one independent feature (X) and one continuous dependent target (Y): Ŷ = β₀ + β₁ X, where β₀ is the intercept and β₁ is the slope.

What is heteroscedasticity, and how do you spot and fix it?
Heteroscedasticity means the spread of residuals changes with X (often seen as a cone or funnel shape in a residual plot). You can transform Y (such as taking a log), use weighted/robust standard errors, or switch to a non-linear model.

Why is SLR sensitive to outliers?
Because OLS squares the errors, large residuals get heavily weighted and can pull the slope and intercept toward the outlier. You can inspect points with residual/leverage plots, cap or transform values if appropriate, or use robust regression.





