# Customer Churn Prediction

A machine learning project that predicts whether a telecom customer is likely to churn based on customer demographics, service usage, contract details, and billing information.

## Overview

Customer churn prediction is a **binary classification** problem. The goal is to identify customers who are likely to leave a telecom service so that retention strategies can be planned proactively.

The project uses the **Telco Customer Churn** dataset containing **7,043 customer records and 21 columns**.

## Machine Learning Workflow

1. Load and inspect the dataset
2. Perform exploratory data analysis (EDA)
3. Clean and preprocess the data
4. Encode categorical features
5. Handle class imbalance using **SMOTE (Synthetic Minority Over-sampling Technique)**
6. Split the data into training and testing sets
7. Train and compare classification models
8. Evaluate model performance using classification metrics and a confusion matrix

## Models Used

- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier

## Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost

## Repository Contents

- `CUSTOMER_CHURN.ipynb` — notebook containing data analysis, preprocessing, model training, and evaluation
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` — dataset used for the project

## Key Learning Outcomes

- Data preprocessing for real-world tabular data
- Handling categorical variables
- Handling imbalanced classification data
- Comparing multiple machine learning classifiers
- Evaluating classification models using appropriate metrics
- Understanding an end-to-end machine learning workflow

## How to Run

The notebook was created in Google Colab. Download or open `CUSTOMER_CHURN.ipynb` in Google Colab or Jupyter Notebook, keep the CSV dataset in the same working directory, and run the cells sequentially.
