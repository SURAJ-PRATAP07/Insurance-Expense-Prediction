# Insurance Expense Prediction using Machine Learning

An end-to-end Machine Learning project that predicts annual medical insurance expenses based on customer demographics and lifestyle factors. The project covers the complete machine learning lifecycle, including data preprocessing, exploratory data analysis (EDA), model development, evaluation, and deployment through an interactive multi-page Streamlit application.

---

## Live Demo

### Streamlit Application

https://insurance-expense-prediction-ml-zrbzm6yegappz8sgd8mabtd.streamlit.app/

### GitHub Repository

https://github.com/KratikaSingh12/insurance-expense-prediction-ml

---

## Project Overview

This project predicts an individual's annual medical insurance expenses using Machine Learning based on the following customer attributes:

- Age
- Gender
- BMI
- Number of Children
- Smoking Status
- Region

The project demonstrates the complete machine learning workflow, from data preprocessing and exploratory analysis to model deployment using Streamlit.

---

## Key Features

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Model Training and Evaluation
- Multiple Regression Models
- XGBoost-based Final Prediction Model
- Interactive Multi-page Streamlit Application
- Real-time Insurance Expense Prediction
- Interactive Plotly Visualizations
- Customer Analytics Dashboard
- Business Insights
- Downloadable Prediction Report

---

## Dataset

### Input Features

- Age
- Gender
- BMI
- Number of Children
- Smoking Status
- Region

### Target Variable

- Insurance Charges

---

## Machine Learning Models

The following regression models were trained and evaluated:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Random Forest Regressor
- XGBoost Regressor

### Final Model

**XGBoost Regressor**

**Performance:** R² Score ≈ **0.90**

---

## Analytics Dashboard

The interactive analytics dashboard includes:

- Customer Summary Metrics
- Average Insurance Expense by Smoking Status
- Average Insurance Expense by Age Group
- BMI vs Insurance Expense Analysis
- Feature Correlation Heatmap
- Business Insights and Trends

---

## Streamlit Application

The deployed web application consists of the following modules:

- Home
- Insurance Expense Prediction
- Analytics Dashboard
- BMI vs Insurance Expense Analysis
- Age Group Analysis
- Smoking Status Analysis
- Feature Correlation Heatmap
- Insurance Expense Conversion (INR)
- Downloadable Prediction Report

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Plotly
- Streamlit
- Matplotlib
- Jupyter Notebook
- Pickle

---

## Project Structure

```text
insurance-expense-prediction-ml/
│
├── streamlit_app.py
├── insurance.csv
├── insurance_expense_model.pkl
├── Insurance Expense Prediction.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Model Training
6. Model Evaluation
7. Model Selection
8. Model Serialization (.pkl)
9. Streamlit Application Development
10. Deployment on Streamlit Community Cloud

---

## Key Insights

- Smoking status is the strongest predictor of insurance expenses, with smokers incurring significantly higher medical costs than non-smokers.
- Insurance expenses generally increase with age.
- BMI and age exhibit a stronger correlation with insurance charges than the number of children.
- XGBoost outperformed the other regression models, achieving an R² score of approximately **0.90**.

---

## Author

**Kratika Singh**