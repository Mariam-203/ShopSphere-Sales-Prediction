# ShopSphere – Sales Prediction & Regression Analysis

## Overview
This project explores the relationship between discount rates and product sales using regression techniques. It focuses on implementing Linear Regression from scratch, comparing polynomial models, and evaluating model performance to identify the most suitable approach for sales prediction.

## My Work

### Task 1 – Linear Regression with Gradient Descent
- Implemented Linear Regression from scratch using Gradient Descent.
- Calculated Mean Squared Error (MSE) and updated model parameters using their gradients.
- Tracked and visualized loss convergence over 20,000 iterations.
- Compared the learned weights and bias with Scikit-learn's Linear Regression implementation.
- Verified that both implementations produced nearly identical parameters.

### Task 2 – Polynomial Regression
- Built Polynomial Regression models with degrees 1, 2, 4, and 9.
- Evaluated each model using:
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
  - R² Score
- Compared model flexibility and investigated the risk of overfitting.

### Task 3 – Ridge Regression & Model Selection
- Split the data into training and testing sets.
- Applied polynomial feature transformation and Standard Scaling.
- Trained degree-9 Ridge Regression models using alpha values of 0.1, 1, and 10.
- Compared training and testing performance.
- Evaluated the effect of regularization and the bias-variance tradeoff.
- Compared Ridge models against a simple Linear Regression baseline.

## Final Findings
The degree-9 Ridge models performed poorly on the test set. A simple degree-1 Linear Regression model achieved a test R² of approximately 0.82 and MAE of approximately 9.

**Final Recommendation:** Use the simpler Linear Regression model for this dataset rather than the degree-9 Ridge models.

## Technologies & Concepts
- Python, NumPy, Pandas, Matplotlib
- Scikit-learn
- Gradient Descent
- Linear and Polynomial Regression
- Ridge Regularization
- Standard Scaling
- Regression Evaluation Metrics
- Overfitting and Bias-Variance Tradeoff

## How to Run
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Run the cells sequentially.
3. Review the model comparisons, evaluation metrics, and visualizations.

## Author
**[Mariam Helal](https://github.com/Mariam-203)**

---
*An educational machine learning project focused on regression implementation, model evaluation, and model selection.*
