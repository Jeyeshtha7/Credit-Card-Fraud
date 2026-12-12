
# Credit Card Fraud Detection Using Machine Learning

## Project Overview

This project develops a machine learning-based credit card fraud detection system to identify potentially fraudulent transactions from highly imbalanced financial transaction data.

The objective is to minimize fraudulent transactions going undetected while controlling false alerts that may inconvenience legitimate customers.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn
- XGBoost
- SHAP
- Jupyter Notebook

## Project Workflow

1. Data loading and exploratory data analysis.
2. Identification of class imbalance.
3. Stratified train, validation and test splitting.
4. Feature scaling using StandardScaler.
5. Baseline Logistic Regression model.
6. Class imbalance handling using class weighting, SMOTE and undersampling.
7. XGBoost classification with 5-fold stratified cross-validation.
8. Precision-recall analysis and threshold optimization.
9. SHAP-based model explainability.
10. Final evaluation on unseen test data.

## Models Compared

- Logistic Regression
- Class-Weighted Logistic Regression
- SMOTE + Logistic Regression
- Random Undersampling + Logistic Regression
- XGBoost

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Average Precision (PR-AUC)
- Confusion Matrix
- Estimated Business Cost

## Business Impact

The classification threshold is selected using an illustrative business cost assumption:

- Missed fraudulent transaction: ₹1,000
- False fraud alert: ₹100

This cost-sensitive approach helps balance fraud detection and unnecessary transaction alerts.

## Model Explainability

SHAP (SHapley Additive exPlanations) is used to identify important features and understand their contributions to fraud predictions.

## Project Structure

```text
Credit_Card_Fraud_Detection/
├── data/
├── notebooks/
├── outputs/
├── models/
├── README.md


## Results

Final model performance, comparison visualizations, confusion matrix and threshold analysis are documented in the outputs directory.

Actual evaluation metrics are reported after testing on the untouched test dataset.

## Disclaimer

This project is intended for educational and analytical purposes. It is not a production-ready banking fraud detection system.
