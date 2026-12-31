#   Telco Customer Churn Prediction Using Machine Learning

##   Project Overview

Customer Churn Prediction is a Machine Learning project that analyzes customer information to predict whether a customer will continue using a telecommunication service or leave the service.

This project uses the Telco Customer Churn dataset and applies Logistic Regression to understand customer churn patterns based on tenure, monthly charges, total charges, contract type, and internet service.

The main goal is to identify customers who are likely to leave the service using Machine Learning techniques.

##   Problem Statement

Customer churn is one of the major challenges faced by telecommunication companies. Losing customers can affect business growth and revenue.

The objective of this project is to analyze customer data and develop a Machine Learning model that can predict whether a customer will leave the service or continue using it.

##   Project Objectives

- Understand and analyze customer data.
- Identify important factors influencing customer churn.
- Perform data preprocessing and cleaning.
- Handle missing values in the dataset.
- Convert categorical data into numerical format.
- Split the dataset into training and testing sets.
- Explore Logistic Regression for churn prediction.

##   Dataset Description

**Dataset Name:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`

**Total Records:** 7,043

**Total Columns:** 21

The dataset contains customer information, service details, payment information, and churn status.

### Important Features

| Feature | Description |
|---|---|
| customerID | Unique customer identification |
| gender | Customer gender |
| SeniorCitizen | Senior citizen status |
| Partner | Whether the customer has a partner |
| Dependents | Whether the customer has dependents |
| tenure | Number of months with the company |
| MonthlyCharges | Monthly service charges |
| TotalCharges | Total charges paid |
| Contract | Type of customer contract |
| InternetService | Internet service type |
| Churn | Customer churn status (Target) |

##  Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn

##  Machine Learning Algorithm

### Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used for classification problems.

In this project, Logistic Regression is selected to predict customer churn.

The target variable is:

- Yes – Customer has left the service.
- No – Customer continues using the service.

##  Project Workflow

1. Import the required Python libraries.
2. Load the Telco Customer Churn dataset.
3. Explore the dataset using `df.head()`.
4. Select important input features.
5. Select Churn as the target variable.
6. Convert TotalCharges into numeric format.
7. Handle missing values using median imputation.
8. Convert categorical variables using `pd.get_dummies()`.
9. Convert the target variable into numerical values.
10. Split the dataset into training and testing sets using `train_test_split()`.

##  Data Preprocessing

The following preprocessing techniques are used:

- **Missing Value Handling:** Missing TotalCharges values are handled using median imputation.
- **Numerical Conversion:** TotalCharges is converted into numeric format using `pd.to_numeric()`.
- **Categorical Encoding:** `pd.get_dummies()` is used to convert categorical features into numerical values.
- **Target Encoding:** Churn values are converted into binary format (Yes = 1, No = 0).
- **Train-Test Split:** The dataset is divided into 80% training data and 20% testing data.

##  Project Structure

```text
Telco-Customer-Churn-Prediction/
│
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── ML Week-02.ipynb
│
└── README.md
```

##  How to Run the Project

**Step 1: Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Navigate to the Project Folder**

```bash
cd Telco-Customer-Churn-Prediction
```

**Step 3: Install Required Libraries**

```bash
pip install pandas numpy scikit-learn jupyter
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Open the Notebook**

Open `ML Week-02.ipynb` and execute the cells.

## Future Enhancements

- Train and test the Logistic Regression model.
- Evaluate model performance using accuracy score.
- Generate a confusion matrix.
- Improve prediction performance.
- Develop a customer churn prediction application.

##  Conclusion

This project demonstrates the initial stages of customer churn prediction using Machine Learning. It covers dataset exploration, data preprocessing, categorical encoding, target variable conversion, and train-test splitting.

It provides practical experience in using Python and Scikit-learn for a real-world classification problem.


**Developed as part of Machine Learning – Week 02 Project.**
