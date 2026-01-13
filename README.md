# Breast-Cancer-Classification-using-Support-Vector-Machine-SVM-
This project aims to classify breast cancer tumors as Malignant or Benign using the Support Vector Machine (SVM) algorithm. The model is trained on the Breast Cancer Wisconsin dataset available in scikit-learn. The project demonstrates data preprocessing, model training, prediction, and performance evaluation.

| Library                   | Purpose                    |
| ------------------------- | -------------------------- |
| `numpy`                   | Numerical operations       |
| `pandas`                  | Data handling              |
| `sklearn.datasets`        | Load breast cancer dataset |
| `sklearn.model_selection` | Train-test split           |
| `sklearn.preprocessing`   | Feature scaling            |
| `sklearn.svm`             | SVM classifier             |
| `sklearn.metrics`         | Model evaluation           |


Algorithm Used
Support Vector Machine (SVM)
SVM finds an optimal hyperplane that separates data points into different classes with maximum margin, making it effective for classification problems.


The required libraries are imported for data loading, preprocessing, model training, and evaluation.
The Breast Cancer Wisconsin dataset is loaded using scikit-learn.
The dataset is converted into a Pandas DataFrame for easier handling.
Features and target labels are separated, and the data is split into training and testing sets.
Feature scaling is applied to standardize the data, which improves SVM performance.
An SVM classifier with a linear kernel is trained on the training data.
The trained model predicts tumor classes for the test data.
The model’s performance is evaluated using accuracy score, classification report, and confusion matrix.
