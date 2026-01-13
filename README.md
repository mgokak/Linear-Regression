# Regression Analysis Projects (Simple, Multiple & Polynomial)

## Overview

This repository contains Jupyter Notebooks that focus on **regression analysis techniques**, starting from basic linear regression to more advanced polynomial regression. These notebooks are designed for emphasizing intuition, assumptions, and interpretation along with code implementation.

---

## Table of Contents

1. Installation  
2. Project Structure  
3. Simple Linear Regression  
4. Multiple Linear Regression  
5. Polynomial Regression  
6. Common Regression Metrics & Formulas

---

## Installation

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## Project Structure

- `SimpleLinearRegression.ipynb`
- `MultipleLinearRegression.ipynb`
- `PolynomialRegression.ipynb`

---

## Simple Linear Regression

**Model equation:**  
y = β₀ + β₁x

```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X, y)
y_pred = model.predict(X)
```
Models the relationship between one independent variable and one dependent variable.
- Assumes a straight-line relationship between variables.
- Easy to interpret:
    Slope shows how much the target changes when the feature increases by one unit.
- Best used when the relationship looks roughly linear and simple.

---

## Multiple Linear Regression

**Model equation:**  
y = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ

```python
model = LinearRegression()
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
```
Extends simple linear regression to multiple independent variables.
- Helps understand how several factors together affect the target variable.
- Each coefficient shows the effect of one feature while keeping others constant.
- Can suffer from multicollinearity when predictors are highly correlated.

---

## Polynomial Regression

**Model equation (degree 2):**  
y = β₀ + β₁x + β₂x²

```python
from sklearn.preprocessing import PolynomialFeatures

poly = PolynomialFeatures(degree=2)
X_poly = poly.fit_transform(X)
model.fit(X_poly, y)
```
Used when the relationship between variables is non-linear.
- Adds higher-degree terms (like x**2, x**3) to capture curves.
- Still a form of linear regression, but with transformed features.
- Can easily overfit if the degree is too high.

---

## Common Regression Metrics

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Mean Squared Error (MSE)
- Measures the average of squared errors between actual and predicted values.
- Penalizes large errors more heavily due to squaring.
- Lower MSE indicates better model performance.
- Sensitive to outliers.

Root Mean Squared Error (RMSE)
- Square root of MSE.
- Interpreted in the same units as the target variable, making it easier to understand.
- Like MSE, it penalizes larger errors more.
- Commonly used to compare regression models.

R-squared (R²)
- Represents the proportion of variance explained by the model.
- Ranges from 0 to 1:
    0 → model explains nothing
    1 → model explains everything
- Higher R² generally means a better fit.
- Does not always mean the model is good—can increase with irrelevant features.

```python
from sklearn.metrics import mean_squared_error, r2_score
```

---

## Author

**Manasa Vijayendra Gokak**  
Graduate Student – Data Science  
DePaul University
