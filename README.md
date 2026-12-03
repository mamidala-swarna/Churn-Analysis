# Customer Churn Analysis

## 1. Project Overview

- This project analyzes customer churn using Python, SQL, SQLite, Pandas, Matplotlib, and Seaborn.
- The analysis identifies the number of customers who stopped using the service and the factors associated with churn.
- The project is implemented in the Jupyter Notebook `churn_analysis.ipynb`.
- The notebook covers database access, data cleaning, feature engineering, merging, KPI calculation, SQL queries, visualization, and data export.

## 2. Business Objective

- Measure the overall customer churn and retention rates.
- Analyze churn by plan type, subscription type, state, and customer profile.
- Identify customers at low, medium, or high churn risk.
- Estimate revenue at risk from churned customers.
- Study the relationship between escalations and churn.
- Create analysis-ready data for reporting and visualization.

## 3. Repository Contents

| File | Description |
|---|---|
| `churn_analysis.ipynb` | Main Jupyter Notebook containing data preparation and analysis |
| `customer_churn.db` | SQLite database with customer, subscription, and support data |
| `customer_churn_data_raw.xlsx` | Raw Excel copy of the three source datasets |
| `exported_churn_data.csv` | Cleaned and merged customer churn dataset exported by the notebook |
| `test_database.sqlite` | SQLite database created in Python to demonstrate SQL operations |

## 4. Dataset Information

### 4.1 Customer Table: `db_customer`

- `customerid`: Unique customer identifier
- `name`: Customer name
- `country`: Customer country
- `state`: Customer state
- `gender`: Customer gender
- `dob`: Customer date of birth
- `interests`: Customer interests
- `pincode`: Customer postal code

### 4.2 Subscription Table: `db_subscription`

- `customerid`: Unique customer identifier
- `subscription_start_date`: Subscription start date
- `subscription_type`: Subscription category
- `renewal_date`: Most recent or next renewal date
- `plan_type`: Customer plan
- `contract_type`: Subscription contract duration
- `cancellation_date`: Date the subscription was cancelled
- `cancellation_reason`: Reason for cancellation
- `monthly_charges`: Monthly customer charge
- `cltv`: Customer lifetime value
- `churn_score`: Numerical customer churn score

### 4.3 Support Table: `db_support`

- `customerid`: Unique customer identifier
- `complaint_date`: Date of customer complaint
- `escalations`: Escalation status
- `csat_score`: Customer satisfaction score
- `col_1`: Extra support-table column removed during cleaning
- `comment`: Support comment removed during cleaning

## 5. Analysis Workflow

### 5.1 Database and Library Setup

- Loads NumPy, Pandas, Matplotlib, Seaborn, and SQLite libraries.
- Opens `customer_churn.db` using Python's `sqlite3` module.
- Lists the database tables.
- Converts each table into a Pandas DataFrame.

### 5.2 Data Cleaning

- Renames `name` to `customer_name`.
- Removes `interests` and `pincode` from the customer data.
- Converts date fields to datetime format.
- Standardizes `Men` and `Women` to `Male` and `Female`.
- Fills missing countries using the available state-to-country mapping.
- Removes unused support-table columns.
- Creates a complaint date column with datetime data.

### 5.3 Feature Engineering

- Creates `churn_flag`:
  - `1` for customers with a cancellation date
  - `0` for customers who have not cancelled
- Calculates customer age from date of birth.
- Calculates customer tenure in days.
- Calculates complaint count per customer.
- Creates `churn_risk`:
  - Low: score below 50
  - Medium: score from 50 to below 70
  - High: score of 70 or above
- Prepares an encoded copy of categorical fields for correlation analysis.

### 5.4 Data Integration

- Removes duplicate support records for each customer and retains the latest complaint.
- Performs left joins between subscriptions, customers, and support records using `customerid`.
- Exports the final merged dataset to `exported_churn_data.csv`.

## 6. Key Metrics

The final exported dataset contains 21 rows and 22 columns. The following values are calculated from the exported data:

- Churn Rate: **28.57%**
- Retention Rate: **71.43%**
- Average Revenue Per User: **18.85**
- Revenue at Risk: **73.94**
- Escalation Rate: **19.05%**
- Total Complaint Records: **9**

> Metric values depend on the source data and may change when the notebook is rerun with updated records.

## 7. Analysis Performed

- Overall churn rate and retention rate
- Churn rate by plan type
- Churned customer count and revenue by state
- Churned customer count and revenue by subscription type
- Average revenue per user
- Customer age
- Average customer tenure
- Revenue at risk
- Escalation rate
- Average complaints per user
- Correlation between escalation status and churn
- Churn risk segmentation
- Monthly churn trend
- Churn comparison across plan types and states
- Correlation heatmaps
- Pair plots
- Categorical plots
- Pivot-table summaries

## 8. Visualizations

- Monthly churn trend line chart
- Churn rate by plan type bar chart
- Churn rate by state bar chart
- Correlation heatmap using Seaborn
- Correlation heatmap using Matplotlib
- Pair plot for encoded variables
- Categorical plot for plan, monthly charges, gender, and churn risk

## 9. SQL Operations in Python

The notebook demonstrates both source database queries and Python-created SQLite data:

- Reads tables from `customer_churn.db`.
- Uses `PRAGMA table_info` to inspect columns.
- Executes `SELECT` queries with Pandas.
- Creates a `users` table in `test_database.sqlite`.
- Inserts records into the table.
- Reads inserted records with `pandas.read_sql`.
- Runs aggregation queries using `GROUP BY` and `SUM`.
- Closes SQLite connections after use.

## 10. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite
- SQLite3 Python module
- Excel

## 11. Setup and Installation

### 11.1 Requirements

- Python 3.9 or a newer version
- Jupyter Notebook or JupyterLab
- Internet access is not required after dependencies are installed

### 11.2 Install Required Packages

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

### 11.3 Run the Project

1. Open a terminal in the project folder.
2. Start Jupyter:

```bash
jupyter notebook
```

3. Open `churn_analysis.ipynb`.
4. Run all cells from top to bottom.
5. Confirm that `exported_churn_data.csv` is generated or updated.
6. Review generated tables and charts directly in the notebook.

## 12. Project Structure

```text
Churn Analysis/
|-- churn_analysis.ipynb
|-- customer_churn.db
|-- customer_churn_data_raw.xlsx
|-- exported_churn_data.csv
|-- test_database.sqlite
|-- README.md
```

## 13. Possible Enhancements

- Add a predictive churn classification model.
- Perform train-test splitting and cross-validation.
- Compare logistic regression, decision tree, random forest, and gradient boosting models.
- Include model accuracy, precision, recall, F1-score, and ROC-AUC.
- Add feature-importance analysis.
- Create a Streamlit or Power BI dashboard.
- Automate the data-loading and cleaning pipeline.
- Use parameterized SQL queries for safer database access.
- Add unit tests for cleaning and feature-engineering functions.

## 14. Notes

- The project is primarily an exploratory data analysis and reporting notebook.
- The analysis uses a small sample dataset.
- Correlation results do not prove causation.
- Some calculations are currently performed inside the notebook and are not packaged into reusable scripts or functions.
