# Telco Customer Churn Prediction

This project focuses on predicting customer churn using the Telco Customer Churn dataset.

## Project Goal
The aim of this project is to identify customers who are likely to churn and compare different machine learning models to find the most suitable solution.

## Project Steps
- Data loading and inspection
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature encoding
- Model training and evaluation
- Class imbalance handling
- Hyperparameter tuning
- Final model comparison

## Main Insights
- Customers with month-to-month contracts were more likely to churn
- Fiber optic users showed higher churn rates
- Customers without online security and tech support had higher churn
- Customers with shorter tenure were more likely to leave
- Electronic check users had higher churn rates

## Models Used
- Logistic Regression
- Random Forest
- XGBoost
- LightGBM
- CatBoost

## Best Models
- **Best overall model:** Tuned CatBoost
- **Best recall-oriented model:** Tuned Balanced XGBoost

## Results
- **Tuned CatBoost** achieved the best overall balanced performance
- **Tuned Balanced XGBoost** achieved the highest recall for churn customers

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost