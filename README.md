# Datheon Internship – Machine Learning Projects

## Overview

This repository contains four machine learning projects completed as part of the Datheon Internship. The projects cover supervised learning, regression, customer churn prediction, and natural language processing (NLP).

Each task focuses on data preprocessing, exploratory data analysis (EDA), model development, hyperparameter tuning, and performance evaluation using Python and Scikit-Learn.

## Project Structure

```text
Datheon_Internship/
│
├── Task_1_Classification/
│   ├── iris_classification.ipynb
│   └── README.md
│
├── Task_2_Regression/
│   ├── housing_regression.ipynb
│   └── README.md
│
├── Task_3_Customer_Churn/
│   ├── customer_churn.ipynb
│   └── README.md
│
├── Task_4_NLP/
│   ├── sentiment_analysis.ipynb
│   └── README.md
│
└── README.md
```

## Tasks

### Task 1: Multi-Class Benchmark Classification

**Objective:** Build and evaluate supervised machine learning models for multi-class classification.

**Dataset:** Iris Dataset  
**Source:** [Seaborn Iris Dataset](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv)

**Models:**
- Logistic Regression
- Decision Tree Classifier

**Techniques:**
- Exploratory Data Analysis (EDA)
- Pairplots and correlation heatmaps
- Train-test splitting
- Feature scaling using StandardScaler
- Pipeline-based preprocessing
- Hyperparameter tuning using GridSearchCV
- Decision boundary visualization

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report

### Task 2: California Housing Price Prediction

**Objective:** Develop regression models to predict median house values using housing-related features.

**Dataset:** California Housing Dataset

**Models:**
- Linear Regression
- Ridge Regression
- Lasso Regression

**Techniques:**
- Exploratory Data Analysis
- Missing value imputation
- Feature engineering and interaction features
- Categorical encoding and feature scaling
- Correlation heatmap
- Pipeline-based preprocessing
- Hyperparameter tuning using GridSearchCV
- Actual vs. predicted visualization
- Residual analysis

**Evaluation Metrics:**
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Task 3: Customer Churn Prediction

**Objective:** Develop a classification model to predict whether a telecommunications customer is likely to leave the service.

**Dataset:** IBM Telco Customer Churn Dataset

**Models:**
- Logistic Regression
- Additional classification models as evaluated in the notebook

**Techniques:**
- Exploratory Data Analysis
- Missing value handling and data type conversion
- Categorical feature encoding
- Feature scaling
- Class distribution analysis
- Pipeline-based preprocessing
- Model training and evaluation
- Hyperparameter tuning

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report
- ROC-AUC

### Task 4: NLP Sentiment Classification on Customer Reviews

**Objective:** Build a natural language processing pipeline to classify customer reviews based on their sentiment.

**Dataset:** Customer Product Reviews Dataset

**Techniques:**
- Text preprocessing and cleaning
- Lowercasing and tokenization
- Stopword removal
- Lemmatization
- TF-IDF vectorization
- Pipeline-based feature extraction and classification
- Cross-validation
- Hyperparameter tuning using GridSearchCV

**Model:**
- Multinomial Naive Bayes

**Evaluation Metrics:**
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report
- Cross-validation performance

## Technologies & Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- NLTK

## Key Learning Outcomes

- Understanding supervised machine learning algorithms.
- Performing exploratory data analysis and data visualization.
- Handling missing values and preprocessing numerical and categorical data.
- Applying feature engineering and feature scaling.
- Building reusable machine learning pipelines.
- Performing hyperparameter optimization with GridSearchCV.
- Evaluating classification and regression models using appropriate metrics.
- Applying NLP techniques for text preprocessing and sentiment classification.

## Author
GitHub: m-d-e-k-r-a
**Mohammad Ekra**  
CSE Undergraduate  
Chittagong University of Engineering and Technology (CUET)
