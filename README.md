# End-to-End Machine Learning Project – Customer Churn Prediction

## Devixo Solutions | AI/ML Internship Program | Task 03

## Project Overview

This project focuses on developing an end-to-end Machine Learning solution to predict customer churn using the IBM Telco Customer Churn dataset.

Customer churn occurs when customers discontinue a company's services. Predicting customer churn helps businesses identify customers who are likely to leave and develop strategies to improve customer retention.

The project covers the complete machine learning workflow, including data preprocessing, exploratory data analysis, feature engineering, feature selection, model training, evaluation, hyperparameter tuning, and model saving.

## Objectives

- Develop an end-to-end machine learning project.
- Load and understand a real-world dataset.
- Perform data cleaning and preprocessing.
- Handle missing values and duplicate records.
- Apply exploratory data analysis (EDA).
- Perform feature engineering and feature selection.
- Apply feature scaling.
- Train and compare multiple machine learning algorithms.
- Evaluate model performance using classification metrics.
- Perform cross-validation.
- Optimize model performance using GridSearchCV.
- Analyze feature importance.
- Save and reuse the trained machine learning model.

## Dataset Description

**Dataset Name:** IBM Telco Customer Churn

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

**Dataset Information:**
- Total Records: 7,043
- Total Features: 21
- Target Variable: `Churn`
- Problem Type: Binary Classification

The dataset contains customer information, subscribed services, account details, payment methods, and churn status.

**Target Variable:**
- `Yes` – Customer has discontinued the service.
- `No` – Customer continues using the service.

## Technologies and Libraries

The following tools and libraries were used:

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning |
| Joblib | Model saving and loading |
| Jupyter Notebook | Development environment |
| Git & GitHub | Version control and project hosting |

## Machine Learning Workflow

The project follows these steps:

1. Dataset Collection and Loading
2. Data Understanding and Inspection
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. Feature Selection
7. Feature Scaling
8. Train-Test Splitting (80:20)
9. Machine Learning Model Training
10. Model Evaluation
11. Cross-Validation
12. Hyperparameter Tuning
13. Feature Importance Analysis
14. Model Saving and Prediction Testing

## Machine Learning Algorithms

Four classification algorithms were implemented and compared:

**1. Random Forest Classifier**

An ensemble learning algorithm that combines multiple decision trees to improve prediction performance.

**2. Support Vector Machine (SVM)**

A classification algorithm that identifies an optimal decision boundary between different classes.

**3. Gradient Boosting Classifier**

An ensemble algorithm that builds models sequentially to correct previous prediction errors.

**4. Decision Tree Classifier**

A tree-based algorithm that makes predictions through a sequence of feature-based decisions.

## Model Evaluation Metrics

The models were evaluated using the following classification metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

Stratified K-Fold Cross-Validation was used to assess model reliability, while GridSearchCV was applied for hyperparameter optimization.

## Project Structure

```text
Task_03_AI_ML/
│
├── dataset/
│   └── Telco-Customer-Churn.csv
│
├── notebook/
│   └── task03.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── model_training.py
│   └── evaluation.py
│
├── models/
│   └── best_churn_model.joblib
│   └── best_churn_model.pkl
│
├── images/
│   ├── churn_distribution.png
│   ├── tenure_churn.png
│   ├── model_comparison.png
│   ├── confusion_matrix.png
│   └── feature_importance.png
│
├── report/
│   └── Task_03_Report.pdf
│
└── README.md
```

*Note: The structure above is the recommended organization. Include only files and folders that actually exist in your repository.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Task_03_AI_ML
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

`notebook/task03.ipynb`

Run the cells sequentially to execute the complete machine learning workflow.

## Results and Analysis

The project compares four machine learning algorithms to identify the most suitable model for customer churn prediction.

Model performance is assessed using accuracy, precision, recall, F1-score, ROC-AUC, and cross-validation results.

The final model is selected based on its overall predictive performance and ability to identify customers likely to churn.

**Best Performing Model:** [SVM]

**Test Accuracy:** [0.7431]

**F1-Score:** [0.608]

**ROC-AUC:** [0.8049]

## Model Saving

The selected model is saved using the Joblib library.

```python
import joblib

joblib.dump(best_model, 'models/best_churn_model.joblib')
```

The saved model can be loaded for future predictions:

```python
model = joblib.load('models/best_churn_model.joblib')
```

The saved model should include the complete preprocessing pipeline so that new input data receives the same transformations used during training.

## Limitations

- The dataset contains a limited number of customer records.
- Customer behavior may change over time.
- Some important factors influencing churn may not be available.
- Predictions may contain false positives and false negatives.
- The current project does not include a live production deployment.
- Model performance depends on the quality and representativeness of the training data.

## Future Improvements

- Use larger and more diverse customer datasets.
- Apply advanced feature engineering techniques.
- Handle class imbalance using SMOTE or class weights.
- Experiment with XGBoost and LightGBM.
- Improve hyperparameter optimization.
- Implement Explainable AI using SHAP or LIME.
- Develop an interactive Streamlit web application.
- Integrate real-time customer data.
- Implement model monitoring and periodic retraining.

## Project Documentation

A detailed PDF report is included in the `report/` directory.

It documents the dataset, workflow, preprocessing, feature engineering, model selection, evaluation results, limitations, and future improvements.

## Conclusion

This project demonstrates the complete machine learning development lifecycle through a real-world customer churn prediction problem.

It provides practical experience in Python programming, data preprocessing, exploratory data analysis, feature engineering, classification algorithms, model evaluation, cross-validation, hyperparameter tuning, and model saving.

The project highlights how machine learning can help businesses identify customers at risk of leaving and make data-driven decisions to improve customer retention.

---

## Author

**Name:** Iqra Irfan

**Organization:** Devixo Solutions

**Program:** AI/ML Internship

**Task:** Task 03 – End-to-End Machine Learning Project

**Domain:** Artificial Intelligence & Machine Learning

---

*Developed as part of the Devixo Solutions AI/ML Internship Program.*
