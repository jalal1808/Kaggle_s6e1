# Kaggle Playground Series S6E1 - Exam Score Prediction

This repository contains my submission code for the **Kaggle Playground Series Season 6, Episode 1**.

## Background

This competition marked my first time competing on Kaggle. My goal was to predict exam scores based on various student factors.

## Important Note

Unfortunately, due to some mismanagement of my workspace, I lost my best-performing code. The notebook included in this repository (`kaggle-s6e1.ipynb`) represents my **last submission's code**, not necessarily my highest scoring one.

## Project Structure

- `kaggle-s6e1.ipynb`: The Jupyter Notebook containing the data loading, feature engineering, model training (Ridge Regression and XGBoost), and submission generation.

## Methodology

The solution employs a **stacking ensemble** approach to predict exam scores:

1.  **Feature Engineering**:
    - **Transformations**: Log, Square Root, and Polynomial (Squared) transformations of numerical features.
    - **Interactions**: Multiplicative interactions between study hours, attendance, sleep, and ordinal variables.
    - **Ratios**: calculated ratios like Study/Sleep or Attendance/Study.
    - **Ordinal Encoding**: Mapped categorical variables (e.g., `sleep_quality`, `facility_rating`) to numeric values.
    - **Binning**: Created binned versions of continuous variables.

2.  **Model Architecture**:
    - **Level 1 (Ridge Regression)**: A Ridge Regression model is trained on the engineered features using 10-fold cross-validation. The out-of-fold (OOF) predictions and test set predictions are captured.
    - **Feature Augmentation**: The predictions from the Ridge Regression model are added as a new feature (`ridge_pred`) to the dataset.
    - **Level 2 (XGBoost Ensemble)**: An XGBoost Regressor is trained on the dataset (including the Ridge prediction feature).
      - **Ensembling**: To reduce variance, 3 separate XGBoost models are trained with different random seeds (`42`, `2024`, `2025`).
      - The final prediction is the average of these 3 models.

## Disclaimer

The code is preserved as-is from the competition to maintain the integrity of the submission history.
