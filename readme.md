# Student Study Habits and AI Impact – Machine Learning Project

## 1. Project Overview

This project uses Machine Learning to predict students' examination scores based on their study habits and the impact of AI tools on their learning.

The main objective is to understand how different study-related factors influence academic performance and build a model that can estimate examination scores.

## 2. Problem Statement

Students have different study habits and use AI tools in different ways. These factors may influence their academic performance.

This project aims to analyze student study habits and AI usage patterns and predict examination scores using Machine Learning.

## 3. Project Objectives

- Analyze student study habits and AI usage.
- Perform Exploratory Data Analysis (EDA).
- Identify important patterns and relationships in the dataset.
- Handle missing values and preprocess the data.
- Build a Machine Learning regression model.
- Evaluate the model's prediction performance.

## 4. Dataset Information

**Dataset Name:** `dataset_student_study_habits_marks_prediction.csv`

The dataset contains information about students' study habits and AI usage.

**Dataset columns:**

1. **Student_ID:** Unique identification number assigned to each student.
2. **Study_Hours_Per_Day:** Number of hours a student spends studying each day.
3. **Attendance_Percentage:** Percentage of classes attended by the student.
4. **AI_Tools_Usage_Hours:** Number of hours a student spends using AI tools.
5. **AI_Usage_Purpose:** Main purpose for which the student uses AI tools.
6. **Sleep_Hours_Per_Night:** Average number of hours the student sleeps per night.
7. **Previous_GPA:** Student's Grade Point Average (GPA) from previous academic performance.
8. **Final_Exam_Score:** Marks or score obtained by the student in the final examination.

**Target Variable:** Examination Score

**Dataset Source:** [(https://www.kaggle.com/datasets/engammaratef/student-study-habits-and-ai-impact-on-grades)]


## 5. Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 6. Project Workflow

1. Understanding the Machine Learning concepts.
2. Defining the problem statement.
3. Understanding the dataset.
4. Exploratory Data Analysis (EDA).
5. Identifying numerical and categorical features.
6. Splitting data into training and testing sets.
7. Handling missing values.
8. Feature scaling.
9. Categorical encoding.
10. Building a preprocessing pipeline.
11. Training the Machine Learning model.
12. Evaluating model performance.

## 7. Data Preprocessing

The following preprocessing techniques were used:

SimpleImputer: To handle missing values.

StandardScaler: To scale numerical features.

OneHotEncoder: To encode categorical features.

ColumnTransformer: To apply different preprocessing techniques to different columns.

Pipeline: To combine preprocessing and model training into one workflow.

## 8. Machine Learning Algorithm

Algorithm Used: Linear Regression

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values.

It was selected because the target variable, examination score, is numerical.

## 9. Model Evaluation

The model was evaluated using three regression metrics:

Mean Absolute Error (MAE) : 3.80

Root Mean Squared Error (RMSE) : 4.78

R² Score : 0.8398


## Interpretation

MAE of 3.80 indicates the average absolute prediction error is approximately 3.80 score units.

RMSE of 4.78 measures prediction error while giving more weight to larger errors.

R² Score of 0.8398 indicates that the model explains approximately 84% of the variation in examination scores on the test data.

The model shows promising performance, but further improvements may be possible.

## 10. Key Learnings

Understanding supervised Machine Learning.

Performing Exploratory Data Analysis.

Handling missing values.

Applying feature scaling and categorical encoding.

Building preprocessing pipelines.

Training a Linear Regression model.

Evaluating regression model performance.

## 11. Future Improvements

Try other regression algorithms such as Decision Tree and Random Forest.

Perform feature selection.

Analyze outliers and residuals.

Tune model parameters.

Explore additional features that may improve prediction accuracy.

## 12. 📂 Project Structure

```
Student-Study-Habits-ML-Project/
│
├── student_ai_impact_analysis.ipynb
├── README.md
└── dataset_student_study_habits_marks_prediction.csv
```

## 👨‍💻 Author

**Pruthviraj Kakuste**

**linkedin:** https://www.linkedin.com/in/pruthviraj-kakuste-15799134b/

Data Analytics | Python | SQL | Machine Learning | Power BI
