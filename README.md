# 🧠 Deep Learning Loan Approval System

This project predicts whether a loan application should be approved or rejected using multiple machine learning and deep learning models.  
It is trained on a **Sri Lankan microfinance dataset** and includes both a **Flask web interface** and a **terminal-based predictor**.

---

## 📊 Overview

The goal of this project is to automate the loan approval process using data-driven insights.  
The system evaluates applicant details such as income, family size, employment, debt ratio, and other socio-economic features to determine loan eligibility.  
It combines both traditional ML models and a Deep Neural Network (DNN) for improved accuracy and robustness.

---

## 🧩 Features

- Data preprocessing and feature scaling  
- Feature selection and encoding using label encoders  
- Model training and evaluation using:
  - Logistic Regression  
  - Random Forest  
  - XGBoost  
  - Deep Neural Network (Keras)
- Flask web app for real-time predictions  
- Visual insights:
  - ROC Curves  
  - Confusion Matrices  
  - Feature Importance plots

---

## 🧠 Technologies Used

- **Python 3.x**  
- **TensorFlow / Keras**  
- **Scikit-learn**  
- **Pandas & NumPy**  
- **Matplotlib / Seaborn**  
- **Flask (for web UI)**  

---

## ⚙️ Project Structure

DLSYSTEM/
├── models/
│ ├── feature_names.pkl
│ ├── label_encoders.pkl
│ ├── model_logistic_regression.pkl
│ ├── model_random_forest.pkl
│ ├── model_xgboost.pkl
│ ├── model_neural_network.h5
│ └── scaler.pkl
│
├── templates/
│ └── index.html
│
├── app.py # Flask web application
├── predict_terminal.py # Command-line prediction script
├── train_models.py # Model training script
├── generate_dataset.py # Data preprocessing and feature generation
├── srilanka_microfinance_loans.csv # Dataset
│
├── confusion_matrices.png
├── feature_importance.png
├── roc_curves.png
│
├── requirements.txt
└── README.md


---

## 🚀 How to Run the Project

### 🔹 1. Clone the Repository
```bash
git clone https://github.com/Nadun00/deep-learning-loan-approval-system.git
cd DLSYSTEM
