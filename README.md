# Task 14 – Model Comparison & Best Model Selection

## Objective
Compare multiple machine learning models and select the best performing one.

## Dataset
Breast Cancer Dataset (sklearn)

## Models Used
- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score

## Outcome
Random Forest showed the best generalization and performance.
The trained model is saved as `best_model.pkl`.

## Tools
Python, Scikit-learn, Pandas, Matplotlib

## Methodology Fix Note
- `Model_Comparison_.ipynb` was updated to perform `train_test_split` **before** fitting `StandardScaler` (`fit_transform` on `X_train` only, `transform` on `X_test`) to prevent test-set data leakage.
- Re-run all cells locally to refresh the printed comparison metrics and saved `best_model.pkl`.
- Completed as part of the Elevate Labs AI & ML Internship (guided learning assignment).
