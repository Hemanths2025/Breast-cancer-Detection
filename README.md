# Breast-cancer-Detection
Breast cancer Detection using SVM
A machine learning project implementing Support Vector Machine (SVM) with linear kernel for breast cancer diagnosis using the Wisconsin Breast Cancer dataset.

Data Source
Dataset: Scikit-learn load_breast_cancer()
Source: Wisconsin Diagnostic Breast Cancer Database
Samples: 569 patients
Features: 30 numerical features from digitized images of FNA tests

 Features (30 total)
 Mean radius, texture, perimeter, area
Smoothness, compactness, concavity, concave points, symmetry
Fractal dimension

Mean of 10 radius, texture, perimeter, area features (worst cases)
Smoothness, compactness, concavity, concave points, symmetry
Fractal dimension (worst cases)
Target Classes:

0: Malignant (212 samples)
1: Benign (357 samples)

Libraries Used:
numpy           # Numerical computations
pandas          # Data manipulation
sklearn.datasets # Breast cancer dataset
sklearn.model_selection # Train-test split
sklearn.preprocessing  # StandardScaler
sklearn.svm        # SVC classifier
sklearn.metrics    # Evaluation metrics
matplotlib.pyplot  # Confusion matrix visualization

Expected Output:
Dataset Shape: (569, 31)

First 5 Rows of Dataset:
       mean radius  mean texture  ...  worst fractal dimension  Target
0        17.99         10.38  ...                  0.11840       0
1        20.29         14.34  ...                  0.08902       0
2        77.58         27.88  ...                  0.08710       0
...

Model Accuracy: 0.9912280701754386 (~99.12%)

Classification Report:
              precision    recall  f1-score   support
           0       1.00      0.98      0.99        43
           1       0.98      1.00      0.99        70
    accuracy                           0.99       113
   macro avg       0.99      0.99      0.99       113
weighted avg       0.99      0.99      0.99       113

Confusion Matrix:
<img width="461" height="393" alt="image" src="https://github.com/user-attachments/assets/1c840d16-5f4f-459b-908d-08ebcba17a81" />
