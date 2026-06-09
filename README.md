# Telco Customer Churn Prediction

This project predicts customer churn using the Telco Customer Churn dataset, comparing 11 machine learning models with hyperparameter tuning.

## Project Goal
Identify customers likely to churn and find the best ML model — balancing overall accuracy vs. recall for churn detection.

## Model Results

| Model | Accuracy | ROC-AUC | Precision | Recall | F1-Score |
|---|---|---|---|---|---|
| Logistic Regression | 0.804 | 0.841 | 0.66 | 0.54 | 0.59 |
| Balanced Logistic Regression | 0.738 | 0.840 | 0.50 | 0.78 | 0.61 |
| Random Forest | 0.783 | 0.817 | 0.58 | 0.64 | 0.61 |
| XGBoost | 0.802 | 0.834 | 0.66 | 0.53 | 0.59 |
| Balanced XGBoost | 0.758 | 0.831 | 0.53 | 0.78 | 0.63 |
| LightGBM | 0.797 | 0.820 | 0.65 | 0.52 | 0.58 |
| Balanced LightGBM | 0.751 | 0.822 | 0.52 | 0.71 | 0.60 |
| CatBoost | 0.808 | 0.834 | 0.68 | 0.53 | 0.60 |
| Balanced CatBoost | 0.757 | 0.833 | 0.53 | 0.76 | 0.62 |
| **Tuned CatBoost** | **0.814** | **0.841** | **0.70** | **0.52** | **0.60** |
| **Tuned Balanced XGBoost** | **0.743** | **0.836** | **0.51** | **0.80** | **0.62** |

> Accuracy alone is misleading due to class imbalance (~27% churn rate). Models were evaluated on the churn class using Precision, Recall, F1-Score, and ROC-AUC.

## Final Models

**Best Overall Model: Tuned CatBoost**
- ROC-AUC: 0.841 — best discrimination between churners and non-churners
- Precision: 0.70 — 70% of predicted churners are actual churners

**Best Recall Model: Tuned Balanced XGBoost**
- Recall: 0.80 — detects 80% of all churners (minimizes missed customers)
- Preferred when the cost of missing a churner is high (revenue loss, campaign planning)

## Key Insights
- Customers with month-to-month contracts were most likely to churn
- Fiber optic users showed higher churn rates than DSL users
- Customers without online security and tech support churned more
- Shorter tenure = higher churn risk
- Electronic check users had elevated churn rates

## Project Steps
- Data loading, cleaning & preprocessing
- Exploratory Data Analysis (EDA)
- Feature encoding & class imbalance handling
- Training 11 models with hyperparameter tuning
- Final model comparison and selection

## Technologies
- Python, Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn, XGBoost, LightGBM, CatBoost
