# Superstore Sales Analysis: Excel Dashboard Project

An end-to-end sales and profitability analysis built **entirely in Microsoft Excel**: data cleaning, lookups, calculated columns, pivot tables, slicers and an interactive dashboard.

## Business questions

- Which regions, categories and products make or lose money?
- How do discounts affect profit?
- How large is the return rate?
- How are sales and profit trending over time?

## Dataset

Superstore sample dataset (Tableau sample data): 10,194 order lines from 3 Jan 2023 to 30 Dec 2026, with separate `Returns` and `People` (regional manager) tables.

## Workbook structure

| Sheet | Purpose |
|---|---|
| Dashboard | 6 KPI cards, 4 slicers (Region, Category, Order Year, Order Month) and 5 charts |
| Pivots | 7 pivot tables behind the dashboard charts |
| DiscountAnalysis | Discount vs profit pivot and chart |
| Clean Data | Cleaned order table (`tblOrders`) with calculated columns and data validation |
| Raw Data | Original, untouched order data |
| People, Returns | Lookup tables (regional managers, returned orders) |

## What was done

**Data cleaning**
- Checked for blanks (none found) and removed 2 exact duplicate order lines (10,194 rows became 10,192).
- Added data validation: dropdown lists and an Order Date rule that blocks future dates.

**Calculated columns (Excel table)**
- Order Year, Order Month, Shipping Days, Profit Margin %, Loss Flag, Discount band
- Regional Manager (**XLOOKUP**) and Returned? (**VLOOKUP**)

**Pivots and dashboard**
- Pivot tables and pivot charts for the monthly trend, sub-category sales and profit, top 10 customers, top 10 products and discount analysis
- Slicers connected to the pivot charts
- KPI cards: Total Sales, Total Orders, Total Profit, Profit Margin, Return Rate, Unique Customers

## Key findings

- Sales of about 23.3 lakh and profit of about 2.92 lakh, a **12.56% profit margin**, from 5,111 orders and 804 customers. The return rate is **5.79%**.
- Yearly sales grew from 493,660 (2023) to 745,568 (2026), about +51%.
- **Discounts are the main profit leak:** 1,369 of the 1,414 order lines with a discount of 30% or more (97%) lose money.
- **Technology** leads sales at a 17.4% margin; **Furniture** earns only a 2.6% margin. Tables, Bookcases and Supplies are loss-making sub-categories.
- **West** has the best margin (15.0%); **Central** has the lowest (7.9%).

