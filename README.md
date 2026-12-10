# HDFC Bank | Banking & Financial Performance Analytics

An interactive Power BI dashboard designed to explore banking transactions, deposit performance, loan repayments, branch activity and digital banking trends through a unified reporting interface.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Analytics-2563EB?style=flat-square)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-107C41?style=flat-square)

---

## Project Overview

The project brings together seven banking datasets into a five-page analytical report. It focuses on monitoring financial activity, comparing deposit inflows against targets and understanding transaction patterns across branches, regions and time periods.

The report uses a consistent dark theme, custom page navigation, interactive slicers and reusable DAX measures.

## Project at a Glance

| Metric | Overview |
| :--- | :--- |
| Reporting period | 2023–2025 |
| Dashboard pages | 5 |
| Source datasets | 7 |
| Transaction records | 500,000 |
| Branches | 500 |
| Core DAX measures | 35 |
| Reporting tool | Power BI Desktop |

---

## Dashboard Pages

### 01 — Executive Overview

A consolidated view of key banking indicators and overall financial activity.

- Deposit inflows, EMI collections and transaction volume
- Monthly banking performance
- Deposit target achievement and regional performance
- Transaction type distribution

<img width="875" height="497" alt="Page 1" src="https://github.com/user-attachments/assets/a634baa5-e331-466c-a1d0-f010c5480a78" />


### 02 — Deposits vs Targets

A focused report for comparing deposit inflows against planned targets.

- Total deposits, targets and target variance
- Monthly deposit and achievement trends
- Zone-wise deposit performance
- Branch-level target achievement

<img width="874" height="494" alt="Page 2" src="https://github.com/user-attachments/assets/9e1f9c6c-8ec0-46c9-bf4b-267f16d85077" />


### 03 — Loan Portfolio

An analytical view of loan repayment activity and recorded outstanding balances.

- EMI collections and average EMI amount
- Distinct accounts with repayment records
- Monthly repayment trends and loan product distribution
- Regional outstanding balance analysis

<img width="874" height="494" alt="Page 3" src="https://github.com/user-attachments/assets/a5ce1179-3544-450c-8021-259416e39581" />



### 04 — Branch Performance

A comparison of branch activity and deposit performance across the banking network.

- Total and active branches
- Branch activity rate and average performance
- Top 10 branches by deposits
- Regional branch distribution and zone-wise transactions
- Branch performance leaderboard

<img width="875" height="496" alt="Page 4" src="https://github.com/user-attachments/assets/167f9542-d5bf-4093-9fe0-b3489a207959" />


### 05 — Transaction Analytics

A detailed view of transaction volume, monetary value and digital banking activity.

- Monthly transaction trends
- Digital transaction share and channel comparison
- UPI, NEFT and RTGS transaction volumes
- Transaction amount and average value by type

<img width="872" height="496" alt="Page 5" src="https://github.com/user-attachments/assets/2733e688-ad10-45fb-bce6-6dd2afbed125" />


---

## Video Demonstration



https://1drv.ms/v/c/add06c1d01a88aae/IQB_I89Z8PkaR4M3M0x-QPAoAZRcPPWDvIR26r0KkP0TQl4?e=lInhMx

---

## Data Sources

| Dataset | Purpose |
| :--- | :--- |
| `DimBranch` | Branch, city, zone and region information |
| `DimDate` | Calendar and time-based analysis |
| `DimProduct` | Banking product information |
| `DimAccount` | Account identifiers and customer information |
| `BranchDepositTargets` | Monthly branch-level deposit targets |
| `FactLoanRepayments` | EMI and outstanding balance records |
| `FactTransactions` | Transaction types, amounts and activity records |

## Data Preparation & Modelling

- Imported and transformed CSV datasets using Power Query.
- Configured data types, calendar attributes and product categories.
- Established dimension-to-fact relationships for reporting.
- Created monthly reporting fields and chronological sorting.
- Developed reusable DAX measures for financial KPIs, rankings and time intelligence.

## Selected DAX Measures

```dax
Total Transactions = COUNTROWS(FactTransactions)
```

```dax
Total Deposits =
CALCULATE(
    SUM(FactTransactions[Amount]),
    FactTransactions[TransactionType] = "Deposit"
)
```

```dax
Deposit Achievement % =
DIVIDE([Total Deposits], [Total Deposit Target])
```

```dax
Total Digital Transactions =
CALCULATE(
    [Total Transactions],
    KEEPFILTERS(FactTransactions[TransactionType] IN {"UPI", "NEFT", "RTGS"})
)
```

```dax
Digital Transaction Share % =
DIVIDE([Total Digital Transactions], [Total Transactions], 0)
```

---

## Selected Dashboard Findings

The following figures reflect the report's displayed, unfiltered results and are subject to final model validation.

| Indicator | Displayed result |
| :--- | ---: |
| Total deposit inflows | ₹17.77 billion |
| Total deposit targets | ₹493.21 billion |
| Deposit target achievement | 3.60% |
| EMI collections | ₹3.83 billion |
| Total transaction amount | ₹125.1 billion |
| Average transaction amount | ₹250.17 thousand |
| Digital transactions | Approximately 214,000 |
| Digital transaction share | 42.80% |

## Dashboard Features

- Five dedicated reporting pages with custom sidebar navigation
- Year, region and zone slicers
- KPI cards, trend charts, donut charts and comparison visuals
- Branch rankings and detailed performance tables
- Consistent dark banking theme with custom icons

## Tools & Technologies

| Tool | Application |
| :--- | :--- |
| Power BI Desktop | Dashboard development and reporting |
| Power Query | Data preparation and transformation |
| DAX | Calculations, KPIs and analytical measures |
| CSV | Source data format |
| GitHub | Project documentation and portfolio presentation |

---

## Suggested Repository Structure

```text
HDFC-Bank-Analytics/
├── HDFC_Bank_Analytics.pbix
├── README.md
└── screenshots/
    ├── 01-executive-overview.png
    ├── 02-deposits-vs-targets.png
    ├── 03-loan-portfolio.png
    ├── 04-branch-performance.png
    └── 05-transaction-analytics.png
```

## How to Explore the Report

1. Download the `.pbix` file from the repository once uploaded.
2. Open the file in Power BI Desktop.
3. Navigate between the five report pages using the sidebar.
4. Apply year, region and zone filters to explore the data.
5. If refreshing the model, update the source paths to your local CSV files.

## Analytical Notes

- Deposits represent recorded transaction inflows, not customer account balances.
- Digital transactions are defined as UPI, NEFT and RTGS for this project.
- Active branches are branches with recorded transactions in the selected period.
- Outstanding balances use the latest recorded value per account within the selected context; grouped results may not be additive.
- Deposit targets are monthly and should be interpreted at compatible reporting granularity.
- Final relationship, filter, year-over-year and KPI consistency checks remain pending.

## Disclaimer

This is an independent educational and portfolio project. It is not an official HDFC Bank report and does not represent verified financial disclosures. Source data should be checked for sharing permissions and personal information before public upload.

---

## Author

**Swayam Vekariya**  
Data Analytics Portfolio | Power BI · SQL · Python · Excel
