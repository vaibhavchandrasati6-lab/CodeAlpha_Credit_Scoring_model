# 💳 Credit Risk Analysis – CodeAlpha Internship Project 2

This project is part of my **CodeAlpha Internship (Project 2)** where I worked on a real-world **Credit Risk Analysis problem** using Machine Learning.

---

## 📌 Project Overview
The goal of this project is to predict whether a customer is a **good or bad credit risk** based on their financial and personal information.

This is a **classification problem** where we aim to minimize financial risk by correctly identifying high-risk customers.

---

## 📊 Dataset Information
- Dataset contains **1000 records**
- Features include:
  - Age 👤
  - Sex 👥
  - Job 💼
  - Housing 🏠
  - Saving & Checking accounts 💰
  - Credit amount 💳
  - Duration ⏳
  - Purpose 🎯
- Target variable: **Risk (Good / Bad)**

---

## 🔍 Key Steps Performed

### 1. Exploratory Data Analysis (EDA)
- Checked missing values and data distribution
- Analyzed credit amount distribution (right-skewed 📈)
- Studied relationship between features and risk

### 2. Data Preprocessing
- Handled missing values in categorical columns
- Encoded categorical variables using Label Encoding and One-Hot Encoding
- Converted target variable into numerical format

### 3. Handling Imbalanced Data ⚠️
- Applied class balancing techniques
- Used `class_weight='balanced'`
- Improved recall for minority class (bad credit)

### 4. Model Building 🤖
Models used:
- Logistic Regression 📈
- Decision Tree 🌳
- Random Forest 🌲

### 5. Model Evaluation 📊
- Accuracy
- Precision, Recall, F1-score
- ROC-AUC curve

---

## 📈 Results
- Best performing model: **Logistic Regression**
- Achieved highest **recall for bad credit detection**
- ROC-AUC score: ~0.76

👉 Focus was on **recall rather than accuracy**, as identifying bad customers is more important in credit risk systems.

---

## 🚀 Key Insights
- Credit amount and loan duration strongly affect risk
- Customers with low savings/checking accounts are more likely to default
- Logistic Regression performed best in identifying high-risk customers
- Handling imbalance significantly improved model performance

---

## 📌 Conclusion
This project helped me understand how machine learning can be used in **financial risk assessment**. The focus was on improving **recall for high-risk customers**, which is critical in real-world credit systems.

