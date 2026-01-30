🏢 Building Insurance Claim Prediction
📌 Project Overview

Insurance companies need to understand which buildings are more likely to experience claims in order to reduce financial risk and improve underwriting decisions.

In this project, a machine learning predictive model was developed to estimate the probability that a building will have at least one insurance claim during the insured period, based on its characteristics.

The target variable:

1 → The building had at least one claim

0 → The building had no claim

This project follows a complete data science workflow, from data cleaning and exploration to modeling and evaluation.

🎯 Project Objectives

Perform thorough data cleaning and preprocessing

Conduct exploratory data analysis (EDA) to uncover risk patterns

Build and compare multiple machine learning models

Optimize model performance using hyperparameter tuning

Select the best model based on insurance risk priorities

Predict the probability of claims, not just class labels

📂 Dataset Description

The dataset contains building-related attributes such as structural characteristics, usage, and other risk-related features. These variables are used to predict whether a building is likely to file an insurance claim.

A separate variable description file was provided to understand each feature.

🧹 Data Cleaning & Preprocessing

Key preprocessing steps included:

Removing irrelevant identifier columns

Handling missing values:

Median imputation for numerical features

Most frequent imputation for categorical features

Fixing inconsistent data types

Encoding categorical variables using One-Hot Encoding

Scaling numerical features with StandardScaler

Using Pipeline and ColumnTransformer to prevent data leakage

Applying Stratified Train-Test Split to preserve class distribution

📊 Exploratory Data Analysis (EDA)

EDA was performed to understand patterns and risk factors:

Class distribution analysis (claims vs non-claims)

Numerical features compared against claim status

Categorical risk factor comparisons

Correlation heatmap for numerical variables

Key Insight:

Certain building characteristics show strong relationships with claim likelihood, supporting the use of predictive modeling for risk assessment.

🤖 Modeling Approach

Three machine learning models were implemented and compared:

Logistic Regression

Random Forest

Gradient Boosting

To improve performance:

Class imbalance was handled using class_weight='balanced'

Hyperparameters were optimized using GridSearchCV

A probability threshold of 0.35 was used to improve claim detection

📈 Model Evaluation

Models were evaluated using:

Accuracy

Precision

Recall

F1-Score

ROC-AUC (Primary Metric)

Confusion Matrix

ROC Curve

Since this is an insurance risk detection problem, Recall for claim cases was prioritized to reduce the chances of missing high-risk buildings.

🏆 Final Model Selection

The Tuned Logistic Regression model was selected as the final predictive model.

Why?

Highest ROC-AUC

Very high Recall (90%+) for buildings with claims

Strong ability to identify high-risk buildings

Although precision is lower (more false positives), this is acceptable in insurance because it is safer to flag potentially risky buildings than to miss them.

🔮 Model Output

The final model predicts:

Probability of claim occurrence

Binary classification (Claim / No Claim)

This probability can support:

Risk-based pricing

Underwriting decisions

Preventive inspections

Financial risk management

🚀 Future Improvements

Include external data (location risk, weather, crime rates)

Try advanced boosting models (XGBoost, LightGBM)

Perform deeper feature engineering

Deploy as a real-time risk scoring system

🛠 Tools & Technologies

Python

Pandas & NumPy

Matplotlib & Seaborn

Scikit-learn

Imbalanced-learn

📌 Conclusion

This project successfully delivers a full machine learning pipeline to predict building insurance claims. The final model provides a data-driven approach to identifying high-risk buildings, helping insurers move from reactive claim handling to proactive risk management.


Author: Benjamin Gwatana


Project Type: Machine Learning Capstone


Focus Area: Insurance Risk Prediction
