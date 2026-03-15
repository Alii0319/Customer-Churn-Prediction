# 🏦 Bank Customer Churn Prediction Project

## 📌 Project Overview
Customer churn prediction is a critical challenge for financial institutions. Since retaining existing customers is more cost-effective than acquiring new ones, this project builds a **Machine Learning model** to predict churn based on demographic and behavioral data.

---

## ⚙️ Project Workflow

### 1. Data Loading & Preprocessing
* **Dataset:** `Churn_Modelling.csv`
* **Cleaning:** Handled missing values, data type corrections, and feature selection.
* **Feature Engineering:** * **Categorical:** `Geography`, `Gender` (Encoded via **OneHotEncoder**).
    * **Numerical:** `Age`, `NumOfProducts`, `HasCrCard`, `IsActiveMember`.

### 2. Exploratory Data Analysis (EDA)
* **Univariate:** Distribution plots and boxplots for outlier detection.
* **Multivariate:** Analyzed relationships between `Age`, `Active Membership`, and `Churn Rate`.

### 3. Handling Class Imbalance
* To address the imbalance in churn data, **SMOTE (Synthetic Minority Oversampling Technique)** was applied to generate synthetic samples for the minority class, ensuring the model doesn't become biased towards non-churners.

### 4. Machine Learning Pipeline
A robust **Scikit-learn Pipeline** was implemented including:
* **ColumnTransformer** for preprocessing.
* **SMOTE** for balancing.
* **XGBoost Classifier** as the core model.

**Key Hyperparameters:**
* `n_estimators`: 500 | `max_depth`: 4 | `learning_rate`: 0.03 | `subsample`: 0.8

---

## 📊 Model Performance & Evaluation

### 🛠️ Threshold Optimization
Instead of the default 0.5, the decision threshold was tuned to balance **Precision** and **Recall** based on business needs.
* **Final Threshold:** `0.50`
* **ROC-AUC Score:** `0.85` (Excellent class separation).

### 📈 Model Results (Final Report)
| Metric | Score (Class 1 - Churn) |
| :--- | :--- |
| **Precision** | 0.59 |
| **Recall** | 0.65 |
| **F1-Score** | 0.62 |
| **Accuracy** | 84% |

### 🔍 Generalization Check (Overfitting Test)
* **Training Accuracy:** 88.11%
* **Test Accuracy:** 86.71%
* **Gap:** **1.41%** (Indicates excellent generalization and no overfitting).

---

## 💡 Key Insights & Feature Importance
The model identified the following as top drivers for churn:
1. **IsActiveMember** (Strongest predictor)
2. **Age**
3. **Geography (Germany)**
4. **NumOfProducts**

---

## 🛠️ Technologies Used
* **Languages:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Imbalanced-learn, XGBoost
* **Deployment Ready:** Model exported via **Pickle** for real-time inference.