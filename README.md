# Customer-Churn-Prediction
The dataset contains information about customers of a telecommunications company, including their personal details, subscribed services, account information, contract type and payment details. The main objective is to analyze customer behavior and predict whether a customer will leave the company (churn) or continue using its services.

## Dataset Description

The dataset used in this project is the **Telco Customer Churn Expanded Dataset**, which contains 15,043 customer records and 21 columns. It includes customer demographic information, subscribed services, account details, contract information, and billing information.

The objective of this dataset is to understand customer behavior and identify the factors responsible for customer churn. The target variable is **Churn**, which represents whether a customer has discontinued the company's services or continues to use them.

The dataset contains numerical and categorical features such as customer tenure, monthly charges, total charges, internet service, contract type, payment method, and technical support.

The customer ID column is removed during preprocessing because it does not directly contribute to churn prediction. Categorical features are transformed using One-Hot Encoding, while numerical features are standardized using StandardScaler.

The problem is treated as a **binary classification problem**, where:

- **1 (Yes):** Customer has churned.
- **0 (No):** Customer has not churned.

The dataset is used to perform data cleaning, exploratory data analysis (EDA), feature preprocessing, machine learning model training, hyperparameter tuning, and model evaluation.

The main goal is to build a machine learning model that can identify customers who are likely to leave the company, helping businesses improve customer retention and reduce customer loss.
