# 📉 Telecom Customer Churn Prediction

This project aims to **predict customer churn** in the telecom industry using a combination of traditional Machine Learning models, Deep Neural Networks (DNN), and H2O AutoML. The model helps telecom companies **identify customers at risk of leaving** and make data-driven decisions to retain them.

---

## 🚀 Project Objective

Customer churn is a critical metric in the telecom industry. A high churn rate leads to increased acquisition costs and lost revenue. The goal of this project is to:

- **Classify customers who are likely to churn**
- **Identify key drivers of churn**
- **Build a predictive system using advanced machine learning techniques**
- Leverage **deep learning** and **AutoML** for improved performance

---

## 🗂 Dataset Overview

The dataset contains information on telecom customers, including:

| Feature             | Description |
|---------------------|-------------|
| `customerID`        | Unique customer ID |
| `gender`            | Male/Female |
| `SeniorCitizen`     | 1 = Yes, 0 = No |
| `Partner`           | Has a partner (Yes/No) |
| `Dependents`        | Has dependents (Yes/No) |
| `tenure`            | Number of months with the company |
| `PhoneService`      | Has phone service (Yes/No) |
| `MultipleLines`     | Multiple phone lines (Yes/No/No phone service) |
| `InternetService`   | DSL/Fiber optic/No |
| `OnlineSecurity`    | Yes/No/No internet service |
| `OnlineBackup`      | Yes/No/No internet service |
| `DeviceProtection`  | Yes/No/No internet service |
| `TechSupport`       | Yes/No/No internet service |
| `StreamingTV`       | Yes/No/No internet service |
| `StreamingMovies`   | Yes/No/No internet service |
| `Contract`          | Month-to-month/One year/Two year |
| `PaperlessBilling`  | Yes/No |
| `PaymentMethod`     | Payment type |
| `MonthlyCharges`    | Monthly billing amount |
| `TotalCharges`      | Total amount charged |
| `Churn`             | Target variable (Yes/No) |

---

## 🧠 Project Workflow

### 1. 📊 Exploratory Data Analysis (EDA)
- Identified high churn rates among:
  - Month-to-month contracts
  - High monthly charges
  - No tech support/online security
- Correlation analysis to understand feature relationships

### 2. 🧼 Data Preprocessing
- Removed missing and inconsistent values
- Converted categorical variables using encoding
- Balanced the target variable using **SMOTE**

### 3. 🧪 Model Building
A range of models were developed and evaluated:

#### 🔹 Traditional Machine Learning Models:
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

#### 🔹 Deep Learning:
- Developed using **TensorFlow & Keras**
- 3 hidden layers with ReLU activation
- Dropout for regularization
- Early stopping and batch normalization

#### 🔹 H2O AutoML:
- Automatically trained ensemble of models
- Leaderboard view for top models
- Included GBM, DRF, XRT, Stacked Ensembles

### 4. 🧾 Evaluation Metrics
- Accuracy, Precision, Recall, F1-score
- ROC-AUC
- Confusion Matrix
- Cross-validation

---

## 📈 Results

| Model           | Accuracy | ROC-AUC | Remarks |
|------------------|----------|---------|---------|
| Logistic Regression | ~76%     | 0.82    | Good baseline |
| XGBoost            | ~80%     | 0.85    | Best traditional ML |
| Deep Neural Network | ~79%     | 0.84    | Good recall for churn |
| H2O AutoML Ensemble | ~82%     | 0.86+   | Best overall |

---

## 💡 Business Insights

- **Month-to-month** contract users had **highest churn**
- Customers without **tech support or online security** were more likely to churn
- High **monthly charges** were a key driver
- Long-tenure customers had **low churn risk**

---

## 🛠️ Tech Stack

- **Python** (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)
- **TensorFlow & Keras** (Deep Learning)
- **H2O.ai AutoML**
- **XGBoost**
- **SMOTE** for class imbalance
- **Jupyter Notebook**

---

## 📚 Learning Outcomes

- Gained expertise in:
  - Handling class imbalance
  - Model interpretability for business decisions
  - Deep learning implementation
  - AutoML tools for rapid experimentation

---

## 🙏 Acknowledgements

This project was completed under the guidance of **Kumar Sundram Sir** and **Learnbay**. Their mentorship helped me explore advanced AI techniques beyond traditional ML.

---

## 📌 Future Enhancements

- Integrate model with a web dashboard (Streamlit or Flask)
- Deploy model as an API (using FastAPI)
- Real-time churn scoring and alerting system
- SHAP or LIME for deeper model interpretability

---

## 📎 Repository Structure

Telecom_Churn_Analysis/
├── Telecom_Domain_Project.ipynb # Full Jupyter Notebook
├── data/ # Dataset folder
├── images/ # EDA and result plots
├── models/ # Saved model files
├── README.md # Project documentation


---

## 🤝 Let's Connect!

If you're working on customer analytics, churn modeling, or ML-driven business solutions — let's collaborate!

Connect with me on [LinkedIn][Sourav Kumar](https://www.linkedin.com/in/sourav-kumar-5814341b8) 
Feel free to ⭐ star this repo or open an issue for discussion.

---

#machinelearning #deeplearning #telecomanalytics #automl #h2oai #keras #tensorflow #xgboost #datascience #customerchurn #predictiveanalytics #portfolio
