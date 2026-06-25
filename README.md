Stroke Prediction using Logistic Regression

Project Overview

Stroke is one of the leading causes of death and long-term disability worldwide. Early identification of individuals at risk can help healthcare professionals take preventive measures and improve patient outcomes.

This project develops a Machine Learning classification model using Logistic Regression to predict whether a person is likely to experience a stroke based on demographic, lifestyle, and medical attributes.

The project includes data preprocessing, exploratory data analysis (EDA), feature scaling, model training, evaluation, and prediction generation.

⸻

Problem Statement

Build a Machine Learning model that predicts whether a person has experienced a stroke (stroke = 1) or not (stroke = 0) using patient demographic, lifestyle, and medical information.

The model aims to assist in identifying high-risk individuals for early intervention and preventive healthcare measures.

⸻

Dataset Features

Feature	Description
gender	Gender of the individual
age	Age of the individual
hypertension	Whether the person has hypertension
heart_disease	Whether the person has heart disease
ever_married	Marital status
work_type	Type of employment
Residence_type	Urban or Rural residence
avg_glucose_level	Average glucose level in blood
bmi	Body Mass Index
smoking_status	Smoking habits
stroke	Target variable (0 = No Stroke, 1 = Stroke)

⸻

Project Workflow

1. Data Collection

* Loaded training and test datasets
* Examined dataset structure and dimensions

2. Data Preprocessing

* Handled missing BMI values using mean imputation
* Encoded categorical variables
* Scaled numerical features using StandardScaler

3. Exploratory Data Analysis (EDA)

* Stroke distribution analysis
* Age distribution analysis
* BMI distribution analysis
* Average glucose level analysis
* Boxplots for outlier detection
* Feature relationship visualization
* Correlation heatmap

4. Feature Engineering

* Categorical feature encoding
* Numerical feature standardization

5. Model Building

* Logistic Regression Classifier
* Class imbalance handling using class_weight='balanced'

6. Model Evaluation

* Accuracy Score
* Precision
* Recall
* F1 Score
* Confusion Matrix
* ROC Curve
* ROC-AUC Score

7. Prediction Generation

* Generated stroke predictions on unseen test data
* Created submission-ready prediction file

⸻

Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

⸻

Machine Learning Techniques

Data Preprocessing

* Missing Value Imputation
* Label Encoding
* Feature Scaling

Classification Algorithm

* Logistic Regression

Evaluation Metrics

* Accuracy Score
* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Confusion Matrix

⸻

Key Insights

* Age showed a strong relationship with stroke occurrence.
* Average glucose level was an important health indicator.
* BMI contributed to stroke risk prediction.
* The dataset was highly imbalanced, requiring class balancing during model training.
* Recall was prioritized to improve detection of high-risk stroke cases.

⸻

Results

The Logistic Regression model successfully learned patterns associated with stroke occurrence and generated predictions for unseen patient records.

The project demonstrates the complete Machine Learning workflow from data preprocessing and EDA to model evaluation and prediction generation.

⸻

Future Improvements

* Random Forest Classifier
* XGBoost Classifier
* Hyperparameter Tuning
* Cross Validation
* Feature Selection
* Ensemble Learning Techniques
* Deployment using Flask or Streamlit

⸻

Learning Outcomes

Through this project, I gained hands-on experience in:

* Exploratory Data Analysis (EDA)
* Data Cleaning and Preprocessing
* Handling Missing Values
* Feature Scaling
* Classification Modeling
* Logistic Regression
* Model Evaluation
* ROC-AUC Analysis
* Healthcare Data Analytics
* End-to-End Machine Learning Workflow

⸻

Author

AIML Student | Machine Learning Enthusiast | Aspiring AI/ML Engineer
