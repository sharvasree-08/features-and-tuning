# Features and Hyperparameter Tuning

## Project Overview
This project improves a machine learning model using feature engineering and hyperparameter tuning on the Iris dataset.

## Dataset
The Iris dataset contains four original features:
- Sepal length
- Sepal width
- Petal length
- Petal width

## Feature Engineering
Two new features were created:
1. Petal Area = Petal Length × Petal Width
2. Sepal Area = Sepal Length × Sepal Width

## Model Improvement
- Baseline Model: Dummy Classifier
- Improved Model: Random Forest Classifier
- Hyperparameter tuning: GridSearchCV
- Validation: 5-Fold Stratified Cross-Validation

## Evaluation
The model performance was evaluated using accuracy scores.

The notebook compares the baseline model accuracy with the improved model accuracy.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab

## How to Run
1. Download the notebook.
2. Open it in Google Colab.
3. Run all cells from top to bottom.

## Conclusion
Feature engineering and hyperparameter tuning were used to improve the machine learning model and evaluate its performance using cross-validation.
