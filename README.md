# E-Commerce Sales Dashboard - Power BI

An interactive Power BI dashboard analyzing e-commerce sales data to identify top customers, best-selling products, and monthly revenue trends across countries. Built on the UCI Online Retail Dataset (541K+ transactions), connected via MySQL, with custom DAX measures for revenue calculation and time-based analysis.

![Dashboard Screenshot](dashboard-screenshot.png)

## Data Source

- **Dataset:** UCI Online Retail Dataset (541,909 transactions)
- **Connection:** MySQL (`online_retail_clean` table)
- **Tools:** Power BI Desktop, DAX, MySQL

## Key Visuals

- **Revenue by Country** — bar chart showing total revenue distribution across countries
- **Top 10 Customers by Revenue** — table ranking highest-spending customers
- **Top 10 Best-Selling Products** — bar chart of products by revenue
- **Monthly Revenue Trend** — column chart showing revenue growth over time
- **Sum of Quantity by Description** — bar chart of most frequently sold items
- KPI cards: Total Revenue, Monthly Revenue Growth, Average Order Value, Number of Orders

## DAX Measures

- **Revenue** = `[Quantity] * [UnitPrice]`
  Calculates transaction-level revenue by multiplying quantity sold by unit price.

- **MonthYear** = `FORMAT('store online_retail_clean'[InvoiceDate], "mmm yyyy")`
  Formats the invoice date into a readable month-year label (e.g., "Jan 2021") for chart axes.

- **MonthYearSort** = `FORMAT('store online_retail_clean'[InvoiceDate], "YYYYMM")`
  Numeric-style helper column used to sort MonthYear chronologically in visuals.

## Related Project

This dashboard uses the same dataset explored in my SQL analysis project: [sql-sales-analysis](https://github.com/Noor-h-h/sql-sales-analysis)

## Author

**Noor** — Aspiring Data Analyst
[LinkedIn](https://linkedin.com/in/noor-h-865b17360) | [GitHub](https://github.com/Noor-h-h)