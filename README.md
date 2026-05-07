# Chronic Kidney Disease Prediction Using Machine Learning Classification Models

## Project Overview
This project focuses on predicting Chronic Kidney Disease (CKD) using machine learning classification algorithms. The main objective is to build and compare multiple models to identify the best-performing classifier for accurate disease prediction.

## Problem Statement
A requirement from the hospital management is to develop a predictive model to identify Chronic Kidney Disease (CKD) based on various clinical parameters. The client has provided the relevant dataset for this purpose. The objective is to analyze the data and build a machine learning model that can accurately predict the presence of CKD.
## Data Preprocessing
- Handling categorical variables using One-Hot Encoding (`pd.get_dummies`)
- Label Encoding for target variable (Yes/No → 0/1)
- Feature scaling using StandardScaler

## Machine Learning Models Used
- Support Vector Classifier (SVC) :contentReference[oaicite:0]{index=0}  
- Decision Tree Classifier  
- Random Forest Classifier  
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Naive Bayes (GaussianNB, BernoulliNB, MultinomialNB)

## Evaluation Metrics
The models were evaluated using:
- Confusion Matrix  
- Classification Report  
- ROC-AUC Score  

Special importance was given to minimizing False Negatives, as missing a disease case can lead to serious medical risks.

## Final Model Selection
Based on comparative analysis, the Random Forest Classifier was selected as the best model due to:
- Highest ROC-AUC score  
- Lowest False Positives  
- Minimal False Negatives  
- Strong overall performance and stability  

## Files Included
- Jupyter Notebook (model implementation and analysis)
- Dataset (CKD.csv)
- Project Report
- README file

## Conclusion
This project demonstrates how machine learning can be effectively used in healthcare for early detection of Chronic Kidney Disease. It improves diagnostic accuracy and supports better medical decision-making. In this work, we have focused only on model development and evaluation, and no deployment or user input interface has been implemented. The primary objective was to identify and compare multiple machine learning models and determine the best-performing model for CKD prediction.
