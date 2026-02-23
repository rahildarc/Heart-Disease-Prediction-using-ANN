💓 Heart Disease Prediction using Artificial Neural Network (ANN)
📌 Project Overview

This project focuses on predicting the presence of heart disease using an Artificial Neural Network (ANN) built with TensorFlow and Keras.

Cardiovascular diseases are one of the leading causes of death worldwide. Early detection can significantly improve treatment outcomes. This model analyzes patient medical attributes and predicts whether a person is likely to have heart disease.

🧠 Problem Statement

To build a binary classification model that predicts:

0 → No Heart Disease

1 → Heart Disease Present

using structured medical dataset features.

📊 Dataset Information

Total Records: 303

Features: 13 Medical Attributes

Target Variable: target

Features Used:

Age

Sex

Chest Pain Type (cp)

Resting Blood Pressure (trestbps)

Cholesterol (chol)

Fasting Blood Sugar (fbs)

Resting ECG (restecg)

Maximum Heart Rate (thalach)

Exercise Induced Angina (exang)

ST Depression (oldpeak)

Slope

Number of Major Vessels (ca)

Thalassemia (thal)

🔍 Data Preprocessing

Checked for missing values (No null values found ✅)

Feature scaling using StandardScaler

Train-Test Split:

70% Training

30% Testing

Random State: 0

🏗️ Model Architecture

Artificial Neural Network built using Keras Sequential API:

Input Layer → 13 Features

Hidden Layer 1 → 8 Neurons (ReLU)

Hidden Layer 2 → 14 Neurons (ReLU)

Output Layer → 1 Neuron (Sigmoid)

Compilation:

Optimizer: Adam

Loss Function: Binary Crossentropy

Metrics: Accuracy

Training:

Epochs: 100

Batch Size: 8

📈 Model Performance
Confusion Matrix:
	Predicted 0	Predicted 1
Actual 0	37	7
Actual 1	4	43
✅ Final Accuracy:

87.91%

The model demonstrates strong classification performance in predicting heart disease risk.

🛠️ Technologies Used

Python

TensorFlow

Keras

NumPy

Pandas

Scikit-learn

Matplotlib

Google Colab

🚀 Key Highlights

Implemented ANN from scratch

Applied feature scaling

Evaluated using confusion matrix

Achieved ~88% test accuracy

Medical data classification problem

🔮 Future Improvements

Hyperparameter tuning

Cross-validation

Dropout layers to reduce overfitting

Model deployment using Flask/Streamlit

Integration into a healthcare web application

👨‍💻 Author

Shahid Bashir
B.Tech & M.Tech in Computer Science Engineering
Specialized in Machine Learning & AI
