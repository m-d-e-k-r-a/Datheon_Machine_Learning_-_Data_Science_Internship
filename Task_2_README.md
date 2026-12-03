# Task 2: Real Estate Housing Price Prediction

## Objective
Predict median house values using regression models and compare their performance.

## Dataset
- **Source:** [California Housing Dataset](https://raw.githubusercontent.com/ageron/handson-ml2/master/datasets/housing/housing.csv)
- **Target:** `median_house_value`
- **Features:** Numerical and categorical housing attributes
- **Categorical Feature:** `ocean_proximity`

## Models
- Ordinary Least Squares (Linear Regression)
- Ridge Regression (L2)
- Lasso Regression (L1)

## Techniques
- Exploratory Data Analysis (EDA)
- Missing Value Imputation
- Correlation Analysis
- Multicollinearity Analysis
- Interaction Feature Engineering
- One-Hot Encoding
- StandardScaler
- Train-Test Split (80/20)
- GridSearchCV for Hyperparameter Tuning
- Residual Error Analysis

## Evaluation Metrics
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score

## Visualizations
- Correlation Heatmap
- Predicted vs Actual Values
- Residual Distribution
- Residuals vs Predicted Values

## Deliverable
`housing_regression.ipynb`

## Tools & Libraries
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
