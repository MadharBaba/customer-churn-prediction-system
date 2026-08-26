# Customer Churn Prediction System

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-F7931E?logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

A Machine Learning project that predicts customer churn, analyzes customer risk, and provides retention recommendations based on predicted churn probability.

## 📌 Overview

Customer churn is an important business problem because losing existing customers can affect revenue and growth.

This project analyzes customer demographics, usage behavior, support interactions, payment delays, subscription details, and customer interactions to identify patterns associated with churn.

A complete Machine Learning pipeline was developed, from data preprocessing and exploratory analysis to model training, evaluation, tuning, and customer-level prediction.

## 🎯 Objectives

- Analyze customer churn patterns using Exploratory Data Analysis
- Clean and preprocess customer data
- Encode categorical features and scale numerical features
- Train and compare multiple Machine Learning models
- Identify important factors influencing churn
- Improve the selected model using hyperparameter tuning
- Build a customer churn prediction system
- Classify customers into Low, Medium, and High Risk
- Generate customer retention recommendations

## 📊 Dataset

The dataset contains customer information such as:

- Age
- Gender
- Tenure
- Usage Frequency
- Support Calls
- Payment Delay
- Subscription Type
- Contract Length
- Total Spend
- Last Interaction
- Churn

`CustomerID` was removed because it is only an identifier and should not influence the prediction.

> **Note:** The dataset is not included in this repository because it was provided for the project and its public redistribution rights are unknown.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## 🔄 Project Workflow

```text
Data Understanding
       ↓
Data Cleaning
       ↓
Exploratory Data Analysis
       ↓
Feature Preprocessing
       ↓
Model Training
       ↓
Model Evaluation
       ↓
Feature Importance
       ↓
Model Improvement
       ↓
Hyperparameter Tuning
       ↓
Churn Prediction
       ↓
Risk Analysis
       ↓
Retention Recommendations
