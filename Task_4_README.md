# Task 4: NLP Sentiment Classification on Customer Reviews

## Objective
Build a Natural Language Processing (NLP) pipeline to classify customer reviews as positive or negative using TF-IDF and machine learning classifiers.

## Dataset
- **Source:** [Datheon Sentiment Reviews Dataset](https://www.datheon.in/datasets/sentiment_reviews.csv)
- **Input:** Customer review text
- **Target:** Sentiment (Positive / Negative)
- **Problem Type:** Binary Text Classification

## Models
- Multinomial Naive Bayes
- Logistic Regression

## Techniques
- Text Cleaning and Preprocessing
- HTML Tag and Punctuation Removal
- Lowercasing and Tokenization
- Stopword Removal
- Lemmatization
- TF-IDF Vectorization (`max_features=5000`)
- Stratified Train-Test Split
- Pipeline-based Model Training
- Cross-Validation

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC (when applicable)

## Visualizations
- Sentiment Class Distribution
- Confusion Matrices
- Model Performance Comparison
- ROC Curve

## Additional Feature
A `predict_sentiment()` helper function for testing custom review text.

## Deliverable
`sentiment_analysis.ipynb`

## Tools & Libraries
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
