 Superstore Sales Prediction using Machine Learning

##   Project Overview
This project focuses on predicting product sales using Machine Learning techniques. It uses the Superstore dataset to analyze the relationship between product Quantity, Discount, and Sales.

A Linear Regression model is implemented to predict sales based on the selected input features.

##   Objectives
- Understand and analyze the Superstore dataset.
- Perform data loading and basic inspection.
- Select relevant features for prediction.
- Split the dataset into training and testing sets.
- Build a Linear Regression model.
- Evaluate model performance using MAE and R² Score.

##   Dataset
**Dataset Name:** Sample - Superstore.csv

The dataset contains information about:
- Order Details
- Customer Information
- Product Categories
- Sales
- Quantity
- Discount
- Profit

##   Technologies Used
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Linear Regression

##   Project Workflow
1. Import the required Python libraries.
2. Load the Superstore dataset using Pandas.
3. Explore the dataset using `head()`, `shape`, and `dtypes`.
4. Select Quantity and Discount as input features.
5. Select Sales as the target variable.
6. Split the dataset into 80% training and 20% testing data.
7. Train the Linear Regression model.
8. Predict sales using the test dataset.
9. Evaluate the model using MAE and R² Score.

##   Machine Learning Algorithm
**Linear Regression**

Linear Regression is a supervised machine learning algorithm used to predict continuous numerical values based on input features.

**Input Features:**
- Quantity
- Discount

**Target Variable:**
- Sales

##   Model Evaluation
The model performance is evaluated using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted sales.
- **R² Score:** Measures how well the model explains the variation in sales.

##   How to Run the Project

1. Download or clone this repository.
2. Extract the dataset ZIP file.
3. Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

4. Open Jupyter Notebook.
5. Open `ML week-1.ipynb`.
6. Update the dataset path to the extracted CSV file.
7. Run all the cells.

##   Project Structure

```text
Superstore-Sales-Prediction/
│
├── ML week-1.ipynb
├── Sample - Superstore.csv
└── README.md
```

##   Conclusion
This project demonstrates how Machine Learning can be used to predict sales using Linear Regression. It provides practical experience in data preprocessing, feature selection, model training, prediction, and performance evaluation.

**Language:** Python
