# Customer Churn Analysis & Customer Intelligence

## Project Overview

Customer Churn Analysis is a data analytics project focused on understanding customer behavior, identifying churn patterns, and analyzing factors that influence customer retention.

This project uses Python and MySQL to clean, process, analyze, and visualize customer data. It helps identify high-risk customers, calculate churn and retention rates, and understand revenue loss associated with customer churn.

## Objectives

- Analyze customer behavior and subscription patterns.
- Calculate customer churn and retention rates.
- Identify high-risk customers based on churn scores.
- Analyze customer complaints and escalations.
- Calculate average revenue per user (ARPU).
- Identify revenue at risk due to customer churn.
- Visualize important business insights.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| MySQL | Database management and SQL queries |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations and feature engineering |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Project development |

## Dataset Description

The project uses three main datasets:

**1. Customer Table**
- Customer ID
- Customer Name
- Country
- State
- Gender
- Date of Birth

**2. Subscription Table**
- Customer ID
- Subscription Start Date
- Subscription Type
- Renewal Date
- Plan Type
- Contract Type
- Cancellation Date
- Cancellation Reason
- Monthly Charges
- CLTV
- Churn Score

**3. Support Table**
- Customer ID
- Complaint Date
- Escalations
- Customer Satisfaction Score

## Project Workflow

### 1. Data Import and Database Connection
- Connected Python with MySQL.
- Imported Excel datasets into MySQL tables.
- Retrieved database tables using SQLAlchemy and Pandas.

### 2. Data Cleaning and Preprocessing
- Renamed columns for better readability.
- Removed unnecessary columns.
- Converted date columns into datetime format.
- Standardized gender values.
- Handled missing country values using state-country mapping.
- Checked data types and missing values.

### 3. Feature Engineering
- Created a churn flag to identify churned customers.
- Calculated customer complaint counts.
- Created customer churn risk categories: Low, Medium, and High.
- Calculated customer tenure in days.

### 4. Data Integration
- Merged customer, subscription, and support datasets.
- Used LEFT JOIN operations based on Customer ID.
- Created a final consolidated dataset.
- Exported the cleaned dataset into CSV format.

### 5. Exploratory Data Analysis (EDA)
Analyzed important business metrics:

- Churn Rate
- Retention Rate
- Churn by Plan Type
- Average Revenue Per User (ARPU)
- Average Customer Tenure
- Revenue at Risk
- Escalation Rate
- Average Complaints Per User
- Correlation between Escalations and Churn

### 6. Data Visualization
Created visualizations using Matplotlib and Seaborn:

- Monthly Churn Trend
- Churn Rate by Plan Type
- Churn Rate by State
- Correlation Heatmap
- Pairplot
- Categorical Comparison Plot

### 7. Pivot Table Analysis
- Calculated average churn rate by subscription plan.
- Analyzed total monthly charges.
- Calculated unique customer counts.
- Compared subscription plan performance.

### 8. SQL Analysis Using Python
- Created MySQL tables using Python.
- Inserted records into MySQL.
- Retrieved records using SELECT queries.
- Performed aggregation using GROUP BY and SUM.

## Key Business Insights

The project helps answer important business questions:

- Which subscription plan has the highest churn rate?
- What percentage of customers are retained?
- Which customers have a high churn risk?
- How much monthly revenue is at risk?
- Does customer escalation relate to churn?
- Which states have higher customer churn?
- How does customer tenure relate to retention?

## Project Structure

```text
Customer-Churn-Analysis-Python-MySQL/
│
├── Customer_Churn_Analysis.ipynb
├── customer_churn_data_raw.xlsx
├── exported_churn_data.csv
├── README.md
└── requirements.txt
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Customer-Churn-Analysis-Python-MySQL.git
```

### 2. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy pymysql openpyxl jupyter
```

### 3. Configure MySQL

- Install and start MySQL Server.
- Create a database named `customer_churn`.
- Update your MySQL username, password, host, and port in the notebook.
- Import the Excel datasets into MySQL.

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `Customer_Churn_Analysis.ipynb` and execute the cells in sequence.

**Security Note:** Do not upload your actual MySQL password or other credentials to GitHub.

## Skills Demonstrated

- Python Programming
- MySQL and SQL Queries
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Integration and Joins
- Statistical Analysis
- Data Visualization
- Business Intelligence
- Customer Analytics

## Conclusion

This project demonstrates an end-to-end customer churn analysis workflow using Python and MySQL. It transforms raw customer, subscription, and support data into meaningful business insights that can help organizations understand customer behavior, identify churn risks, and improve customer retention strategies.

---

**Developed as a Data Analytics Portfolio Project.**
