# Titanic Survivors Prediction Project

This project predicts whether a passenger survived the Titanic disaster using **Machine Learning**. It was developed as part of my AI learning journey to explore **feature engineering**, **model evaluation**, and **hyperparameter tuning**.

## 📌 Project Overview
The goal of this project was not only to build a predictive model but to understand **how different preprocessing steps and parameter choices affect performance**.

## 📂 Dataset
- **Source:** [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic)
- Contains passenger information such as age, gender, ticket class, fare, cabin, and more.

## ⚙️ Steps & Methodology

### 1. Data Preprocessing
- **Missing Values Handling:**
  - Used `median` imputation for numerical columns like `Age` after checking for outliers using **boxplots**.
  - Filled missing categorical features with the most frequent value.
- **Feature Encoding:**
  - Applied **One-Hot Encoding** for categorical variables.
- **Feature Engineering:**
  - Extracted **titles** from names (e.g., Mr, Mrs, Miss, etc.).
  - Created **FamilySize** from `SibSp` and `Parch`.
  - Grouped passengers into **Age Bands**.
  - Extracted **cabin letters** from the Cabin column.

### 2. Model Building
Tested multiple models:
- **Logistic Regression**
- **Random Forest Classifier**
- **XGBoost Classifier**

### 3. Model Evaluation
- Used **Stratified 5-Fold Cross-Validation** to ensure robust performance evaluation.
- Compared models using accuracy scores.
- Visualized confusion matrices and feature importances.

### 4. Hyperparameter Tuning
- Applied **RandomizedSearchCV** to optimize model parameters.
- Compared performance **before** and **after** tuning:
  - **Random Forest Accuracy (Before Tuning):** ~82.7%  
  - **Random Forest Accuracy (After Tuning):** ~81.6% (slightly lower due to randomness in search, but more robust settings found)
  - **Best Cross-Validation Score for Random Forest:** ~83.8%

### 5. Model Saving
- Saved final trained models using **joblib** for easy reuse and deployment.

## 📊 Key Learnings
- **Cross-validation** provides more reliable performance estimates than a single train-test split.
- **Feature engineering** has a significant impact on accuracy.
- **Hyperparameter tuning** is essential, but wrong parameter ranges can reduce performance.
- Visualization helps in understanding **why** the model behaves a certain way.

## 🛠️ Tools & Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn
- XGBoost
- joblib
