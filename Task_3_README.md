### Task 3: Predictive Customer Churn Classification

#### Objective
Build machine learning models to predict customer churn using telecom subscription records and address class imbalance.

#### Dataset
- **Source:** [IBM Telco Customer Churn Dataset](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)
- **Target:** `Churn`
- **Problem Type:** Binary Classification

#### Models
- Random Forest Classifier
- XGBoost Classifier

#### Techniques
- Exploratory Data Analysis (EDA)
- Data Cleaning and Type Conversion
- Missing Value Imputation
- One-Hot Encoding
- Class Imbalance Handling using Class Weighting
- `scale_pos_weight` for XGBoost
- Stratified Train-Test Split (80/20)
- Stratified Cross-Validation
- GridSearchCV Hyperparameter Tuning

#### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

#### Visualizations
- Churn Class Distribution
- ROC-AUC Curves
- Confusion Matrices
- Top 10 Feature Importances

#### Deliverable
`customer_churn.ipynb`

#### Tools & Libraries
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (optional)
- XGBoost
