# Holistic Data Preparation for Credit Risk Analysis

A comprehensive end-to-end data preparation project demonstrating how raw financial and customer data can be transformed into a clean, structured, and machine-learning-ready dataset.

## Project Overview

The objective of this project is to prepare customer credit risk data for a supervised machine learning classification task.

The project covers the complete data preparation lifecycle, including:

- Data Acquisition
- Data Understanding
- Data Cleaning
- Missing Value Imputation
- Outlier Detection and Treatment
- Feature Engineering
- Feature Scaling
- Feature Construction
- Feature Transformation
- Final Dataset Preparation
- Baseline Model Evaluation

## Dataset Information

The project uses customer credit risk data containing:

- **Original Dataset:** 5,000 rows × 15 columns
- **Target Variable:** `default_flag`
- **Target Classes:**
  - 0: 4,092
  - 1: 908
- **Missing Values:** 1,350

Additional data sources include customer metadata, loan repayment records, and regional economic information.

## Project Workflow

### 1. Data Acquisition

Collected data from multiple sources:

- CSV files
- JSON files
- SQLite database
- Local API for regional economic information

Loan repayment records were aggregated at the customer level and combined with customer information.

### 2. Data Understanding

Performed exploratory data analysis to understand:

- Dataset structure
- Data types
- Missing values
- Statistical summaries
- Feature distributions
- Data quality

### 3. Data Cleaning

Applied different missing value imputation techniques:

- Mean Imputation
- Median Imputation
- Most Frequent Imputation
- Random Sample Imputation
- KNN Imputation
- MICE Imputation

KNN imputation was selected for the cleaning workflow.

### 4. Outlier Detection and Treatment

Explored multiple outlier handling techniques:

- Z-Score Method
- IQR Method
- Percentile Filtering
- Winsorization

### 5. Feature Engineering

Created and transformed features using:

- Date Component Extraction
- Ordinal Encoding
- Label Encoding
- One-Hot Encoding
- Income Grouping
- Transaction Binning
- Credit-related Feature Creation

### 6. Feature Scaling

Implemented different scaling techniques:

- StandardScaler
- Normalizer
- MinMaxScaler
- MaxAbsScaler
- RobustScaler

### 7. Feature Construction and Transformation

Created additional features:

- Debt-to-Income Ratio
- Average Monthly Transactions
- Spending-to-Income Ratio

Applied mathematical transformations:

- Log Transformation
- Reciprocal Transformation
- Square Root Transformation
- Box-Cox Transformation
- Yeo-Johnson Transformation

Also used `ColumnTransformer` for structured preprocessing.

### 8. Final Dataset Preparation

Prepared the final machine-learning-ready dataset.

- Final Dataset: 5,000 rows × 37 columns
- Missing Values: 0
- Train-Test Split: 80:20
- Stratified Sampling
- Preprocessing fitted on training data

## Baseline Model Results

A Logistic Regression baseline model was trained using the prepared dataset.

| Evaluation Metric | Score |
|---|---:|
| ROC AUC | 0.785 |
| Recall | 0.676 |
| Precision | 0.367 |

**Model:** Logistic Regression

**Class Weight:** Balanced

## Project Files

| File | Description |
|---|---|
| `Holistic_Data_Preparer.ipynb` | Complete project notebook |
| `customer_credit_risk.csv` | Original customer credit risk dataset |
| `combined_credit_data.csv` | Combined dataset |
| `cleaned_data.csv` | Cleaned dataset |
| `outlier_treated_data.csv` | Dataset after outlier treatment |
| `engineered_data.csv` | Feature-engineered dataset |
| `scaled_data.csv` | Scaled dataset |
| `constructed_data.csv` | Dataset after feature construction |
| `final_dataset.csv` | Final machine-learning-ready dataset |
| `loan_repayments.db` | SQLite loan repayment database |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SQLite
- Jupyter Notebook
- Data Profiling

## Installation and Execution

### 1. Clone the Repository

```bash
git clone <your-repository-url>