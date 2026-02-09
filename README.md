# Customer Churn Prediction using Machine Learning

## Project Overview
Customer churn is a critical problem for telecom companies because losing customers directly impacts revenue.  
This project builds machine learning models to predict whether a customer is likely to churn based on demographic, billing, and service usage information.

The goal of this project is to:
- Identify customers at high risk of churn
- Understand which factors influence churn
- Compare different machine learning models

---

## Dataset
Dataset used: **Telco Customer Churn Dataset**

- Total records: 7043 customers  
- Features include:
  - Customer demographics
  - Service subscriptions
  - Contract details
  - Billing and payment methods
- Target variable:
  - `Churn` (Yes / No)

Dataset source:  
https://www.kaggle.com/blastchar/telco-customer-churn

---

## Project Workflow

### Data Cleaning and Preprocessing
Steps performed:
- Converted `TotalCharges` to numeric
- Handled missing values
- Encoded categorical variables using one-hot encoding
- Scaled numerical features using StandardScaler

---

### Exploratory Data Analysis
Performed visualizations to understand:
- Churn distribution
- Relationship between contract type and churn
- Monthly charges vs churn

These insights helped guide modeling decisions.

---

### Models Used
The following models were trained and compared:

- Logistic Regression (baseline model)
- Logistic Regression with class weights
- Random Forest
- CatBoost

Evaluation metrics used:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

---

## Results

| Model | ROC-AUC |
|--------|--------|
| Logistic Regression | ~0.83 |
| Logistic Regression (class weighted) | ~0.83 |
| Random Forest | ~0.81 |
| CatBoost | ~0.82 |

Logistic Regression performed slightly better overall while remaining interpretable and computationally efficient.

---

## Key Insights

Important factors influencing churn:

- Customers with higher monthly charges showed higher churn rates
- Customers on month-to-month contracts were more likely to churn
- Fiber optic internet users had higher churn compared to DSL users
- Long-term contracts significantly reduced churn probability

---

## Business Impact
This model can help telecom providers:
- Identify high-risk customers early
- Target retention campaigns effectively
- Reduce revenue loss due to customer attrition

Customers with high predicted churn probability can be prioritized for promotions or service improvements.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- CatBoost

---

## How to Run

1. Clone the repository
2. Install dependencies:

