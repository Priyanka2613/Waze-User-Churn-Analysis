# Waze User Churn Analysis

## Project Overview

This project explores user churn and driving behavior using an educational Waze dataset from the Google Advanced Data Analytics Professional Certificate on Coursera.

The project covers exploratory data analysis, data cleaning assessment, statistical insights, feature selection, and logistic regression modeling to understand and predict user churn.

## Business Problem

Waze aims to improve user retention by identifying patterns associated with users who stop using the application. Understanding user behavior and predicting potential churn can help inform customer engagement and retention strategies.

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook
- Logistic Regression
- Exploratory Data Analysis (EDA)
- Data Visualization
- Machine Learning

## Dataset Overview

- 14,999 user records
- 13 original columns
- 14,299 records with known churn labels
- 700 missing values in the `label` column
- Two user groups: retained and churned

## Key Findings – Exploratory Data Analysis

### 1. Missing Data
The `label` column contains 700 missing values (4.67%). Device proportions among records with missing labels are similar to those in the full dataset.

### 2. User Retention and Churn

Among users with known labels:
- Retained: 11,763 users
- Churned: 2,536 users
- Approximately 82% retained and 18% churned.

### 3. Driving Behavior

Churned users generally made more trips and traveled farther on driving days than retained users.

### 4. Device Usage

- iPhone users: 64.48%
- Android users: 35.52%

Churn rates were similar across both device types.

## Course 5 – Regression Modeling

### Project Objective

Build and evaluate a binomial logistic regression model to predict user churn based on user engagement and driving behavior.

### Methodology

- Selected relevant predictor variables.
- Investigated multicollinearity using a correlation heatmap.
- Removed highly correlated variables.
- Encoded categorical device information.
- Split the dataset into training and testing sets using stratified sampling.
- Built a logistic regression model using Scikit-learn.
- Evaluated predictions using accuracy, precision, recall, F1-score, and a confusion matrix.

### Model Evaluation Results

| Metric | Result |
|---|---:|
| Accuracy | 82.6% |
| Precision (Churn) | 54.95% |
| Recall (Churn) | 9.86% |
| F1-score (Churn) | 17% |

### Confusion Matrix

| | Predicted Retained | Predicted Churn |
|---|---:|---:|
| Actual Retained | 2,312 | 41 |
| Actual Churn | 457 | 50 |

### Key Model Insights

- The model achieved approximately 83% accuracy.
- Churn recall was only 9.86%, indicating that the model missed many users who actually churned.
- `activity_days` had the largest absolute coefficient among the model predictors, with a negative coefficient.
- Higher user activity was associated with lower predicted churn likelihood.
- Accuracy alone was not sufficient to evaluate the model because of the imbalanced target classes.

## Business Recommendations

- Investigate user engagement patterns to understand churn behavior.
- Develop strategies to encourage consistent app usage.
- Address class imbalance to improve churn prediction.
- Experiment with different classification thresholds.
- Compare logistic regression with other classification algorithms.
- Collect additional user feedback and behavioral data.

## Project Limitations

The logistic regression model has low recall for the churn class and should not be deployed in its current form.

Further model tuning, validation, and evaluation are necessary before using predictions for business decisions.

The dataset is educational and should not be interpreted as verified production Waze data.

## Project Files

### Jupyter Notebooks

- [Course 2 – Exploratory Data Analysis](Activity_Course%202%20Waze%20project%20lab.ipynb)
- [Course 3 – Data Visualization](Activity_Course%203%20Waze%20project%20lab.ipynb)
- [Course 4 – Statistical Analysis](Activity_Course%204%20Waze%20project%20lab.ipynb)
- [Course 5 – Regression Modeling](Activity_Course%205%20Waze%20project%20lab.ipynb)

### Executive Summaries

- [Course 2 Executive Summary (PDF)](Activity%20Exemplar_%20Waze%20Course%202%20executive%20summary.pdf)
- [Course 4 Executive Summary (PDF)](Activity%20Exemplar_%20Waze%20Course%204%20executive%20summary.pdf)
- [Course 5 Executive Summary (PDF)](Activity%20Exemplar_%20Waze%20Course%205%20executive%20summary.pdf)
- [Overall Waze User Churn Executive Summary (PDF)](Waze%20User%20Churn%20Analysis%20_%20Executive%20Summary.pdf)

## Acknowledgment

Completed as part of the Google Advanced Data Analytics Professional Certificate on Coursera.

This repository documents my learning journey in data analytics, statistical analysis, data visualization, and machine learning.
