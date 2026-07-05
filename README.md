# Heart Disease Classification using Machine Learning

## Overview
This project is a machine learning classification study on the Heart Disease dataset.  
The goal is to predict whether a person has heart disease based on medical and biological features.

Two models were implemented and compared:
- Logistic Regression
- K-Nearest Neighbors (KNN)

---

## Dataset
The dataset used is the Heart Disease Dataset from Kaggle:

https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

- Total samples: 1025
- Features: 13
- Target: 1 (disease), 0 (no disease)

---

## Workflow

 1. Data Loading
 2. Data Exploration
 3. Data Cleaning (Removed duplicates, Reset index) 
 4. Feature Preparation (Split into: X = features, Y = target, Train-test split (80% / 20%) )
 5. Feature Scaling
    
---

## Models Used

- Logistic Regression
-  K-Nearest Neighbors (KNN)

---

## Model Evaluation

Both models were evaluated using:

- Accuracy
- Precision
- Recall
- Confusion Matrix
- Classification Report
---
### Results:

Logistic Regression:
Acc = 0.80, Prec = 0.78, Rec = 0.88

KNN:
Acc = 0.85, Prec = 0.83, Rec = 0.91
---

## Conclusion
KNN performed better overall in this dataset with higher accuracy, precision, and recall, making it more suitable for this classification task.

---

## Ethical Considerations
- Bias in data collection may affect predictions
- Imbalanced datasets can lead to unfair results
- Models should not be used without human supervision in medical decisions
- Transparency and documentation are essential for responsible AI use

---

## Team Members

- Raghad Oteef (GitHub: https://github.com/raghad-o)
- Wejdan Hakami (GitHub: https://github.com/wejdan-h)
- Aryam Zalaei (GitHub: https://github.com/Aryam-Z)
- Razan Majed Hakami
- Aisha Yahya Ahmed
- Rahaf essa Mohammad hakami
