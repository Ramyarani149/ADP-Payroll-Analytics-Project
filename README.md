# ADP-Inspired Payroll Management & Analytics System

## Project purpose
A beginner-friendly portfolio simulation of common payroll operations: employee master data, attendance, earnings, deductions, payroll calculations, validation and reporting.

**Important:** This is an independent training project inspired by common payroll workflows. It is not official ADP software, does not connect to ADP systems, and does not implement jurisdiction-specific statutory payroll rules.

## Tools
- Microsoft Excel (review, formulas, PivotTables and charts)
- MySQL 8+ (relational storage and analysis)
- Python 3.10+ (Pandas-based payroll processing)

## Folder structure
- `data/` — sample employee, attendance and deduction CSVs
- `sql/` — database schema and practice queries
- `src/` — Python payroll calculation and validation script
- `reports/` — generated reports (created after running the script)
- `ADP_Payroll_Starter.xlsx` — workbook with source data and payroll register

## How to run
1. Install Python 3.10 or newer.
2. Open a terminal in this project folder.
3. Install dependencies: `pip install -r requirements.txt`
4. Run: `python src/payroll_analysis.py`
5. Review the CSV files created in `reports/`.

## MySQL setup
1. Open MySQL Workbench.
2. Run `sql/payroll_queries.sql` to create the database and tables.
3. Use the Table Data Import Wizard to import the three CSV files into their matching tables.
4. Run the analysis queries.

## Excel
Open `ADP_Payroll_Starter.xlsx`. Review the Employees, Attendance, Deductions and Payroll Register sheets. The workbook contains example formulas and a department summary chart.

## Training calculation assumptions
- Fixed monthly earnings = basic salary + HRA + other allowances.
- Attendance-adjusted earnings = fixed monthly earnings / working days * present days.
- Illustrative overtime pay = basic salary / 30 / 8 * 1.5 * overtime hours.
- Deductions are sample values supplied in the dataset.
- Net salary = gross earnings - total deductions.

These are deliberately simplified classroom assumptions. Actual payroll depends on employer policy, country/state law, pay-period rules, employee tax status and approved benefit/deduction arrangements. Do not use this sample to pay real employees.

## Suggested project questions
1. Which department has the highest net payroll?
2. What is the total gross payroll and net payroll?
3. Which employees have attendance exceptions?
4. Which employees have the highest overtime pay?
5. Are there missing or duplicate employee records?
6. How do deductions compare across departments?

## Resume bullet (use only after completing and validating)
Built an ADP-inspired payroll analytics project using Excel, MySQL and Python to process employee, attendance and deduction data, calculate illustrative payroll, flag data-quality exceptions and summarize department-wise payroll expenses.
