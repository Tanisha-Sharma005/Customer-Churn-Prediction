# Customer Churn Prediction using Machine Learning

## 📌 Project Overview

Customer churn prediction is a machine learning project that predicts whether a customer is likely to leave a company or continue using its services.

The goal of this project is to help businesses identify customers who are at risk of churn and take proactive actions to improve customer retention.

---

## 🎯 Problem Statement

Customer retention is an important challenge for businesses. Losing customers impacts revenue and growth.

This project builds a classification model that analyzes customer information and predicts:

* **0 → Customer will stay**
* **1 → Customer will churn**

---

## 🚀 Features

* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Missing value handling
* Duplicate removal
* Outlier detection
* Data visualization
* Categorical feature encoding
* Feature engineering
* Machine Learning model training
* Model evaluation
* Customer churn prediction

---

## 🛠️ Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

### Machine Learning Algorithms

* Decision Tree Classifier
* Random Forest Classifier

---

## 📂 Project Structure

```
Customer-Churn-Prediction/
│
├── Customer_Churn.ipynb
├── churn_model.pkl
├── scaler.pkl
├── customer_churn.csv
├── README.md
└── requirements.txt
```

---

# 📊 Workflow

## 1. Data Collection

The customer dataset is loaded using Pandas.

Dataset contains customer details such as:

* Customer demographics
* Contract information
* Service details
* Monthly charges
* Tenure
* Churn status

---

## 2. Data Preprocessing

Performed:

* Handling missing values
* Removing duplicate records
* Converting data types
* Encoding categorical variables
* Feature scaling

---

## 3. Exploratory Data Analysis

Analyzed customer behavior using:

* Count plots
* Histograms
* Box plots
* Correlation heatmap

Key insights were identified between customer features and churn.

---

## 4. Feature Engineering

Created meaningful features from existing customer information to improve model performance.

---

## 5. Model Training

The following classification algorithms were trained:

### Decision Tree Classifier

A tree-based algorithm that makes decisions using feature conditions.

### Random Forest Classifier

An ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

---

## 6. Model Evaluation

Models were evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report
* ROC-AUC Curve
* Cross Validation

---

# 📈 Results

The best-performing model was selected based on evaluation metrics.

Random Forest provided better performance compared to a single Decision Tree because it uses multiple decision trees and improves generalization.

---

# 🔮 Prediction Example

Input:

```
Customer Tenure: 5 months
Contract: Month-to-month
Monthly Charges: 80
```

Output:

```
Customer is likely to churn
```

---

# 💾 Model Deployment

The trained model and scaler are saved using Pickle:

```
churn_model.pkl
scaler.pkl
```

These files can be used for future customer churn predictions.

---

# ▶️ How to Run Project

### Clone Repository

```
git clone <repository-url>
```

### Install Dependencies

```
pip install -r requirements.txt
```

### Run Notebook

Open:

```
Customer_Churn.ipynb
```

---

# 📌 Future Improvements

* Deploy model using Streamlit
* Add customer churn dashboard
* Use advanced models like XGBoost
* Perform hyperparameter optimization
* Add real-time prediction API

---

# 👩‍💻 Author

**Tanisha Sharma**

B.Tech Computer Science Engineering
Arya College of Engineering & IT, Jaipur

---

## ⭐ Project Objective

To use machine learning techniques for predicting customer churn and providing valuable insights that help businesses improve customer retention.
