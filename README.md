
# Executive Business Intelligence Dashboard

## Project Overview

This project demonstrates how business operating data can be transformed into an executive-level business intelligence solution.

Using a fictional four-location business and 24 months of synthetic operating data, the project evaluates financial performance, budget attainment, operating costs, and labor productivity.

The objective is to demonstrate the analytical process from raw data through data preparation, SQL validation, KPI development, and executive reporting.

## Business Questions

The dashboard is designed to answer five core management questions:

1. How is revenue trending over time?
2. Which locations are outperforming or underperforming?
3. How effectively are locations meeting sales budgets?
4. What is driving changes in operating contribution?
5. Where should leadership focus operational improvements?

## Technology Stack

- Microsoft Power BI
- DAX
- Power Query (M)
- SQL
- Python
- CSV data modeling

## Dataset

The project uses synthetic monthly operating data representing four fictional business locations over 24 months.

The dataset includes:

- Net sales
- Transactions
- Labor hours
- Labor costs
- Cost of goods sold (COGS)
- Other operating expenses
- Budgeted sales

No confidential or proprietary business information is used.

## Planned Dashboard Pages

### 1. Executive Overview
- Net sales
- Operating contribution
- Operating contribution percentage
- Sales versus budget
- Monthly sales trends
- Location performance comparison
- Operating cost composition

### 2. Location Performance
- Location rankings
- Sales and contribution comparisons
- Monthly performance trends
- Location-level KPI analysis

### 3. Cost and Productivity
- Labor cost percentage
- COGS percentage
- Sales per labor hour
- Transactions per labor hour
- Operating expense trends

## Analytical Methodology

Operating contribution is calculated as:

Net Sales - Labor Cost - COGS - Other Operating Expenses

This is a management-analysis metric, not EBITDA or net income. It excludes items such as corporate overhead, interest, taxes, and depreciation.

KPIs will be developed as reusable DAX measures. A separate date table will support time intelligence and consistent reporting periods.

SQL queries will independently validate key calculations and identify performance trends.

## Repository Structure

```text
executive-business-intelligence-dashboard/
│
├── data/
│   └── monthly_store_performance.csv
│
├── dax/
│   ├── measures.dax
│   ├── date_table.dax
│   └── time_intelligence.dax
│
├── power_query/
│   ├── performance_query.m
│   └── data_cleaning.m
│
├── sql/
│   ├── validation_queries.sql
│   └── performance_analysis.sql
│
├── docs/
│   ├── data_dictionary.md
│   ├── dashboard_design.md
│   └── executive_findings.md
│
└── README.md
```

## Data Quality and Validation

The project will include validation for:

- Duplicate location and month combinations
- Missing or invalid values
- Monthly record counts
- Operating contribution calculations
- Reconciliation of dashboard totals to source data
- Date filtering and time intelligence

## Project Status

**In development.**

The repository is being developed incrementally, beginning with the synthetic dataset, analytical model, and reusable calculations. Power BI Desktop will be used later to assemble and validate the finished dashboard.

## Author

Nicholas P. Jewell

Business Analytics | Strategic Analysis | Business Intelligence

This project reflects an approach to analytics centered on connecting technical analysis with practical business decisions.
