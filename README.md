# understanding-dataset-data-types

📌 Project Overview

This project is part of Task 1: Understanding Dataset & Data Types for the AI & ML Internship.
The goal of this task is to explore and understand the Titanic dataset before applying any machine learning models.

# Dataset Used
Dataset Name: Titanic Dataset
Source: Public dataset
Rows: 891
Columns: 12
Each row represents one passenger, and columns contain passenger details such as age, gender, class, fare, and survival status.

# Tools & Technologies
Python
Pandas
Jupyter Notebook

#Steps Performed
# Load the Dataset
The dataset was loaded using the Pandas library.
The first and last few records were displayed using df.head() and df.tail() to understand the structure of the data.

#Feature Identification
Based on column names and values, features were manually classified as:
Numerical Features:
Age, Fare, SibSp, Parch, PassengerId
Categorical Features:
Sex, Ticket, Cabin, Embarked, Name
Ordinal Feature:
Pclass (1 = Upper class, 2 = Middle class, 3 = Lower class)
Binary Feature:
Survived (0 = No, 1 = Yes)

# Data Type & Statistical Analysis
df.info() was used to check data types and missing values.
df.describe() was used to view statistical summaries of numerical columns such as mean, minimum, maximum, and standard deviation.

#Categorical Data Distribution
Unique values in categorical columns were analyzed to understand data distribution.
Columns like Sex and Embarked have limited categories, making them suitable for machine learning after encoding.

#Target Variable & Input Features
Target Variable: Survived
Input Features: Age, Sex, Pclass, Fare, SibSp, Parch, Embarked
This makes the dataset suitable for a supervised classification problem.

#Dataset Size & ML Suitability
The dataset contains 891 records, which is sufficient for basic machine learning models such as logistic regression and decision trees.
It is commonly used for beginner-level ML projects.

#Data Quality Observations
Missing values are present in the Age, Cabin, and Embarked columns.
The target variable Survived shows class imbalance.
Data preprocessing and cleaning will be required before model training.


The Titanic dataset is well-structured and suitable for machine learning after handling missing values and performing necessary preprocessing.
This task helped in understanding data structure, feature types, and ML readiness.
