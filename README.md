# HR Employee Attrition Analysis (SQL + Power BI)

## Goal
To find out why employees leave a company by analysing attrition across department, job role, overtime, income and marital status.

## Dataset
IBM HR Analytics Employee Attrition & Performance: 1,470 employees and 35 columns.
This is a fictional (sample) dataset created by IBM data scientists, not real company data.
Source: https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

## Tools Used
SQL (SQLite), Python (pandas) in Jupyter Notebook, Power BI

## What I Did
1. Loaded the CSV into a SQLite database
2. Wrote SQL queries (GROUP BY, CASE WHEN) to calculate attrition rate by department, overtime, job role, income band and marital status
3. Exported the results as CSV files
4. Built an interactive dashboard in Power BI

## Dashboard
![HR Attrition Dashboard](images/Screenshot 2026-12-08 141741.png)

## Key Findings
- Overall attrition rate is 16.1% (237 of 1,470 employees).
- Employees who work overtime have a much higher attrition rate (30.5%) than those who do not (10.4%).
- Sales Representatives have the highest attrition by job role (39.8%).
- Employees earning below 3,000 per month leave more often (28.6%) than those earning 10,000 or more (8.9%).
- Single employees (25.5%) leave more often than married (12.5%) or divorced (10.1%) employees.
- Sales has the highest attrition among departments (20.6%).

Note: These are patterns in a sample dataset. They show association, not proof of cause.

## Files
- `HR_Attrition_SQL_Analysis.ipynb`: SQL queries and results
- `HR_Attrition_Dashboard.pbix`: Power BI dashboard file
- `images/Screenshot 2026-12-08 141741.png`: dashboard screenshot
