# Northbridge Retail Intelligence

A Power BI project analysing sales performance across 12 stores from January 2024 to December 2025.\n\n[Download the Power BI project files](Northbridge-Retail-BI-Project.zip).

## Business question

Are stores meeting their revenue targets, and where should management investigate performance gaps?

## Data model

The model uses two fact tables:

- **Sales_Cleaned**: one row per sales order line
- **Targets**: one row per store per month

Dimensions:

- Customers
- Products
- Stores
- Salespeople
- Date

Sales and Targets are connected through the shared Stores and Date dimensions.

### Table grain and relationships

- **Sales_Cleaned:** one row per order line, identified by `OrderID` + `LineNumber`
- **Targets:** one row per store per month
- **Customers, Products, Stores and Salespeople:** lookup tables that filter Sales
- **Date:** filters Sales by `OrderDate` and Targets by `MonthStart`

Each lookup table has a one-to-many, single-direction relationship to its relevant fact table. Sales and Targets are not directly related; they share the Stores and Date dimensions.

## KPI definitions

- **Sales Revenue:** sum of quantity × unit price after discount.
- **Revenue Target:** sum of monthly store targets.
- **Revenue Variance:** Sales Revenue − Revenue Target.
- **Revenue Variance %:** Revenue Variance ÷ Revenue Target.
- **Cost of Goods Sold:** quantity × product unit cost.
- **Gross Profit:** Sales Revenue − Cost of Goods Sold.
- **Gross Margin %:** Gross Profit ÷ Sales Revenue.
- **Orders:** distinct count of OrderID.
- **Average Order Value:** Sales Revenue ÷ Orders.
- **Months Below Target:** count of months where Sales Revenue is below Revenue Target.

## Data quality checks and treatment

- **Duplicate sales lines:** Found 20 duplicated `OrderID` + `LineNumber` combinations. Each duplicate appeared twice and matched across all columns. Removed the extra rows, reducing Sales from 18,020 to 18,000 rows.
- **Duplicate customers:** Found one duplicated `CustomerID` record and removed it, leaving 500 customer records.
- **Unmatched customers:** Found 10 sales rows linked to `CustomerID 9999`, which is absent from Customers. Kept these sales rows for investigation rather than dropping their revenue.
- **Region formatting:** Trimmed extra whitespace from the Region column in Power Query.

## Key findings

Across all stores, sales revenue was **£7,585,689.30** against **£8,479,002** in targets, a shortfall of **£893,312.70** (−10.5%).

Store 11 generated **£586,455.93** against a **£773,195** target (−24.2%) and missed target in **20 of 24 months**.

## Report pages

- **Executive Overview**: overall performance and store variance
- **Store Detail**: monthly performance, product category revenue and salesperson revenue

## Screenshots

### Executive Overview
![Executive Overview](screenshots/executive-overview.png)

### Store Detail
![Store Detail](screenshots/store-detail.png)

## Data

The training data is synthetic and contains no real customer information.
## Open the project locally

The Power Query source paths use a placeholder project folder. After cloning or extracting this project, update the CSV source paths in Power Query to your local `data/raw` folder before refreshing.
