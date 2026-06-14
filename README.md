# Customer Churn Prediction

## Project Overview

This project predicts whether a telecom customer is likely to churn using the Telco Customer Churn dataset from Kaggle. The goal is to help a business identify high-risk customers and support customer retention strategies using data analysis and machine learning.

## Dataset

The dataset contains customer demographics, account information, services used, billing information, and churn status. The target variable is `Churn`, which shows whether a customer left the company.

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook
* Excel

## Project Steps

1. Defined the business problem
2. Loaded and inspected the dataset
3. Checked column names, data types, missing values, and target distribution
4. Cleaned the `TotalCharges` column and converted it into a numeric variable
5. Converted the `Churn` target variable into binary values
6. Performed exploratory data analysis to understand churn patterns
7. Analyzed churn by contract type, payment method, internet service, tech support, tenure, and monthly charges
8. Encoded categorical variables and scaled numerical variables
9. Split the dataset into training and testing sets
10. Trained and compared multiple machine learning models
11. Evaluated model performance using accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrix
12. Interpreted feature importance and created business recommendations

## Models Used

* Logistic Regression
* Decision Tree
* Random Forest
* Gradient Boosting

## Key Results

The Random Forest model was selected as the final model because it provided strong performance for identifying customers likely to churn. The model showed that important churn factors included contract type, tenure, total charges, monthly charges, online security, tech support, internet service, and payment method.

## Business Insights

The analysis showed that customers with month-to-month contracts had a higher churn rate compared to customers with one-year or two-year contracts. Customers using electronic check payments, fiber optic internet service, and customers without tech support or online security also showed higher churn risk.

## Business Recommendations

* Focus retention campaigns on customers with month-to-month contracts.
* Investigate why customers using electronic check payments have higher churn risk.
* Offer discounts or loyalty incentives to customers with high monthly charges.
* Promote tech support and online security services to reduce churn risk.
* Use the churn prediction model to identify high-risk customers for customer retention campaigns.

## How to Run This Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook Customer_Churn_Prediction.ipynb
```

4. Run the notebook cells from top to bottom.

## Files in This Repository

* `Customer_Churn_Prediction.ipynb` — Main Jupyter Notebook with code, charts, and model results
* `Customer_Churn_Prediction.pdf` — PDF version of the completed notebook
* `requirements.txt` — Python libraries needed to run the project
* `data/Telco-Customer-Churn.csv` — Dataset used for the project
* `.gitignore` — File that prevents unnecessary files from being uploaded

## Author

Jair Chicas
