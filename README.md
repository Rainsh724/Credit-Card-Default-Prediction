# 💳 Credit Card Default Prediction Project
https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset

## 📌 Project Overview
This project focuses on **predicting credit card defaults** using machine learning techniques.  
The workflow covers the complete pipeline: from exploratory data analysis (EDA) to feature engineering, resampling for class imbalance, model training, and evaluation.  

Models are trained and evaluated with careful handling of imbalanced data and multiple evaluation metrics to ensure robustness.

### Workflow:
1. **Exploratory Data Analysis (EDA)**  
   - Data cleaning, imbalance check, correlation & multicollinearity analysis  
   - Outlier detection and distribution checks  
2. **Feature Engineering**  
   - Handling numerical & categorical variables  
   - Feature selection for dimensionality reduction  
3. **Resampling Strategies**  
   - SMOTE, oversampling, undersampling, and comparison  
4. **Baseline Models**  
   - Model comparison with **LazyClassifier**  
5. **Model Training**  
   - Final model selection and training  
   - Saving trained models with `joblib`  
6. **Evaluation**  
   - Performance assessment on test data  
   - Metrics: Accuracy, Precision, Recall, F1-score, ROC AUC  
   - Interpretability: Permutation Importance, Lift & Gain charts  

---

## 📊 Dataset
The dataset contains information on credit card clients, including demographic features, payment history, and financial data.  

- **Target Variable**: `default.payment.next.month` (binary classification: default vs non-default)  
- **Key Challenges**:  
  - Severe **class imbalance** (far fewer defaults than non-defaults)  
  - Correlated features  

---

## 📂 File Descriptions

- **`EDA_CreditCard.ipynb`**  
  - Loads and inspects dataset  
  - Checks for class imbalance  
  - Categorical feature cleaning  
  - Univariate analysis (skewness, outliers)  
  - Correlation & multicollinearity analysis  

- **`Train_CreditCard.ipynb`**  
  - Feature engineering (numerical + categorical)  
  - Preprocessing pipeline  
  - Different resampling strategies (SMOTE, undersampling, oversampling)  
  - Feature selection  
  - Baseline model testing with **LazyClassifier**  
  - Final model training and evaluation  
  - Saves trained models  

- **`Evaluation.CreditCard.ipynb`**  
  - Loads saved models  
  - Evaluates on test data  
  - Computes metrics: Accuracy, Precision, Recall, F1-score, ROC AUC  
  - Model interpretability with **Permutation Importance**  
  - Visualizations: Precision-Recall, ROC, Lift, and Gain charts  

---

## 📈 Evaluation Metrics

- **Accuracy** – Overall correctness of predictions  
- **Precision** – Ratio of true defaults among predicted defaults  
- **Recall** – Ability to detect actual defaults  
- **F1-score** – Balance between precision and recall  
- **ROC AUC** – Discrimination power between classes  

---

## 🚀 How to Run

1. Run **`EDA_CreditCard.ipynb`** to perform exploratory data analysis.  
2. Run **`Train_CreditCard.ipynb`** to preprocess data, apply resampling, select features, and train models.  
   - Trained models will be saved automatically.  
3. Run **`Evaluation.CreditCard.ipynb`** to evaluate the saved models and generate metrics & charts.  

---

## 📌 Notes
- The project demonstrates the importance of **handling class imbalance** in credit risk modeling.  
- Resampling strategies are compared to find the most effective approach.  
- Final models are evaluated with a strong focus on **precision, recall, and interpretability**, making the solution suitable for risk-sensitive financial applications.  
