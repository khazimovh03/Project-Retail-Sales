# Project-Retail-Sales
# Project-Retail-Sales

**Retail Sales & Inventory Management System built on Microsoft SQL Server (T-SQL)**

A complete, re-runnable SQL Server project that models a multi-branch retail company: from database design and business-rule enforcement, to analytical queries, reusable views and functions, transactional stored procedures, and an automated validation suite.


---

## Overview

This project simulates the data layer of a retail chain with several branches. It covers the full lifecycle of a sale: customers place orders through employees at a branch, optionally under a discount campaign; orders contain product lines, receive payments, move stock in and out of inventory, and can be partially or fully returned.

The goal was to go beyond "writing queries" and build something close to a real production database: strong integrity rules at the database level, safe multi-step operations wrapped in transactions, and tests that prove the rules actually hold.

## Key Features

- **Normalized relational schema** with 12 tables, primary/foreign keys, `UNIQUE`, `CHECK` and `DEFAULT` constraints, and supporting indexes
- **Business rules enforced inside the database** through 5 triggers (e.g. payments cannot exceed an order total, returns cannot exceed quantity sold)
- **18 analytical queries** using CTEs, window functions, subqueries, self joins and aggregations
- **8 views**, **10 functions** (scalar and inline table-valued) and **15 stored procedures**
- **Transaction-safe workflows** with `BEGIN TRANSACTION`, `TRY...CATCH`, `THROW` and locking hints (order completion, order cancellation, returns processing)
- **44 validation tests** that deliberately try to break the rules and confirm they are rejected
- **Re-runnable script**: the database is dropped and recreated on each run, and seed data is generated relative to the current date so "last 6 months" queries always return results

## Database Schema

| Area | Tables |
|---|---|
| People | `Customers`, `Employees` |
| Organization | `Branches` |
| Catalog | `Categories` (self-referencing hierarchy), `Suppliers`, `Products` |
| Sales | `Orders`, `OrderDetails`, `Payments`, `Campaigns` |
| Inventory | `StockMovements` (`IN`, `OUT`, `RETURN`, `ADJUSTMENT`) |
| After-sales | `Returns` |

> 💡 <img width="3709" height="2621" alt="er-diagram" src="https://github.com/user-attachments/assets/79231dd6-baa2-46cb-b56a-99815b177a0a" />


## Business Logic Highlights

- Revenue and sales KPIs are calculated **only from `Completed` orders**, using `OrderDetails.LineTotal`
- `LineTotal = Quantity × UnitPrice × (1 − Discount%)` is guaranteed by a `CHECK` constraint
- **Critical stock**: `UnitsInStock <= ReorderLevel`, with risk levels *Out of Stock*, *Critical* and *Low Risk*
- **Customer segments**: Low (< 500), Medium (500 to 1999.99), High (≥ 2000)
- **Return rate** = completed orders with an approved return ÷ completed orders × 100
- Completing an order automatically decreases stock and writes an `OUT` movement. If stock is insufficient, the whole transaction rolls back and the order stays `Pending`
  
> 💡<img width="3709" height="712" alt="order-lifecycle" src="https://github.com/user-attachments/assets/96ed8b0d-b7b8-422d-a8de-4736674d0950" />


## What's Inside

### Queries (1–18)
Customer order summaries, most active customers in the last 6 months (Top 5), customers with no orders (`NOT EXISTS`), spending rankings (`RANK` / `DENSE_RANK`), latest order per customer (`ROW_NUMBER`), sales by category, campaign impact analysis, monthly sales with CTEs, hourly sales patterns, branch × category sales matrix, an executive KPI report, critical stock list, top 5 best-selling products, frequently bought-together products (self join), employee and branch performance, return analysis, and payment analysis by method and city.

### Views (1–8)
`vw_ProductDetails`, `vw_OrderSummary`, `vw_OrderDetailAnalytics`, `vw_CustomerSpending`, `vw_CriticalStockMonitoring`, `vw_DailySales`, `vw_MonthlySales`, `vw_ReturnAnalysis`

### Functions (1–10)
Order totals, customer lifetime spend, days since registration / last order, unit profit and margin %, critical-stock table function, customer segmentation, order delay days, and revenue by date range.

### Stored Procedures
- **Data entry:** `usp_AddCustomer`, `usp_AddProduct`, `usp_UpdateProductPrice`, `usp_CreateOrder`, `usp_AddOrderDetail`, `usp_ProcessPayment`
- **Reporting:** `usp_MonthlySalesReport`, `usp_SalesByDateRange`, `usp_TopCustomers`, `usp_CriticalStockAlert`, `usp_BranchPerformance`, `usp_CustomerPurchaseHistory`
- **Transactional workflows:** `usp_CompleteOrder`, `usp_CancelOrder`, `usp_ProcessReturn`

### Triggers
Order rules, order-line rules, payment limits, return validation, and a payment-limit guard when order lines change.

### Validation Tests
Over 40 tests covering invalid emails, duplicate keys, negative values, overpayment, excessive returns, stock rollback on failure, cancelled orders excluded from revenue, and more. A helper procedure runs each statement and confirms the expected error was raised.

## Tech Stack

- Microsoft SQL Server
- T-SQL
- SQL Server Management Studio (SSMS)

## How to Run

1. Install **SQL Server** and **SSMS** (the free Developer or Express edition works).
2. Clone this repository:
   ```bash
   git clone https://github.com/khazimovh03/Project-Retail-Sales.git
   ```
3. Open `Retail_Sales_Inventory_Final_Project.sql` in SSMS.
4. Run the **entire script** with `F5`.

The script creates the `RetailSalesDB` database, builds all objects, loads sample data, runs the demos and finishes with the validation tests. It can be executed repeatedly.

> ⚠️ The script drops and recreates `RetailSalesDB` on every run. Do not run it against a database you want to keep.

## Skills Demonstrated

`Database Design` · `Normalization` · `Data Integrity` · `T-SQL` · `Joins & Subqueries` · `CTEs` · `Window Functions` · `Views` · `User-Defined Functions` · `Stored Procedures` · `Triggers` · `Transactions & Error Handling` · `Indexing` · `Data Validation & Testing` · `Business Analytics (KPIs)`

## Author

**Ülvi Khazimov**
GitHub: [@khazimovh03](https://github.com/khazimovh03)
LinkedIn: www.linkedin.com/in/ülvi-kazimov
Email: khazimovh613@gmail.com

---

*Feedback and suggestions are welcome.*
