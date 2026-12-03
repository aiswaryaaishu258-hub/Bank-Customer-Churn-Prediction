# Bank Customer Churn Prediction Using Machine Learning

## 📌 Project Overview

Customer churn is a major challenge for banks because losing customers can affect revenue and long-term business growth.

This project uses Machine Learning classification algorithms to predict whether a bank customer is likely to leave the bank (churn).

The objective is to identify potential churn customers and understand the factors that influence customer retention.

## 🎯 Project Objectives

- Analyze customer data to identify churn patterns.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Build and evaluate multiple Machine Learning classification models.
- Compare model performance using evaluation metrics.
- Identify important features influencing customer churn.
- Improve model performance using Hyperparameter Tuning.

## 📂 Dataset Information

**Dataset:** Churn Modelling Dataset

- Total Records: 10,000
- Total Original Features: 14
- Target Variable: `Exited`

**Target Variable:**
- `0` – Customer stayed with the bank.
- `1` – Customer left the bank.

**Important Features:**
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

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Workflow

### 1. Data Loading and Inspection
- Loaded the dataset using Pandas.
- Examined dataset shape, columns and data types.
- Checked missing values and duplicate records.
- Performed descriptive statistical analysis.

### 2. Exploratory Data Analysis (EDA)

Performed visual analysis using:
- Count Plot
- Histogram
- Box Plot
- Correlation Heatmap
- Bar Chart

Analyzed customer churn patterns based on age, geography, account balance, gender and active membership.

### 3. Data Preprocessing

- Removed unnecessary columns: RowNumber, CustomerId and Surname.
- Checked missing values and duplicates.
- Applied One-Hot Encoding to categorical variables.
- Separated independent and dependent variables.
- Split the dataset into training and testing sets (80:20).
- Applied StandardScaler to numerical features.
- Fitted the scaler only on training data to prevent data leakage.

### 4. Machine Learning Models

Implemented and evaluated the following classification algorithms:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Naive Bayes
6. Random Forest
7. Bagging Classifier
8. AdaBoost
9. Gradient Boosting

### 5. Model Evaluation

Evaluated model performance using:

- Accuracy
- Precision
- Recall
- F1 Score
- Classification Report
- Confusion Matrix

### 6. Feature Importance

Used Random Forest Feature Importance to identify the most influential features.

Top 5 important features:

| Feature | Importance |
|---|---:|
| Age | 23.65% |
| Estimated Salary | 14.70% |
| Credit Score | 14.28% |
| Balance | 14.18% |
| Number of Products | 13.04% |

### 7. Hyperparameter Tuning

Applied GridSearchCV with StratifiedKFold cross-validation to optimize the Random Forest model.

Best Parameters:
- n_estimators: 200
- max_depth: None
- min_samples_split: 10
- min_samples_leaf: 1

## 📊 Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Gradient Boosting | 87.00% | 79.28% | 48.89% | 60.49% |
| Bagging | 86.00% | 73.26% | 49.14% | 58.82% |
| Random Forest | 86.45% | 78.33% | 46.19% | 58.11% |
| AdaBoost | 86.00% | 76.35% | 45.21% | 56.79% |
| Decision Tree | 86.05% | 77.59% | 44.23% | 56.34% |
| KNN | 84.30% | 68.38% | 42.51% | 52.42% |
| Naive Bayes | 82.00% | 60.00% | 34.64% | 43.93% |
| Logistic Regression | 80.80% | 58.91% | 18.67% | 28.36% |
| SVM | 79.65% | 0.00% | 0.00% | 0.00% |

**Best Performing Initial Model: Gradient Boosting**

- Accuracy: 87.00%
- Precision: 79.28%
- Recall: 48.89%
- F1 Score: 60.49%

**Tuned Random Forest Performance:**

- Accuracy: 87.00%
- Precision: 80.50%
- Recall: 47.67%
- F1 Score: 59.88%

## 💡 Key Findings

- Age is the most important feature in the Random Forest feature importance analysis.
- Estimated Salary, Credit Score and Balance also contribute to model predictions.
- Germany has a higher observed churn rate than France and Spain in this dataset.
- Gradient Boosting achieved the highest F1 score among the initial models.
- Hyperparameter tuning improved the Random Forest model's precision, but its F1 score remained below Gradient Boosting.

## 🚀 Conclusion

This project demonstrates an end-to-end Machine Learning classification workflow for predicting bank customer churn.

Nine classification algorithms were implemented and compared. Gradient Boosting achieved the best initial F1 score of approximately 60.49%.


## 👩‍💻 Author

**Aiswarya K M**

Data Analyst | Python | SQL | Excel | Power BI | Machine Learning

