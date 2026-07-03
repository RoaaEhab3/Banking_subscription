# Bank Subscription Prediction

## Overview

This project focuses on predicting whether a customer will subscribe to a bank term deposit campaign using machine learning techniques. The analysis is performed on the **Bank Marketing Dataset** from the UCI Machine Learning Repository.

The project covers the complete machine learning workflow, including data preprocessing, exploratory data analysis, feature engineering, handling class imbalance, model training, hyperparameter tuning, and performance evaluation.

---

## Dataset

The dataset contains customer demographic information, previous campaign interactions, and financial indicators used to predict subscription behavior.

**Source:** UCI Machine Learning Repository – Bank Marketing Dataset

---

## Project Workflow

### 1. Data Exploration

* Dataset inspection
* Summary statistics
* Missing value analysis
* Feature distribution analysis

### 2. Data Preprocessing

* Handling missing values
* Outlier detection and treatment using IQR
* Categorical variable encoding
* Feature scaling using StandardScaler

### 3. Statistical Analysis

* Hypothesis testing using t-tests
* Correlation analysis

### 4. Handling Imbalanced Data

* Applying SMOTE to balance classes

### 5. Model Development

Implemented and compared multiple classification algorithms:

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)
* K-Nearest Neighbors (KNN)
* Gaussian Naive Bayes

### 6. Hyperparameter Tuning

* GridSearchCV for model optimization

### 7. Model Evaluation

Models were evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report
* Precision
* Recall
* F1-score

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn (SMOTE)

---

## Repository Structure

```text
├── Bank_Subscription.ipynb
├── data/
├── README.md
└── requirements.txt
```

---

## Results

This project compares several machine learning models to identify the most effective approach for predicting customer subscriptions. Performance metrics are used to assess and compare model effectiveness.

---

## Future Improvements

* Implement ensemble learning techniques
* Experiment with advanced boosting algorithms
* Deploy the best-performing model as a web application
* Perform feature selection to improve model efficiency

---

## Author

**Roaa Ehab**

Biomedical Engineering Graduate | Data Scientist | AI Engineer
