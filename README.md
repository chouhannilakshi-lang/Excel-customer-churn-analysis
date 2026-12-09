# Customer Churn Analysis in Excel

An Excel dashboard that analyzes customer churn for a telecom company, built to find out **why customers leave** and where retention efforts should focus.

![Customer Churn Dashboard](dashboard.png)

## Dataset

- **Telco Customer Churn** dataset: 7,043 customers, 21 columns (demographics, services, contract, billing, churn status).
- Data cleaning: 11 blank `TotalCharges` values (all customers with tenure 0) were set to 0 and the column was converted to numbers.

## What's inside

| Sheet | Purpose |
|---|---|
| `Dashboard` | KPI cards, 6 charts and 4 insight lines |
| `Analysis` | All summary tables, built with formulas |
| `Telco-Customer-Churn` | The cleaned data, with 3 helper columns |
| `Notes` | Assumptions and changes made to the data |

## Excel techniques used

- **Helper columns** with `IF`: `Churn Flag`, `Tenure Group` (12-month bands), `Senior Label`
- **Segmentation formulas**: `COUNTIF`, `COUNTIFS`, `AVERAGE`, `IFERROR`
- **Excel Table** (`tblChurn`) for structured data
- **Charts**: horizontal bar, doughnut, combination chart (columns + line on a secondary axis), clustered column
- **Dynamic text**: insight lines that update from the formulas using `TEXT`, `INDEX`, `MATCH`

## Key results

| Metric | Value |
|---|---|
| Total customers | 7,043 |
| Churned customers | 1,869 |
| Churn rate | 26.54% |
| Average tenure | 32.4 months |

**Main findings**

- **Contract type:** month-to-month customers churn at 42.7%, compared with 11.3% (one year) and 2.8% (two year).
- **Internet service:** fiber optic customers churn at 41.9%, versus 19.0% for DSL.
- **Payment method:** electronic check users churn at 45.3%; automatic payment methods are between 15% and 17%.
- **Tenure:** customers in their first 12 months churn at 47.4%, falling to 6.6% after 5 years.
- **Senior citizens** churn at 41.7%, versus 23.6% for non-seniors.

## Recommendations

1. Offer discounts or benefits to move month-to-month customers onto 1-2 year contracts.
2. Run an onboarding and check-in program for customers in their first 12 months.
3. Encourage automatic payment methods over electronic check.
4. Investigate fiber optic service quality and pricing, since churn is high even though it is the premium service.

## Limitations

- The dataset has no State, churn reason, age or data usage columns, so those views were replaced with contract, payment method and tenure analysis.
- The analysis is descriptive: it shows which groups churn more, not what causes it.

## How to use

1. Download `Telco_Churn_Dashboard.xlsx` and open it in Excel.
2. Go to the `Dashboard` sheet.
3. To use new data, add rows at the bottom of the Table on the `Telco-Customer-Churn` sheet. The formulas read up to row 10,000.
