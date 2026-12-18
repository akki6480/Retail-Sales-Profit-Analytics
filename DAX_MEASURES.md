# DAX Measures Documentation

## Retail Sales & Inventory Performance Analytics

## 1. Overview

This project contains 21 DAX measures designed
to support sales analysis, profitability reporting,
inventory monitoring, time intelligence, and
dynamic product selection.

## 2. Sales Measures

| Measure | Business Purpose |
|---|---|
| Total Revenue | Measures overall sales revenue |
| Total Cost | Measures total sales-related cost |
| Gross Profit | Evaluates gross profitability |
| Profit Margin % | Measures profitability as a percentage |
| Total Orders | Tracks total customer orders |
| Total Units Sold | Measures total product units sold |
| Average Order Value | Evaluates average revenue per order |
| Average Selling Price | Evaluates average revenue per unit |
| Total Discount Value | Tracks total discounts |
| Previous Year Revenue | Supports prior-year revenue comparison |
| YoY Growth % | Measures year-over-year revenue growth |
| MTD Revenue | Tracks month-to-date revenue |
| YTD Revenue | Tracks year-to-date revenue |

## 3. Inventory Measures

| Measure | Business Purpose |
|---|---|
| Average Inventory Value | Evaluates average inventory investment |
| Closing Stock | Tracks closing inventory quantity |
| Closing Stock Value | Measures closing inventory value |
| Inventory Turnover | Evaluates inventory utilization efficiency |
| Stockout Count | Tracks stockout occurrences |
| Stockout Rate % | Measures the percentage of stockouts |
| Total Units Received | Tracks inventory receipts |

## 4. Product Measures

| Measure | Business Purpose |
|---|---|
| Selected Product Name | Supports dynamic product selection and reporting |

## 5. Time Intelligence

The project includes four measures supporting
date-based performance analysis:

- Previous Year Revenue
- YoY Growth %
- MTD Revenue
- YTD Revenue

These measures support revenue comparisons
and period-based business reporting.

## 6. Dashboard KPI Results

The following values were observed with Year,
Region and Category filters set to All.

| KPI | Value |
|---|---:|
| Total Revenue | INR 29.14M |
| Gross Profit | INR 8.96M |
| Profit Margin | 30.76% |
| Total Units Sold | 25,163 |
| Average Selling Price | INR 1,157.95 |
| Average Order Value | INR 2,913.75 |
| Total Discount Value | INR 2.61M |
| Closing Stock | 2,119 |
| Closing Stock Value | INR 1.59M |
| Inventory Turnover | 11.40 |
| Stockout Rate | 2.08% |

## 7. Data Model Architecture

The measures operate within a Fact Constellation
Schema consisting of:

### Fact Tables

- Sales
- Inventory

### Dimension Tables

- Product
- Store
- Calendar

The model contains six one-to-many relationships
with single-direction filtering.

## 8. Business Applications

- Revenue and profitability monitoring
- Product performance evaluation
- Regional sales comparison
- Inventory efficiency analysis
- Stockout monitoring
- Time-based performance reporting
- Dynamic KPI analysis

## 9. Validation Notes

- Measure names are verified against the
  Power BI model.
- KPI values are based on dashboard screenshots.
- Exact DAX expressions are available for
  inspection in the Power BI project file.
- YoY Growth requires further validation
  because it appears blank in the overview.

## 10. Author

Ankit Kumar Jangir

Power BI Developer | Data Analyst

GitHub:
https://github.com/akki6480
