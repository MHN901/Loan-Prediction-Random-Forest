# Lending Club Loan Prediction 🏦

## Overview
This project explores publicly available data from [LendingClub.com](https://www.lendingclub.com/) to predict whether or not a borrower paid back their loan in full. The goal is to build a machine learning model that can help investors identify borrowers with a high probability of paying them back. The dataset contains lending data from 2007-2010.

## Dataset
The dataset `loan_data.csv` contains various financial attributes of the borrowers. Key columns include:
* `credit.policy`: 1 if the customer meets the credit underwriting criteria, 0 otherwise.
* `purpose`: The purpose of the loan (e.g., credit_card, debt_consolidation).
* `int.rate`: The interest rate of the loan.
* `installment`: The monthly installments owed by the borrower.
* `fico`: The FICO credit score of the borrower.
* `not.fully.paid`: **The target variable** (1 if not fully paid, 0 otherwise).

## Methodology
This project performs Exploratory Data Analysis (EDA) and utilizes Machine Learning classification models to evaluate the borrowers' profiles. The models trained and compared are:
1. **Decision Tree Classifier**
2. **Random Forest Classifier**

## Repository Files
* `Decision_Trees_Random_Forest_Solved.ipynb`: The main Jupyter Notebook containing data exploration, visualizations, data preprocessing, and model training/evaluation.
* `loan_data.csv`: The dataset used for the analysis.

## Libraries Used
* Pandas & NumPy (Data Manipulation)
* Matplotlib & Seaborn (Data Visualization)
* Scikit-Learn (Machine Learning Models & Evaluation Metrics)
