Parkinson’s Disease Prediction using Machine Learning
Project Overview
This project demonstrates the application of machine learning techniques to predict Parkinson’s disease based on clinical biomarkers. Parkinson’s disease is a progressive neurological disorder affecting movement, and early prediction can assist in timely intervention. This repository includes data preprocessing, feature selection, handling class imbalance, model training, and evaluation using Python.
Dataset
Source: Parikinson Disease Dataset (add link if available)
Description: The dataset contains 756 rows and 755 columns, including multiple observations per patient. Features represent clinical measurements and biomarkers relevant to detecting Parkinson’s disease.
Target: class column (1 = healthy, 0 = Parkinson’s affected)
Preprocessing: Aggregated multiple observations per patient and removed highly correlated features to reduce dimensionality.
Key Steps
1. Data Exploration & Cleaning
Checked for missing values, data types, and statistical summary.
No missing values found; all 756 entries used.
2. Feature Selection
Reduced feature space from 755 to 30 using Chi-square test.
Applied Min-Max Scaling to normalize feature values.
3. Handling Class Imbalance
Visualized class distribution using pie chart.
Applied RandomOverSampler to balance minority class in training set.
4. Model Training
Trained three classifiers:
Logistic Regression (class_weight='balanced')
XGBoost Classifier (with logloss evaluation metric)
Support Vector Classifier (SVC) (RBF kernel, probability=True)
Evaluated models using ROC AUC scores on both training and validation sets.
5. Model Evaluation
Analyzed Logistic Regression model using:
Confusion Matrix to identify True Positives, True Negatives, False Positives, and False Negatives.
Classification Report for precision, recall, and F1-score.
Logistic Regression demonstrated balanced performance with minimal overfitting.
Libraries & Tools
Python 3.13
Libraries: numpy, pandas, matplotlib, seaborn, scikit-learn, xgboost, imbalanced-learn, tqdm
