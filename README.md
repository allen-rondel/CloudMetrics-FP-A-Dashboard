# CloudMetrics FP&A Dashboard

## Overview

The **CloudMetrics FP&A Dashboard** is an end-to-end Financial Planning & Analysis (FP&A) project designed to simulate a real-world corporate finance reporting environment for a SaaS company.

This project demonstrates how SQL, Power BI, Excel, and Python can be used together to transform raw transactional data into executive-level financial reporting and business intelligence. The solution provides interactive dashboards that monitor company performance, compare actual results against budget, evaluate profitability, and forecast future revenue using historical financial data.

The project follows industry-standard FP&A and Business Intelligence practices, including dimensional data modeling, SQL data transformation, DAX calculations, and executive dashboard design.

---

## Business Scenario

CloudMetrics Technologies is a fictional B2B SaaS company experiencing slowing revenue growth across multiple regions.

Leadership requires a centralized dashboard to answer key financial questions, including:

* Are we meeting our revenue targets?
* Which products generate the highest profitability?
* Which regions are outperforming or underperforming expectations?
* How do actual results compare to budget?
* What is the projected revenue for upcoming months?
* Which business drivers are impacting overall financial performance?

As the FP&A Analyst, the objective is to build a reporting solution that enables executives to make informed, data-driven decisions.

---

## Project Objectives

* Design an enterprise-style financial reporting database
* Build a dimensional (star schema) data model
* Analyze financial performance using SQL
* Create executive dashboards in Power BI
* Compare Budget vs. Actual performance
* Forecast future revenue
* Develop reusable DAX measures
* Simulate an FP&A reporting workflow

---

## Technologies Used

* SQL
* Power BI
* Microsoft Excel
* Python
* DAX
* Git & GitHub

---

## Dashboard Features

### Executive Dashboard

* Revenue KPIs
* Gross Profit
* Gross Margin
* Operating Expenses
* Operating Income
* Budget Variance
* Revenue Growth
* Forecast Summary

### Revenue Analysis

* Revenue by Product
* Revenue by Region
* Monthly Revenue Trends
* Top Customers
* Customer Segmentation

### FP&A Dashboard

* Budget vs. Actual Analysis
* Department Expenses
* Headcount Analysis
* Revenue per Employee
* Operating Margin
* Variance Analysis

### Forecast Dashboard

* Revenue Forecast
* Historical Trends
* Scenario Analysis
* Best Case
* Base Case
* Worst Case

---

## Database Structure

The project uses a dimensional star schema.

### Fact Tables

* Sales
* Budget
* Expenses

### Dimension Tables

* Calendar
* Products
* Customers
* Regions
* Employees

---

## SQL Concepts Demonstrated

* JOINs
* Common Table Expressions (CTEs)
* Window Functions
* Aggregate Functions
* CASE Statements
* Views
* Data Cleaning
* Financial Calculations

---

## Power BI Concepts Demonstrated

* Star Schema Modeling
* Relationships
* DAX Measures
* Time Intelligence
* KPI Cards
* Drill-Through Pages
* Interactive Slicers
* Conditional Formatting
* Bookmarks
* Dynamic Titles

---

## Financial Metrics

* Revenue
* Cost of Goods Sold (COGS)
* Gross Profit
* Gross Margin
* Operating Expenses
* Operating Income
* Budget Variance
* Revenue Growth
* Revenue per Employee
* Forecast Accuracy

---

## Repository Structure

```text
CloudMetrics-FPA-Dashboard
│
├── data/
│   ├── sales.csv
│   ├── budget.csv
│   ├── expenses.csv
│   ├── customers.csv
│   ├── products.csv
│   └── regions.csv
│
├── sql/
│   ├── schema.sql
│   ├── views.sql
│   ├── queries.sql
│   └── stored_procedures.sql
│
├── powerbi/
│   └── CloudMetrics_FP&A_Dashboard.pbix
│
├── python/
│   ├── generate_data.py
│   ├── clean_data.py
│   └── forecast.py
│
├── images/
│   ├── executive_dashboard.png
│   ├── revenue_dashboard.png
│   ├── fp&a_dashboard.png
│   └── forecast_dashboard.png
│
└── README.md
```

---

## Future Improvements

* Machine learning revenue forecasting
* Automated monthly data refresh
* Customer churn prediction
* Cash flow forecasting
* Rolling 12-month financial projections
* Executive PDF report generation

---

## Skills Demonstrated

* Financial Planning & Analysis (FP&A)
* Business Intelligence
* Data Analytics
* SQL
* Power BI
* DAX
* Financial Modeling
* Forecasting
* Budgeting
* Variance Analysis
* Data Visualization
* Executive Reporting
* Dashboard Development
* ETL & Data Transformation

---

## Author

**Allen Rondel**

Bachelor of Arts in Economics (2025)

Data Analyst | Financial Analytics | Business Intelligence | SQL | Power BI | Python | Financial Modeling

This project was developed to demonstrate practical FP&A, business intelligence, and financial analytics skills through an end-to-end reporting solution modeled after a real corporate finance environment.
