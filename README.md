# 🌦️ Rainfall Prediction Classifier using Machine Learning with Python

> Final Project completed as part of the IBM Machine Learning with Python course.

---

# 📌 Project Overview

This project focuses on building a Machine Learning classification model to predict rainfall using real-world Australian weather data. The dataset was sourced from the Australian Government’s Bureau of Meteorology and contains historical weather observations from multiple locations across Australia.

The project demonstrates the complete Machine Learning workflow including:

- Data preprocessing
- Feature engineering
- Handling categorical and numerical variables
- Building ML pipelines
- Hyperparameter tuning using GridSearchCV
- Model evaluation and comparison

The final solution predicts whether it will rain based on historical weather conditions using both:

- Random Forest Classifier
- Logistic Regression

---

# 🎯 Objectives

The main objectives of this project were to:

- Explore and preprocess real-world weather datasets
- Perform feature engineering for better prediction performance
- Build reusable ML pipelines using Scikit-learn
- Apply Grid Search Cross Validation for hyperparameter optimization
- Evaluate classification performance using multiple metrics
- Compare different classification algorithms

---

# 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# 📂 Dataset Information

The dataset contains weather observations collected between **2008 – 2017** and includes features such as:

- Temperature
- Humidity
- Wind Speed
- Pressure
- Sunshine
- Rainfall
- Cloud Cover
- Wind Direction

### 🎯 Target Variable

- `RainToday` → Predicts whether it will rain or not.

---

# ⚙️ Project Workflow

## 1️⃣ Data Cleaning

- Removed rows with missing values
- Filtered data for selected Melbourne-region locations
- Converted date columns into seasonal categories

---

## 2️⃣ Feature Engineering

Created a new feature:

- `Season` → Summer, Autumn, Winter, Spring

---

## 3️⃣ Data Preprocessing

Implemented:

- Standard Scaling for numerical features
- One-Hot Encoding for categorical variables

---

## 4️⃣ Pipeline Creation

Built end-to-end ML pipelines using:

- `Pipeline`
- `ColumnTransformer`

---

## 5️⃣ Model Training

Trained and optimized:

- Random Forest Classifier
- Logistic Regression

---

## 6️⃣ Hyperparameter Tuning

Used:

- `GridSearchCV`
- `StratifiedKFold`

---

## 7️⃣ Model Evaluation

Evaluated models using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

# 📊 Model Performance

## ✅ Random Forest Classifier

| Metric | Score |
|---|---|
| Accuracy | 84% |
| Cross Validation Score | 85% |

### Best Parameters

```python
{
    'classifier__max_depth': 20,
    'classifier__min_samples_split': 2,
    'classifier__n_estimators': 100
}
```

---

## ✅ Logistic Regression

| Metric | Score |
|---|---|
| Accuracy | 83% |

---

# 📈 Classification Report (Random Forest)

```text
              precision    recall  f1-score   support

         No       0.86      0.95      0.90      1154
        Yes       0.75      0.51      0.61       358

    accuracy                           0.84      1512
   macro avg       0.81      0.73      0.76      1512
weighted avg       0.84      0.84      0.83      1512
```

---

# 🔍 Key Insights

- Random Forest performed slightly better than Logistic Regression.
- The dataset was imbalanced, with significantly more "No Rain" samples.
- Feature engineering improved seasonal prediction capability.
- Ensemble methods like Random Forest handled the dataset more effectively.

---

# 🧠 Skills Gained

Through this project, I gained practical experience in:

## 🔹 Machine Learning

- Supervised Learning
- Classification Models
- Model Optimization
- Cross Validation Techniques

---

## 🔹 Data Preprocessing

- Handling missing values
- Feature engineering
- Encoding categorical data
- Feature scaling

---

## 🔹 Scikit-learn

- Building ML pipelines
- Using ColumnTransformer
- Hyperparameter tuning with GridSearchCV
- Implementing Random Forest & Logistic Regression

---

## 🔹 Model Evaluation

- Confusion Matrix analysis
- Precision vs Recall trade-offs
- Feature importance interpretation
- Classification report analysis

---

## 🔹 Python Data Analysis

- Data manipulation using Pandas
- Data visualization using Matplotlib & Seaborn
- Exploratory Data Analysis (EDA)

---

# 📷 Visualizations Included

- Confusion Matrix
- Feature Importance Graph
- Classification Reports

---

# 🚀 Future Improvements

Potential enhancements for this project include:

- Using advanced ensemble models like XGBoost
- Applying missing value imputation instead of dropping rows
- Using time-series forecasting techniques
- Deploying the model using Flask or Streamlit
- Expanding feature engineering for improved recall

---

# 🎓 Course Information

This project was completed as part of the:

## IBM Machine Learning with Python

The course provided hands-on exposure to:

- Real-world Machine Learning workflows
- Predictive modeling
- Data preprocessing
- Hyperparameter optimization
- Model evaluation techniques
