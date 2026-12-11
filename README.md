# Customer Sales & Retention Analysis (AdventureWorks)

[Русская версия](./README_RU.md)

## Project Overview

An educational retail analytics project using the AdventureWorks data warehouse to explore sales performance, customer purchasing behavior, retention and assortment structure.

## Executive Summary

- The original analysis identifies weak repeat purchasing despite growth in orders and revenue.
- More than half of the customer base was assigned to the "Lost Customers" RFM segment in the original analysis. This is a rule-based classification, not a measured churn rate.
- ABC-XYZ analysis identifies products with different revenue contributions and order-frequency variability.

## Tech Stack & Skills

- **SQL (MS SQL Server):** joins, CTEs, window functions, conditional aggregation, PIVOT.
- **Python:** pandas, NumPy, SQLAlchemy, matplotlib, seaborn.
- **Power BI:** DAX, interactive dashboards, retention reporting.

## Dataset

Microsoft AdventureWorks sample data warehouse. The SQL scripts reference `AdventureWorksDW2025`.

[Microsoft sample databases](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure)

## Project Workflow

### 1. Sales & Customer Analysis

Calculate revenue, order counts and average order value; explore customer, geography, product and time dimensions; segment customers using RFM rules.

[SQL scripts](./SQL)

### 2. Cohort Analysis

Group customers by first observed purchase month and calculate monthly repeat-purchase rates using SQL and pandas.

### 3. ABC-XYZ Analysis

Classify products by cumulative revenue contribution (ABC) and relative variability of monthly order counts (XYZ).

[Python analysis and findings](./Python_Analysis)

## Dashboard Preview

![Sales overview](./Images/BI_Overview_Dashboard.png)

![Cohort dashboard](./Images/BI_Cohort_Dashboard.png)

[Download Power BI report](./Dashboard/BI_dashboards.pbix)

## Business Recommendations

- Test targeted loyalty offers for customers with low repeat-purchase frequency.
- Use customer segments to prioritize personalized campaigns.
- Evaluate cross-selling opportunities and category-level assortment strategies.
- Incorporate inventory costs, service levels and demand forecasts before changing procurement policies.

## Final Report

[Business analysis report (PDF)](./Report/Business_Analysis_Report.pdf)

## Reproducing the Analysis

Restore the AdventureWorks sample warehouse to MS SQL Server, configure the local database connection in the notebooks and Power BI, and install pandas, NumPy, SQLAlchemy, pyodbc, matplotlib and seaborn.

## Limitations

The analysis uses a sample database. RFM segments are based on selected thresholds. SQL and Python currently use different date fields for parts of the analysis (OrderDate and DueDate), so their cohort outputs are not directly comparable without harmonization. XYZ groups measure relative order-count variability, not inventory demand in units. The recommendations are hypotheses rather than validated operational outcomes.
