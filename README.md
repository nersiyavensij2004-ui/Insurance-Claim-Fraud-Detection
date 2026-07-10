#  Insurance Claim Fraud Detection using Machine Learning

##  Project Overview

Insurance fraud is a major challenge for insurance companies, leading to significant financial losses every year. The objective of this project is to develop a machine learning model that can accurately identify fraudulent insurance claims based on customer, policy, vehicle, and accident information.

The project follows a complete end-to-end machine learning pipeline, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, explainable AI using SHAP, and fraud probability prediction.

---

##  Objectives

- Predict whether an insurance claim is fraudulent.
- Compare multiple machine learning algorithms.
- Identify the most important features contributing to fraud.
- Provide interpretable predictions using SHAP.
- Generate fraud probability scores for new claims.

---

##  Dataset

**Dataset Name:** Insurance Fraud Detection

**Source:** Kaggle

https://www.kaggle.com/datasets/arpan129/insurance-fraud-detection

**Target Variable**

- fraud_reported

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- SHAP

---

##  Project Workflow

1. Import Libraries
2. Load Dataset
3. Exploratory Data Analysis (EDA)
4. Data Cleaning
5. Handle Missing Values
6. Encode Categorical Features
7. Feature Engineering
8. Train-Test Split
9. Train Machine Learning Models
10. Evaluate Model Performance
11. Feature Importance Analysis
12. SHAP Explainability
13. Fraud Probability Prediction

---

##  Machine Learning Models

- Random Forest Classifier
- XGBoost Classifier
- LightGBM Classifier

---

##  Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve

---

##  Explainable AI

SHAP (SHapley Additive exPlanations) was used to explain the predictions made by the machine learning models and identify the most influential features contributing to fraudulent insurance claims.

---

##  Repository Structure

```
Insurance-Claim-Fraud-Detection/
│
├── Insurance_Claim_Fraud_Detection.ipynb
├── insurance_claims.csv
├── README.md
├── requirements.txt
└── .gitignore
```

---

##  How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/Insurance-Claim-Fraud-Detection.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook

```bash
jupyter notebook Insurance_Claim_Fraud_Detection.ipynb
```

---

##  Results

The machine learning models successfully identified fraudulent insurance claims. Ensemble methods such as Random Forest, XGBoost, and LightGBM achieved strong classification performance. SHAP analysis improved model interpretability by highlighting the most influential features responsible for fraud predictions.

---

##  Future Improvements

- Hyperparameter Optimization
- Cross-Validation
- Model Deployment using Streamlit
- REST API using FastAPI
- Docker Containerization
- Cloud Deployment

---

## 👩‍💻 Author

**Nersiya Vensi J**
