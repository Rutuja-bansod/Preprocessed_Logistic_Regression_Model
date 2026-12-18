# Titanic111 – Data Preprocessing and Logistic Regression

## Project Overview
This project focuses on data preprocessing and Logistic Regression using the `titanic111.csv` dataset. The main objective is to understand and prepare real-world data before building a classification model.

The project covers missing-value analysis, imputation techniques, outlier detection, feature transformation, feature selection, class-imbalance handling and model evaluation.

## Dataset
- Dataset: `titanic111.csv`
- Records: 891
- Features: 14 columns in the original dataset
- Target variable: `Survived`

## Project Workflow

### 1. Data Understanding and EDA
- Inspected dataset structure, dimensions and data types.
- Identified missing values and examined feature distributions.
- Analysed numerical and categorical variables.

### 2. Missing Value Analysis and Imputation
Explored different techniques for handling missing values:
- Mean Imputation
- Median Imputation
- Mode Imputation
- K-Nearest Neighbours (KNN) Imputation

### 3. Outlier Detection
Studied and applied outlier analysis techniques:
- Boxplots
- Five-number summary
- Interquartile Range (IQR)
- Z-Score

### 4. Feature Transformation
Explored data transformation techniques, including:
- Log Transformation
- Weight of Evidence (WOE)
- Information Value (IV)

### 5. Feature Selection
Studied feature selection and feature assessment techniques:
- Standard Deviation
- Multicollinearity analysis
- Recursive Feature Elimination (RFE)
- Feature Importance

### 6. Class Imbalance Handling
Explored techniques for handling imbalanced target classes:
- Random Oversampling
- SMOTE
- Random Undersampling
- Tomek Links

### 7. Model Building
- Built a Logistic Regression classification model.
- Used Stratified K-Fold Cross-Validation to maintain class proportions across folds.
- Prepared the features and target variable for model training.

### 8. Model Evaluation
Evaluated classification performance using:
- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

### 9. Assumption and Diagnostic Testing
Performed relevant diagnostic checks to assess Logistic Regression suitability, including checks related to multicollinearity and other model assumptions.

## Algorithm
- Logistic Regression
- Problem type: Binary Classification
- Target variable: `Survived`

## Tools and Libraries
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Statsmodels (if used in the notebook)

## Project File
`LogisticReg_Preprocess_Titanic111.ipynb` – Jupyter Notebook containing preprocessing experiments, model development and evaluation.

## Key Learning
Gained practical experience in preparing a dataset for machine learning, understanding different preprocessing methods, addressing class imbalance, building a Logistic Regression model and evaluating its performance.

## Note
Some preprocessing and imbalance-handling techniques were explored as part of the project workflow. Refer to the notebook for the specific implementations and experiments.
