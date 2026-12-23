# Holistic Data Preparer
### End-to-End Data Preparation for Credit Risk Analysis

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

---

## 1. Project Overview

**Holistic Data Preparer** is an end-to-end data preparation project focused on transforming raw customer credit risk data into a clean, structured, and machine-learning-ready dataset.

The project demonstrates a complete data preparation workflow, from collecting and integrating data from multiple sources to data cleaning, outlier treatment, feature engineering, feature scaling, feature transformation, and baseline model evaluation.

### Project Objectives

- Integrate data from multiple data sources.
- Understand and assess data quality.
- Handle missing values using different imputation techniques.
- Detect and treat statistical outliers.
- Perform feature engineering and feature construction.
- Apply feature scaling and mathematical transformations.
- Prepare a machine-learning-ready dataset.
- Evaluate a baseline classification model.

---

## 2. Project Workflow

```text
Raw Data Sources
       |
       v
Data Acquisition & Integration
       |
       v
Data Understanding & Profiling
       |
       v
Data Cleaning & Imputation
       |
       v
Outlier Detection & Treatment
       |
       v
Feature Engineering
       |
       v
Feature Scaling
       |
       v
Feature Construction
       |
       v
Feature Transformation
       |
       v
Final Dataset Preparation
       |
       v
Train-Test Split
       |
       v
Logistic Regression
       |
       v
Model Evaluation
```

---

## 3. Repository Structure

```text
Holistic-Data-Preparer/
│
├── Holistic_Data_Preparer.ipynb
├── customer_credit_risk.csv
├── customer_metadata.json
├── data_quality_report.html
├── final_dataset.csv
├── loan_repayments.db
├── .gitignore
└── README.md
```

### Generated Intermediate Files

The notebook generates intermediate datasets during execution. These files are excluded from Git tracking through `.gitignore`.

- `combined_credit_data.csv`
- `cleaned_data.csv`
- `outlier_treated_data.csv`
- `engineered_data.csv`
- `scaled_data.csv`
- `constructed_data.csv`

---

## 4. Dataset Information

The project uses customer credit risk data along with additional customer metadata, loan repayment records, and regional economic information.

### Primary Dataset

| Attribute | Details |
|---|---:|
| Dataset | Customer Credit Risk |
| Records | 5,000 |
| Original Features | 15 |
| Target Variable | `default_flag` |
| Missing Values | 1,350 |
| Problem Type | Binary Classification |

### Target Variable Distribution

| Class | Records |
|---|---:|
| 0 | 4,092 |
| 1 | 908 |

### Additional Data Sources

| Data Source | Format | Purpose |
|---|---|---|
| Customer Credit Risk | CSV | Primary customer information |
| Customer Metadata | JSON | Additional customer information |
| Loan Repayments | SQLite | Customer repayment history |
| Regional Economic Data | Local API | Regional economic information |

---

## 5. Data Preparation Process

### 5.1 Data Acquisition & Integration

Collected and integrated information from multiple sources:

- CSV datasets
- JSON customer metadata
- SQLite database
- Local API

Loan repayment records were aggregated at the customer level before integration with the primary customer dataset.

### 5.2 Data Understanding & Profiling

Performed data exploration and profiling to understand:

- Dataset dimensions and structure
- Data types
- Missing values
- Statistical summaries
- Feature distributions
- Data quality issues

An HTML data quality report was generated as part of the workflow.

### 5.3 Data Cleaning & Missing Value Imputation

Explored multiple missing value imputation techniques:

- Mean Imputation
- Median Imputation
- Most Frequent Imputation
- Random Sample Imputation
- KNN Imputation
- MICE Imputation

KNN imputation was selected for the cleaning workflow.

### 5.4 Outlier Detection & Treatment

Explored and implemented statistical outlier handling techniques:

- Z-Score Method
- Interquartile Range (IQR)
- Percentile Filtering
- Winsorization

### 5.5 Feature Engineering

Performed feature creation and encoding, including:

- Date Component Extraction
- Ordinal Encoding
- Gender Encoding
- One-Hot Encoding
- Income Grouping
- Transaction Binning
- Credit-related Feature Creation

### 5.6 Feature Scaling

Explored different feature scaling techniques:

- StandardScaler
- Normalizer
- MinMaxScaler
- MaxAbsScaler
- RobustScaler

### 5.7 Feature Construction & Transformation

Created additional financial features:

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

### 5.8 Final Dataset Preparation

Prepared the final dataset for machine learning.

Key steps included:

- Feature preprocessing
- Train-test splitting
- Stratified sampling
- Fitting preprocessing transformations on training data
- Applying transformations to prepare model inputs

---

## 6. Final Dataset

The final processed dataset contains:

| Attribute | Result |
|---|---:|
| Total Records | 5,000 |
| Total Columns | 37 |
| Missing Values | 0 |
| Train-Test Split | 80:20 |

**Final Output File:** `final_dataset.csv`

The final dataset is prepared for downstream supervised machine learning tasks.

---

## 7. Baseline Model Evaluation

A baseline Logistic Regression model was implemented to evaluate the prepared credit risk dataset.

### Performance Metrics

| Evaluation Metric | Score |
|---|---:|
| ROC AUC | 0.785 |
| Recall | 0.676 |
| Precision | 0.367 |

### Model Configuration

| Parameter | Value |
|---|---|
| Algorithm | Logistic Regression |
| Class Weight | Balanced |
| Problem Type | Binary Classification |
| Train-Test Split | 80:20 |
| Sampling | Stratified |

These values represent the baseline model performance recorded during the project.

---

## 8. Technologies & Libraries

| Technology / Library | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Data Preprocessing & Machine Learning |
| SciPy | Statistical Transformations |
| SQLite | Database Management |
| Jupyter Notebook | Development Environment |

---

## 9. Installation & Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/ravindra-data/Holistic-Data-Preparer.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Holistic-Data-Preparer
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy data-profiling jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Project

Open `Holistic_Data_Preparer.ipynb` and execute the notebook cells sequentially.

**Note:** The notebook uses a local API service at `127.0.0.1:8000`. Ensure the required local service is available when executing the relevant cells. The notebook also generates intermediate output files during execution.

---

## 10. Key Learnings

Through this project, I gained practical experience in:

- Working with multiple data sources.
- Data integration and preprocessing.
- Missing value analysis and imputation.
- Outlier detection and treatment.
- Feature engineering and feature construction.
- Feature scaling and mathematical transformations.
- Building structured preprocessing workflows.
- Preventing data leakage during preprocessing.
- Preparing datasets for supervised machine learning.
- Evaluating classification model performance.

---

## 11. Future Improvements

- Experiment with additional classification algorithms.
- Perform hyperparameter tuning.
- Improve feature selection.
- Compare multiple model evaluation metrics.
- Explore advanced model evaluation techniques.

---

## 12. Author

**Ravindra Kumar**

Data Analyst | Python | SQL | Excel | Power BI

- **GitHub:** [ravindra-data](https://github.com/ravindra-data)
- **Portfolio:** [ravindra-data.github.io](https://ravindra-data.github.io/)

---

<p align="center">
  <b>Turning Raw Data into Machine Learning-Ready Insights.</b>
</p>