# Bank Customer Churn Prediction Using Machine Learning

## 1. Business Problem

Customer churn is a major challenge for banks. When customers leave, banks may lose revenue, customer relationships and future business opportunities.

Identifying customers who are likely to leave can help banks take proactive retention measures.

**Business Objective:** Analyse historical banking customer data, identify patterns associated with customer churn, and develop machine learning classification models to predict whether a customer is likely to leave the bank.

## 2. Project Overview

This project analyses 10,000 bank customer records and applies multiple machine learning classification algorithms to predict customer churn.

The project covers:
- Data understanding and cleaning
- Exploratory Data Analysis (EDA)
- Data preprocessing
- Machine learning model development
- Model evaluation and comparison
- Feature importance analysis

## 3. Dataset Description

- Total records: 10,000
- Total original columns: 14
- Target variable: `Exited`

**Target variable:**
- `0` – Customer stayed
- `1` – Customer exited

**Features include:**
- CreditScore
- Geography
- Gender
- Age
- Tenure
- Balance
- NumOfProducts
- HasCrCard
- IsActiveMember
- EstimatedSalary

## 4. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand customer characteristics and churn patterns.

Visualizations included:
- Customer churn distribution
- Correlation heatmap
- Age distribution
- Customer distribution by gender and geography
- Age vs customer churn
- Account balance vs customer churn
- Churn rate by geography
- Customer activity vs churn

### Key EDA Findings

1. Out of 10,000 customers, 2,037 customers exited the bank, representing a churn rate of 20.37%.
2. Germany recorded the highest churn rate at 32.44%.
3. France recorded a churn rate of 16.15%.
4. Spain recorded a churn rate of 16.67%.

## 5. Data Preprocessing

The following preprocessing steps were performed:

- Removed irrelevant columns: RowNumber, CustomerId and Surname.
- Checked for missing values and duplicate records.
- Applied One-Hot Encoding to Geography and Gender using `pd.get_dummies()`.
- Separated independent and dependent variables.
- Split the dataset into 80% training and 20% testing data using stratification.
- Applied StandardScaler to selected numerical features.
- Fitted the scaler on training data and transformed the test data to avoid data leakage.

## 6. Machine Learning Algorithms

Implemented and evaluated nine classification algorithms:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Naive Bayes
6. Random Forest
7. Bagging Classifier
8. AdaBoost
9. Gradient Boosting

## 7. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Gradient Boosting | 87.00% | 79.28% | 48.89% | 0.6049 |
| Bagging | 86.00% | 73.26% | 49.14% | 0.5882 |
| Random Forest | 86.45% | 78.33% | 46.19% | 0.5811 |
| AdaBoost | 86.00% | 76.35% | 45.21% | 0.5679 |
| Decision Tree | 86.05% | 77.59% | 44.23% | 0.5634 |
| KNN | 84.30% | 68.38% | 42.51% | 0.5242 |
| Naive Bayes | 82.00% | 60.00% | 34.64% | 0.4393 |
| Logistic Regression | 80.80% | 58.91% | 18.67% | 0.2836 |
| SVM | 79.65% | 0.00% | 0.00% | 0.0000 |

*Precision, Recall and F1-score in this table refer to the churn class (Exited = 1).*

### Best Performing Model: Gradient Boosting

Gradient Boosting achieved the highest F1-score among the nine tested models.

- Accuracy: 87.00%
- Precision: 79.28%
- Recall: 48.89%
- F1-score: 0.6049

## 8. Feature Importance Analysis

Random Forest feature importance was used to identify the most influential features in the model's predictions.

### Top 5 Important Features

| Feature | Importance |
|---|---:|
| Age | 0.236485 |
| EstimatedSalary | 0.147016 |
| CreditScore | 0.142756 |
| Balance | 0.141756 |
| NumOfProducts | 0.130410 |

**Key Insight:** Age emerged as the most important feature in the Random Forest model, followed by EstimatedSalary, CreditScore, Balance and NumOfProducts.

Feature importance represents predictive contribution and does not establish causation.

## 9. Business Recommendations

Based on the analysis, banks could:

- Investigate the reasons behind the higher churn rate in Germany.
- Examine customer segments associated with higher churn risk.
- Explore retention strategies based on customer characteristics and product usage.
- Use predictive models to prioritize customers for retention campaigns.
- Monitor model performance and improve churn detection before operational deployment.

## 10. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 11 Conclusion

This project demonstrates an end-to-end machine learning workflow for bank customer churn prediction.

By exploring customer data, identifying churn patterns and comparing nine classification algorithms, the project highlights how machine learning can support customer-retention analysis and business decision-making.

**The project strengthened my practical understanding of data analysis, machine learning classification, model evaluation and business interpretation.**
