# Retail Sales & Inventory Performance Analytics

## 1. Project Information

- Developer: Ankit Kumar Jangir
- Domain: Retail and Business Intelligence
- Technology: Microsoft Power BI
- Analysis Period: 2024–2025
- Report Pages: 3
- Source Datasets: 5
- Data Model: Fact Constellation Schema

## 2. Executive Summary

This project provides an interactive business intelligence solution for monitoring retail sales, product profitability, and inventory performance.

The solution integrates multiple datasets into a centralized analytical model to support business performance monitoring and informed decision-making.

## 3. Business Problem

Retail businesses require visibility into sales performance, product profitability, regional revenue, stock availability, and inventory efficiency.

This project addresses these analytical requirements through three interconnected Power BI report pages.

## 4. Business Objectives

- Monitor revenue and gross profit.
- Analyze sales performance across regions and cities.
- Evaluate product and category profitability.
- Compare current and previous-year revenue trends.
- Monitor inventory levels and stock value.
- Identify regional stockout risks.
- Support business and inventory planning.

## 5. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX
- CSV Data Sources
- Relational Data Modeling
- Data Visualization
- Business Intelligence

## 6. Dataset Architecture

| Table | Type | Purpose |
|---|---|---|
| Sales | Fact | Sales transactions and revenue analysis |
| Inventory | Fact | Inventory and stock performance |
| Product | Dimension | Product and category information |
| Store | Dimension | City and regional information |
| Calendar | Dimension | Date-based analysis |

## 7. Data Preparation and ETL

The project follows an ETL-based analytical workflow:

1. Extract data from CSV source files.
2. Review source data quality.
3. Standardize data types and formats.
4. Prepare date and calendar attributes.
5. Establish relationships between tables.
6. Develop business calculations.
7. Design interactive report pages.

## 8. Data Modeling

The project uses a Fact Constellation Schema,
also known as a Galaxy Schema.

It contains two fact tables and three shared
dimension tables.

### Fact Tables

- Sales
- Inventory

### Dimension Tables

- Product
- Store
- Calendar

### Relationships

| Dimension Table | Fact Table | Cardinality |
|---|---|---|
| Product | Sales | One-to-Many |
| Product | Inventory | One-to-Many |
| Store | Sales | One-to-Many |
| Store | Inventory | One-to-Many |
| Calendar | Sales | One-to-Many |
| Calendar | Inventory | One-to-Many |

The model uses single-direction filtering
from dimension tables to fact tables.

## 9. Key Performance Indicators

### Sales Performance

| KPI | Dashboard Value |
|---|---:|
| Total Revenue | INR 29.14 Million |
| Gross Profit | INR 8.96 Million |
| Profit Margin | 30.76% |
| YoY Growth | Blank in displayed view |

### Product and Profitability

| KPI | Dashboard Value |
|---|---:|
| Total Units Sold | 25,163 |
| Average Selling Price | INR 1,157.95 |
| Average Order Value | INR 2,913.75 |
| Total Discount Value | INR 2.61 Million |

### Inventory Performance

| KPI | Dashboard Value |
|---|---:|
| Closing Stock | 2,119 |
| Closing Stock Value | INR 1.59 Million |
| Inventory Turnover | 11.40 |
| Stockout Rate | 2.08% |

All values reflect the dashboard screenshots
with Year, Region and Category set to All.

## 10. Dashboard Pages

### Page 1: Sales Performance Overview

This page provides an overview of retail sales
and financial performance.

Visualizations:

- Total Revenue
- Gross Profit
- Profit Margin
- YoY Growth
- Monthly Revenue Trend
- Region-wise Revenue
- Category-wise Revenue
- City-wise Performance

![Sales Performance](Sales%20Performance.png)

### Page 2: Product & Profitability Analysis

This page evaluates product performance,
revenue contribution, and profitability.

Visualizations:

- Total Units Sold
- Average Selling Price
- Average Order Value
- Total Discount Value
- Top 5 Products by Revenue
- Revenue by Category
- Category-wise Profit Margin
- Product Performance Details

![Product Profitability](Product%20%26%20Profitability.png)

### Page 3: Inventory & Stock Analysis

This page focuses on inventory efficiency,
stock availability, and stockout performance.

Visualizations:

- Closing Stock
- Closing Stock Value
- Inventory Turnover
- Stockout Rate
- Monthly Inventory Trend
- Category-wise Stock Value
- Region-wise Stockout Rate
- Product Inventory Details

![Inventory Analysis](Inventry%20%26%20Stock%20Analysis.png)

## 11. Dashboard Interactivity

- Year slicer
- Region slicer
- Category slicer
- Report page navigation
- Interactive KPI cards
- Conditional formatting
- Detailed performance tables
- Dynamic visual filtering

## 12. Key Business Findings

- Total revenue reached INR 29.14 million.
- Gross profit reached INR 8.96 million.
- Overall profit margin was 30.76%.
- West was the highest revenue-generating region.
- Pune was the highest revenue-generating city.
- Cookware generated approximately INR 2.58 million
  in revenue.
- Home & Living achieved the highest category
  profit margin of 33.62%.
- South recorded a stockout rate of 8.33%.
- Electronics had the highest category stock value.

## 13. Business Recommendations

- Investigate stockout causes in the South region.
- Evaluate opportunities to improve East region sales.
- Review profitability drivers in Personal Care.
- Maintain stock availability for high-revenue products.
- Assess inventory allocation across categories.
- Monitor monthly revenue and inventory trends.

## 14. Future Enhancements

- Automated data refresh
- Sales forecasting
- Inventory demand forecasting
- Row-level security
- Drill-through analysis
- Power BI Service deployment
- Enhanced time-intelligence reporting

## 15. Project Limitations

- Analysis is based on the available source datasets.
- Dashboard values depend on filter selection.
- YoY Growth is blank in the displayed overview
  and requires further validation.
- Exact DAX formulas require separate verification.

## 16. Conclusion

This project demonstrates an end-to-end Power BI
solution for retail sales, product profitability,
and inventory performance analytics.

It highlights practical skills in data preparation,
relational data modeling, DAX, KPI development,
dashboard design, and business intelligence.

## 17. Author

Ankit Kumar Jangir

Power BI Developer | Data Analyst
Email: ankitkumarjangir16@gmail.com

GitHub: https://github.com/akki6480
