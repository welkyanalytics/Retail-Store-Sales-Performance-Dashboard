# Retail Store Sales Performance Dashboard (End-to-End Pandas ETL & Power BI)

## Project Overview
This project transforms a raw, intentionally messy retail dataset into an interactive executive dashboard in Power BI. The goal is to track monthly sales performance, month-over-month (MoM) growth dynamics, product category contributions, and customer payment preferences.

## Dataset Information
* **Source:** Kaggle — *Retail Store Sales: Dirty for Data Cleaning*
* **Author:** Ahmed Mohamed (`ahmedmohamed2003`)
* **Scope:** 12,575+ retail transaction records spanning multiple product categories and payment channels.

## 📊 Dashboard Preview

![Retail Store Sales Performance Dashboard](retail_preview.png)


## Data Cleaning & Transformation (ETL Process)
Before building the data model, the raw dataset underwent thorough cleaning and standardization:
1. **Handling Missing & Inconsistent Values:** Standardized inconsistent labels (such as `Unknown Item` and `Unknown` discount flags) and resolved missing values in `Price Per Unit`, `Quantity`, and `Total Spent`.
2. **Data Type Standardization:** Converted string dates (`Transaction Date`) into proper `Date` formats and enforced numeric types (`Decimal` and `Whole Number`) for financial calculations.
3. **Data Modeling:** Built a dedicated DAX calendar table (`Dates`) marked as a Date Table and established a one-to-many (`1:*`) relationship with the fact table to enable accurate Time Intelligence calculations.

## Key DAX Measures
* **Core KPIs:** `Total Revenue`, `Total Transactions`, `Total Unit Sold`, and `Average Order Value (AOV)`.
* **Time Intelligence (MoM):** Created dynamic Month-over-Month comparison measures using `CALCULATE` and `DATEADD(..., -1, MONTH)` paired with conditional formatting (`UNICHAR` directional arrows) to highlight positive and negative monthly shifts.

## Dashboard Highlights
* **Dynamic KPI Cards (New):** Displays core metrics alongside MoM variance indicators (`▲ / ▼ % vs LM`) that update automatically based on the selected `Year-Month` slicer.
* **Total Revenue by Category:** Ranks all 8 product categories, highlighting top performers such as *Butchers*, *Beverages*, and *Electric Household Essentials*.
* **Total Revenue by Year-Month:** Preserves the full historical revenue trendline independent of single-month slicer selections via custom visual interactions.
* **Total Revenue by Payment Method:** Breaks down revenue share across *Cash*, *Credit Card*, and *Digital Wallet*, showing a balanced distribution (~32%–35% each).
