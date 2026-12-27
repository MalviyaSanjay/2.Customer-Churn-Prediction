# Customer Churn Prediction

### Install Dependencies

```bash
pip install -r requirements.txt
```

This command installs all required Python libraries listed in `requirements.txt`.

## Project Overview

Customer Churn Prediction is a Machine Learning project that predicts whether a customer is likely to leave a telecommunications company.

The goal of this project is to identify customers who may stop using the company's services and help businesses improve customer retention.

## Project Objectives

- Analyze customer data using Exploratory Data Analysis (EDA).
- Identify important factors affecting customer churn.
- Perform data cleaning and preprocessing.
- Build multiple Machine Learning classification models.
- Compare model performance using evaluation metrics.
- Optimize the Random Forest model using GridSearchCV.
- Predict customer churn using the trained model.

## Dataset

**Dataset:** Telco Customer Churn

- Total Records: 7,043
- Original Columns: 21
- Target Variable: Churn
- Problem Type: Binary Classification

## Technologies Used

- **Python** – Programming Language
- **Pandas** – Data Manipulation
- **NumPy** – Numerical Computing
- **Matplotlib** – Data Visualization
- **Seaborn** – Statistical Visualization
- **Scikit-learn** – Machine Learning
- **Jupyter Notebook** – Development Environment
- **Joblib** – Model Serialization

## Machine Learning Algorithms

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Optimized Random Forest Classifier

## Model Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix

## Project Workflow

1. Data Collection
2. Data Loading
3. Data Cleaning
4. Handling Missing Values
5. Exploratory Data Analysis (EDA)
6. Data Visualization
7. Feature Engineering
8. Categorical Encoding
9. Train-Test Split
10. Feature Scaling
11. Model Building
12. Model Evaluation
13. Hyperparameter Tuning
14. Model Comparison
15. Churn Prediction
16. Model Saving and Deployment Preparation

## Project Structure

```text
2.Customer-Churn-Prediction/
│
├── Dataset/
├── Notebook/
├── Visualizations/
├── best_churn_model.pkl
├── model_performance_report.csv
└── README.md
```

## Project Visualizations

### 1. Model Comparison – F1 Score vs Recall

![Model Comparison](Visualizations/model_comparison.png)

### 2. ROC Curve Comparison

![ROC Curve](Visualizations/roc_curve_comparison.png)

### 3. Feature Importance

![Feature Importance](Visualizations/feature_importance.png)

### 4. Confusion Matrix

![Confusion Matrix](Visualizations/confusion_matrix.png)

## How to Run the Project

### 1. Clone Repository

```bash
git clone https://github.com/MalviyaSanjay/2.Customer-Churn-Prediction.git
```

### 2. Navigate to Project Folder

```bash
cd 2.Customer-Churn-Prediction
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter joblib
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

Open `Notebooks/Customer_Churn_Analysis.ipynb` and run the cells.

## Author

**Sanjay Malviya**

- GitHub: [Sanjay Malviya](https://github.com/MalviyaSanjay)
- LinkedIn: [Sanjay Malviya](https://www.linkedin.com/in/malviyasanjay)
