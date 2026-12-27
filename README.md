# Customer Churn Prediction 📊

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

Customer Churn Prediction is a Machine Learning classification project that predicts whether a customer is likely to leave a telecommunications company.

The main objective is to identify customers who are at risk of leaving the company and help businesses improve customer retention through data-driven insights.

This project covers the complete Machine Learning workflow, including data cleaning, exploratory data analysis, feature engineering, model building, evaluation, hyperparameter tuning, and prediction.

## 🎯 Project Objectives

- Analyze customer data using Exploratory Data Analysis (EDA).
- Identify important factors influencing customer churn.
- Clean and preprocess raw customer data.
- Perform feature engineering and categorical encoding.
- Build multiple Machine Learning classification models.
- Evaluate and compare model performance.
- Optimize Random Forest using GridSearchCV.
- Predict customer churn using a trained model.

## 📂 Dataset Information

**Dataset:** Telco Customer Churn

- Total Records: 7,043
- Original Columns: 21
- Target Variable: `Churn`
- Problem Type: Binary Classification

The target variable indicates whether a customer has left the company.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development Environment |
| Joblib | Model Saving |

## 🤖 Machine Learning Algorithms

The following classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Optimized Random Forest Classifier

### Hyperparameter Tuning

GridSearchCV was used to optimize the Random Forest model by testing different hyperparameter combinations.

## 📊 Model Evaluation Metrics

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix

F1 Score and Recall were also compared to understand how effectively the models identify customers likely to churn.

## 🔄 Project Workflow

1. Data Collection
2. Data Loading
3. Data Cleaning
4. Missing Value Handling
5. Exploratory Data Analysis (EDA)
6. Data Visualization
7. Feature Engineering
8. Categorical Encoding
9. Train-Test Split
10. Feature Scaling
11. Model Building
12. Model Evaluation
13. Cross-Validation
14. Hyperparameter Tuning
15. Model Comparison
16. Customer Churn Prediction
17. Model Saving

## 📈 Project Visualizations

### 1. Model Comparison – F1 Score vs Recall

![Model Comparison](Visualizations/model_comparison.png)

### 2. ROC Curve Comparison

![ROC Curve](Visualizations/roc_curve_comparison.png)

### 3. Feature Importance

![Feature Importance](Visualizations/feature_importance.png)

### 4. Confusion Matrix

![Confusion Matrix](Visualizations/confusion_matrix.png)

## 📁 Project Structure

```text
2.Customer-Churn-Prediction/
│
├── Dataset/
│   └── Telco-Customer-Churn.csv
│
├── Notebook/
│   └── Customer_Churn_Analysis.ipynb
│
├── Visualizations/
│   ├── model_comparison.png
│   ├── roc_curve_comparison.png
│   ├── feature_importance.png
│   └── confusion_matrix.png
│
├── best_churn_model.pkl
├── model_performance_report.csv
├── requirements.txt
└── README.md
```

## ⚙️ How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/MalviyaSanjay/2.Customer-Churn-Prediction.git
```

### 2. Navigate to Project Folder

```bash
cd 2.Customer-Churn-Prediction
```

### 3. Create Virtual Environment (Optional)

```bash
python -m venv .venv
```

Activate on Windows:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

`Notebook/Customer_Churn_Analysis.ipynb`

Run the notebook cells to explore the analysis and model-building process.

## 💾 Saved Model

The optimized Random Forest model is saved as:

`best_churn_model.pkl`

The model can be loaded using Joblib:

```python
import joblib

model = joblib.load('best_churn_model.pkl')
```

## 📑 Model Performance Report

The model comparison results are available in:

`model_performance_report.csv`

This report contains Accuracy, Precision, Recall, F1 Score, and ROC-AUC metrics for the trained models.

## 💡 Key Learnings

- Data cleaning and preprocessing
- Exploratory Data Analysis
- Data visualization and business insights
- Feature engineering and encoding
- Supervised Machine Learning
- Classification algorithms
- Model evaluation and comparison
- Cross-validation
- Hyperparameter optimization
- Model serialization using Joblib

## 🚀 Future Improvements

- Build an interactive Streamlit web application.
- Deploy the trained model using a cloud platform.
- Add real-time customer churn predictions.
- Improve model performance through advanced feature engineering.

## 👨‍💻 Author

**Sanjay Malviya**

- GitHub: [Sanjay Malviya](https://github.com/MalviyaSanjay)
- LinkedIn: [Sanjay Malviya](https://www.linkedin.com/in/malviyasanjay)

---

⭐ If you find this project useful, feel free to explore the repository and give it a star!
