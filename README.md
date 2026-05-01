# Digital Wallet Transaction Analytics Dashboard
### Built with Microsoft Power BI Desktop | 2025

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Advanced%20Measures-1F3864?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Dataset](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/)

---

## Project Overview

A fully interactive **9-page Power BI report** analyzing **₹24.79 million** in digital wallet transactions across **5,000 records** from August 2023 to August 2024.

This dashboard simulates a real-world **BI reporting solution** for a fintech or banking environment — covering spending pattern analysis, merchant behavior, payment method distribution, time-based trends, and budget variance monitoring.

---

## Dashboard Pages

| Page | Description |
|------|-------------|
| **Home** | Navigation hub with 7 headline KPIs |
| **Overview** | High-level spend summary with interactive filter panel |
| **Time Insights** | Daily trends, rolling 3-month and 12-month spend analysis |
| **Category Insights** | Top 10 category breakdown with donut chart and performance table |
| **Merchant Insights** | Top 15 merchants — treemap, transaction count and location analysis |
| **Payment Methods** | Spend and transaction count by payment method |
| **Transaction Details** | Drill-through transaction table with status badges and fee analysis |
| **Budget Alerts** | Budget vs actual variance monitoring with gauge and conditional formatting |
| **Executive Summary** | One-page senior stakeholder summary with key findings and recommendations |

---

## Dataset

| Field | Detail |
|-------|--------|
| **Source** | Kaggle — Digital Wallet Transactions |
| **Records** | 5,000 transactions |
| **Period** | August 2023 – August 2024 |
| **Key columns** | transaction_date, merchant_name, product_category, payment_method, TotalSpend, total_cashback, transaction_status, location, transaction_fee, Monthly_Budget |

---

## Key Metrics

| KPI | Value |
|-----|-------|
| Total Spend | ₹24.79M |
| Total Transactions | 5,000 |
| Average Transaction Value | ₹4,957 |
| Total Cashback | ₹0.25M |
| Top Merchant | Airbnb (₹0.55M) |
| Top Category | Streaming Services (₹1.5M) |
| Transaction Success Rate | 96% |
| Budget Variance | +184% over budget |

---

## Advanced DAX Measures (20 custom measures)

```dax
-- Rolling period calculations
Rolling 3-Month Spend = 
CALCULATE(
    SUM(digital_wallet_transactions[TotalSpend]),
    DATESINPERIOD(digital_wallet_transactions[transaction_date], 
    MAX(digital_wallet_transactions[transaction_date]), -3, MONTH)
)

-- Dynamic KPI cards
Top Merchant = 
FIRSTNONBLANK(
    TOPN(1, VALUES(digital_wallet_transactions[merchant_name]), 
    CALCULATE(SUM(digital_wallet_transactions[TotalSpend])), DESC), 1
)

-- Budget monitoring
% Budget Used = 
DIVIDE([Total Spend], [Total Budget]) * 100

-- Transaction quality
Success Rate = 
DIVIDE(
    CALCULATE(COUNTROWS(digital_wallet_transactions), 
    digital_wallet_transactions[transaction_status] = "Successful"),
    COUNTROWS(digital_wallet_transactions)
)
```

**Full list of measures:**
- Total Spend, Total Transactions, Average Transaction Value
- Total Cashback, Total Fees, Total Loyalty Points, Active Days
- Days Since Last Transaction, Last Transaction Date
- Total Spend YTD, Average Monthly Spend
- Rolling 3-Month Spend, Rolling 12-Month Spend
- Top Merchant (Dynamic), Top Category (Dynamic)
- Success Rate, Failure Rate, Pending Rate
- % of Total Spend, Budget Variance, % Budget Used

---

## Technical Features

- ✅ 9 interactive report pages with Page Navigator
- ✅ Cross-page slicers — date range, payment method, category, merchant
- ✅ Drill-through from summary KPIs to transaction-level details
- ✅ Dynamic KPI cards responding to all filter selections
- ✅ Budget alert gauge with color zones — green, amber, red
- ✅ Conditional formatting — status badges, variance color coding
- ✅ Row-level index replacing UUID transaction IDs
- ✅ Top N filters — treemap 15 merchants, bar charts 10
- ✅ Professional navy color palette with orange contrast
- ✅ Insight text boxes on every page

---

## Data Preparation (Power Query)

- Removed null values from critical fields
- Standardized date format to DD-MMM-YYYY
- Added sequential row index column replacing UUID transaction IDs
- Validated data types for all columns
- Created YearMonth calculated column for time intelligence

---

## Dashboard Screenshots

### Home Page
![Home Page](screenshots/01_Home_Page.png)

### Overview
![Overview](screenshots/02_Overview.png)

### Time Insights
![Time Insights](screenshots/03_Time_Insights.png)

### Category Insights
![Category Insights](screenshots/04_Category_Insights.png)

### Merchant Insights
![Merchant Insights](screenshots/05_Merchant_Insights.png)

### Payment Method Insights
![Payment Methods](screenshots/06_Payment_Method_Insights.png)

### Transaction Details
![Transaction Details](screenshots/07_Transaction_Details.png)

### Budget Alerts
![Budget Alerts](screenshots/08_Budget_Alerts.png)

### Executive Summary
![Executive Summary](screenshots/09_Executive_Summary.png)

---

## Color Palette

| Color | Hex Code | Usage |
|-------|----------|-------|
| Navy Dark | `#1F3864` | Headers, primary bars |
| Navy Medium | `#2E75B6` | Secondary elements |
| Navy Light | `#378ADD` | Tertiary elements |
| Orange | `#ED7D31` | Contrast, line charts, active nav |
| Success Green | `#639922` | Positive indicators |
| Danger Red | `#E24B4A` | Alert indicators |
| Warning Amber | `#BA7517` | Warning indicators |

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| Microsoft Power BI Desktop | Report development |
| DAX (Data Analysis Expressions) | Custom measures and calculations |
| Power Query (M Language) | Data cleaning and transformation |
| Kaggle | Dataset source |

---

## Key Insights From Analysis

1. **Streaming Services** leads all spending categories at **₹1.5M**
2. **Airbnb** is the top merchant at **₹0.55M** across 106 transactions
3. **Bank Transfer** is the most used payment method at 21.05% of total transactions
4. Payment methods are **evenly distributed** — indicating no single dominant preference (18.65% to 21.05%)
5. **96% transaction success rate** — healthy portfolio performance
6. **Budget exceeded by 184%** — Bus Ticket is the primary over-budget category requiring immediate review
7. **Peak spending** occurred in December 2023
8. Top 10 merchants account for **58.5% of total transaction volume**

---

## Author

**Prarthana A Charankar**  
SQL Developer | Data Analyst | BFSI & SOX2 Compliance | Power BI | Ex-TCS  
📍 Bengaluru, Karnataka, India  
🔗 [LinkedIn](https://linkedin.com/in/prarthanac)

---

*Built as part of a professional Data Analytics portfolio demonstrating end-to-end Power BI dashboard development with advanced DAX measures, data modelling, and business intelligence design principles.*
