# Waze User Churn Analysis

## Project Overview

This project explores user churn and driving behavior using an educational Waze dataset from the Google Advanced Data Analytics Professional Certificate on Coursera.

The project covers exploratory data analysis, data cleaning assessment, statistical analysis, feature engineering, regression modeling, and machine learning classification to understand and predict user churn.

Across multiple courses, different analytical and machine learning techniques were applied to identify churn patterns, evaluate model performance, and develop data-driven business recommendations.

## Business Problem

Waze aims to improve user retention by identifying patterns associated with users who stop using the application. Understanding user behavior and predicting potential churn can help inform customer engagement and retention strategies.

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Data Visualization
- Feature Engineering
- Logistic Regression
- Random Forest
- XGBoost Classification
- Model Evaluation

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

---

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

---

## Course 6 – Machine Learning (Random Forest & XGBoost)

### Project Objective

Develop and evaluate ensemble machine learning models to improve user churn prediction and compare their performance against the logistic regression model developed in Course 5.

### Methodology

- Prepared training, validation, and test datasets.
- Built a Random Forest classification model.
- Tuned model hyperparameters using GridSearchCV.
- Developed an XGBoost classification model using a binary logistic objective.
- Tuned hyperparameters including `max_depth`, `min_child_weight`, `learning_rate`, and `n_estimators`.
- Evaluated models using precision, recall, F1-score, and accuracy.
- Compared Random Forest and XGBoost using validation data.
- Selected XGBoost as the champion model.
- Evaluated the final model on test data.
- Generated a confusion matrix and feature importance visualization.

### Model Comparison – Validation Results

| Model | Precision | Recall | F1-score | Accuracy |
|---|---:|---:|---:|---:|
| Random Forest | 48.86% | 12.62% | 20.06% | 82.17% |
| XGBoost | 43.19% | 18.15% | 25.56% | 81.26% |

### Champion Model: XGBoost

XGBoost was selected as the champion model because it achieved higher recall and F1-score than Random Forest on the validation dataset.

Although Random Forest achieved slightly higher precision and accuracy, XGBoost demonstrated better performance in identifying users likely to churn.

### Test Set Evaluation

The final XGBoost model was evaluated using the test dataset.

**Confusion Matrix**

| | Predicted Retained | Predicted Churn |
|---|---:|---:|
| Actual Retained | 2,220 | 133 |
| Actual Churn | 414 | 93 |

### Key Model Insights

- The XGBoost model achieved approximately 81% test accuracy.
- The model correctly identified 93 churned users.
- It missed 414 actual churned users, indicating that churn detection remains challenging.
- Feature importance analysis identified `km_per_hour` as the most influential feature.
- Other important predictors included `percent_sessions_in_last_month`, `n_days_after_onboarding`, and `total_navigations_fav1`.
- Engineered features contributed significantly to model predictions.
- Despite improvements over the logistic regression model, churn recall remained relatively low.

### Feature Importance

The top features identified by the XGBoost model included:

1. `km_per_hour`
2. `percent_sessions_in_last_month`
3. `n_days_after_onboarding`
4. `total_navigations_fav1`
5. `duration_minutes_drives`
6. `percent_of_sessions_to_favorite`

These findings highlight the importance of driving behavior, user engagement, and activity patterns in understanding churn.

---

## Business Recommendations

- Investigate user engagement patterns to understand churn behavior.
- Develop strategies to encourage consistent app usage.
- Address class imbalance to improve churn prediction.
- Experiment with different classification thresholds.
- Explore additional feature engineering techniques.
- Collect more user engagement and satisfaction data.
- Continue optimizing classification models to improve recall.

## Project Limitations

The machine learning models still have relatively low recall for the churn class and should not be deployed in their current form.

Further model tuning, threshold optimization, validation, and evaluation are necessary before using predictions for business decisions.

The dataset is educational and should not be interpreted as verified production Waze data.

---

## Project Files

### Jupyter Notebooks

- [Course 2 – Exploratory Data Analysis](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/Activity_Course%202%20Waze%20project%20lab.ipynb)
- [Course 3 – Data Visualization](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/Activity_Course%203%20Waze%20project%20lab.ipynb)
- [Course 4 – Statistical Analysis](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/Activity_Course%204%20Waze%20project%20lab.ipynb)
- [Course 5 – Regression Modeling](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/Activity_Course%205%20Waze%20project%20lab.ipynb)
- [Course 6 – Machine Learning](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/Activity_Course%206%20Waze%20project%20lab.ipynb)

### Executive Summaries

- [Course 2 Executive Summary (PDF)](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/Activity%20Exemplar_%20Waze%20Course%202%20executive%20summary.pdf)
- [Course 4 Executive Summary (PDF)](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/Activity%20Exemplar_%20Waze%20Course%204%20executive%20summary.pdf)
- [Course 5 Executive Summary (PDF)](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/Activity%20Exemplar_%20Waze%20Course%205%20executive%20summary.pdf)
- [Course 6 Churn Analysis Executive Summary (PDF)](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/course%206%20waze%20churn%20analysis.pdf)
- [Overall Waze User Churn Executive Summary (PDF)](https://github.com/Priyanka2613/Waze-User-Churn-Analysis/blob/main/Waze%20User%20Churn%20Analysis%20_%20Executive%20Summary.pdf)

## Acknowledgment

Completed as part of the Google Advanced Data Analytics Professional Certificate on Coursera.

This repository documents my learning journey in data analytics, statistical analysis, data visualization, regression modeling, and machine learning.
