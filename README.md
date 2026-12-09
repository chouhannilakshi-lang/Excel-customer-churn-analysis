# Customer Churn Analysis Dashboard in Excel 📊

## 📌 Project Overview

The Customer Churn Analysis Dashboard is an Excel-based data analytics project that analyzes customer churn patterns in a telecom company.

Using the Telco Customer Churn dataset containing 7,043 customer records, this project transforms raw customer data into meaningful KPIs, customer segment analysis, and interactive visualizations to identify groups with higher churn rates.

The dashboard helps stakeholders understand customer retention patterns and make data-driven business decisions.

## 🎯 Objectives

- Calculate the overall customer churn rate.
- Identify customer segments with high churn rates.
- Analyze churn based on contract type, internet service, payment method, tenure, and age group.
- Automate calculations using Excel formulas.
- Present insights through a visual dashboard.

## ✨ Key Features

- **KPI Cards:** Total customers, churned customers, churn rate, and average tenure.
- **Segment Analysis:** Churn rate across 16 customer segments.
- **Tenure Analysis:** Customer count and churn rate across 12-month tenure groups.
- **Contract Analysis:** Compare churn across contract types and internet services.
- **Payment Analysis:** Identify payment methods associated with higher churn.
- **Dynamic Insights:** Automatically updated insight statements based on analysis.

## 🛠️ Excel Tools Used

| Tool / Function | Purpose |
|---|---|
| IF | Creating helper columns |
| COUNTIF / COUNTIFS | Customer segmentation and churn calculations |
| AVERAGE | Calculating average tenure |
| IFERROR | Handling calculation errors |
| TEXT | Formatting dynamic insights |
| INDEX / MATCH | Retrieving dynamic analysis results |
| Excel Tables | Structured and expandable data |
| Charts | Data visualization and dashboard creation |

## 🗂️ Dataset

**Dataset:** Telco Customer Churn

- Total Records: 7,043 customers
- Total Columns: 21
- Data Includes: Customer demographics, services, contracts, billing details, and churn status.

**Data Cleaning:**
- Identified 11 blank values in the TotalCharges column.
- Replaced blank values with 0 for customers with zero tenure.
- Converted TotalCharges into numeric format.

## 🏗️ Project Workflow

1. Imported the Telco Customer Churn dataset into Excel.
2. Cleaned missing values in the TotalCharges column.
3. Created helper columns using IF formulas.
4. Built summary tables using COUNTIFS and AVERAGE.
5. Created KPI cards and charts on the Dashboard sheet.
6. Developed dynamic insights to highlight important churn patterns.
7. Prepared recommendations based on the analysis.

## 📑 Workbook Structure

| Sheet | Purpose |
|---|---|
| Dashboard | KPI cards, charts, and dynamic insights |
| Analysis | Summary tables and calculations |
| Telco-Customer-Churn | Cleaned dataset with helper columns |
| Notes | Assumptions and data cleaning details |

## 📈 Key Insights

| Metric | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Overall Churn Rate | 26.54% |
| Average Tenure | 32.4 months |

**Important Findings:**

- **Contract Type:** Month-to-month customers have a 42.7% churn rate, compared to 2.8% for two-year contract customers.
- **Internet Service:** Fiber optic customers show a 41.9% churn rate, compared to 19.0% for DSL customers.
- **Payment Method:** Electronic check users have a 45.3% churn rate.
- **Tenure:** Customers in their first 12 months have a 47.4% churn rate, which falls to 6.6% after five years.
- **Senior Citizens:** Senior customers have a 41.7% churn rate, compared to 23.6% for non-senior customers.

## 💡 Business Recommendations

- Offer incentives to encourage month-to-month customers to choose long-term contracts.
- Introduce onboarding and customer support programs for new customers.
- Encourage customers to use automatic payment methods.
- Review fiber optic service quality, pricing, and customer satisfaction.
- Focus on retention strategies for high-risk customer segments.

## ⚠️ Limitations

- The dataset does not contain State, churn reason, exact age, or data usage information.
- Age-group analysis is limited to the available Senior Citizen field.
- The analysis is descriptive and identifies associations rather than proving the causes of customer churn.

## 🚀 Future Enhancements

- Add PivotTables and Slicers for interactive filtering.
- Develop a predictive customer churn model using Python and Logistic Regression.
- Implement Customer Lifetime Value (CLV) analysis.
- Publish the dashboard using Power BI.
- Introduce advanced customer segmentation techniques.

## 👩‍💻 Developed By

**Nilakshi Chouhan**

B.Tech – Computer Science and Engineering

Government Women Engineering College, Ajmer

## 📄 License

This project is developed for educational and academic purposes.
