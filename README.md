Breast Cancer Classification Using Machine Learning
Project Overview

This project uses machine learning classification algorithms to predict whether a breast tumor is Benign (B) or Malignant (M) based on the provided diagnostic features.

The project demonstrates a complete machine learning workflow, including data preprocessing, train-test splitting, feature scaling, model training, evaluation, and model comparison.

Models Used

Three classification algorithms were implemented and evaluated:

Logistic Regression
Decision Tree Classifier
Random Forest Classifier

Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Jupyter Notebook / VS Code
Machine Learning Workflow

The project follows these steps:

Dataset
   ↓
Data Cleaning & Preparation
   ↓
Feature Selection
   ↓
Train/Test Split
   ↓
Feature Scaling
   ↓
Model Training
   ↓
Prediction
   ↓
Model Evaluation
   ↓
Model Comparison
Data Preprocessing


The dataset was divided into:

X → input features
y → target variable

The data was then split into training and testing sets using:

train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)

For Logistic Regression, StandardScaler was used to standardize the numerical features.

sc = StandardScaler()


X_train_scaled = sc.fit_transform(X_train)
X_test_scaled = sc.transform(X_test)

The scaler was fitted only on the training data and then used to transform the test data to avoid data leakage.

Model Performance

The models produced the following results:

Model	Training Accuracy	Testing Accuracy
Logistic Regression	98.68%	97.37%
Decision Tree	100.00%	93.86%
Random Forest	100.00%	96.49%
Results

Based on testing accuracy, Logistic Regression performed best on this dataset with an accuracy of approximately 97.37%.

Random Forest achieved 96.49%, while Decision Tree achieved 93.86%.

The Decision Tree showed a larger difference between training and testing accuracy, suggesting a higher degree of overfitting.

Classification Results
Logistic Regression

The Logistic Regression model achieved:

Training Accuracy: 98.68%
Testing Accuracy: 97.37%

Classification report:

              precision    recall  f1-score   support


           B       0.97      0.99      0.98        71
           M       0.98      0.95      0.96        43


    accuracy                           0.97       114
   macro avg       0.97      0.97      0.97       114
weighted avg       0.97      0.97      0.97       114
Model Comparison

The results show that Logistic Regression performed slightly better than Random Forest and Decision Tree on the test dataset.

Tugume Farouk
Computer Science Student
Makerere University

A small recommendation for your GitHub project

Since you're actually learning the ML process rather than just uploading a notebook, I'd reco
