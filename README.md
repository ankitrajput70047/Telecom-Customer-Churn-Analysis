# Telecom Customer Churn Analysis

## Project Overview

This project analyzes telecom customer churn using Python and Power BI.

The main objective is to understand customer behavior, identify churn patterns, and provide business recommendations to improve customer retention.

## Tools Used

- Python
- Pandas
- Jupyter Notebook
- Power BI

## Dataset Information

- Dataset Name: Telco Customer Churn
- Source: Kaggle
- Total Customers: 7,043
- Total Columns: 21

## Data Cleaning

The following data cleaning steps were performed using Python:

1. Checked missing values.
2. Checked duplicate records.
3. Converted TotalCharges into numeric format.
4. Identified 11 missing values in TotalCharges.
5. Replaced missing TotalCharges values with 0 because the corresponding customers had zero tenure.
6. Verified that customer IDs were unique.

## Key Performance Indicators (KPIs)

| KPI | Value |
|-----|-------|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |

## Key Business Insights

### 1. Contract Type Analysis

- Month-to-month churn rate: 42.71%
- One-year contract churn rate: 11.27%
- Two-year contract churn rate: 2.83%

Insight:
Month-to-month customers have the highest churn rate.

### 2. Monthly Charges Analysis

- Average monthly charges of churned customers: 74.44
- Average monthly charges of retained customers: 61.27

Insight:
Customers who churned had higher average monthly charges.

### 3. Customer Tenure Analysis

- Average tenure of churned customers: 17.98 months
- Average tenure of retained customers: 37.57 months

Insight:
Customers who churned had a shorter average tenure.

## Business Recommendations

1. Introduce loyalty offers for month-to-month customers.
2. Improve customer support and onboarding.
3. Investigate customer satisfaction among high-charge customers.
4. Encourage suitable customers to consider longer-term contracts.

## Power BI Dashboard

![Telecom Customer Churn Dashboard](Telecom_Churn_Dashboard.png)

## Conclusion

The analysis shows that customer churn is associated with contract type, monthly charges, and customer tenure.

The Power BI dashboard provides insights into customer churn and retention patterns to support data-driven business decisions.

## Author

Ankit Kumar

Data Analyst Intern
