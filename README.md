# Customer Churn Prediction

## Project Overview

This project focuses on predicting customer churn using Machine Learning algorithms. Customer churn prediction helps businesses identify customers who are likely to leave a service or company.

The project demonstrates:
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature Encoding
- Model Training
- Feature Importance Analysis
- Customer Churn Prediction

---

# Business Problem

Customer retention is critical for business growth. Losing customers impacts revenue and increases acquisition costs.

This ML model predicts whether a customer is likely to churn based on:
- Monthly Bill
- Contract Type
- Support Calls
- Internet Usage

---

# Dataset Features

| Feature | Description |
|---|---|
| monthly_bill | Monthly payment amount |
| contract_type | Monthly or Yearly contract |
| support_calls | Number of customer support calls |
| internet_usage | Internet usage amount |
| churn | Target variable |

---

# Machine Learning Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Encoding
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Feature Importance Analysis
9. Prediction System

---

# Algorithms Used

- Logistic Regression
- Random Forest Classifier

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

# Run Project

```bash
jupyter notebook
```

Open the notebook and run all cells.

---

# Model Evaluation Metrics

- Accuracy Score
- Classification Report
- Confusion Matrix

---

# Feature Importance

The project uses Random Forest Feature Importance to identify the most important factors affecting customer churn.

---

# Future Improvements

- Deploy using Flask or FastAPI
- Add Deep Learning Model
- Use Real Telecom Dataset
- Hyperparameter Tuning
- Add Streamlit Dashboard

---

# Project Structure

```bash
Customer-Churn-Prediction/
│
├── customer_churn_prediction.ipynb
├── README.md
└── dataset.csv
```

---

# Requirements File

Create `requirements.txt`

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

# Author

Sagar Kamble

---

# License

This project is open-source and free to use.
