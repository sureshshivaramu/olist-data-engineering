# Olist E-commerce Data Engineering Pipeline

An end-to-end data pipeline built in Databricks on the public Olist Brazilian e-commerce dataset (about 100k orders, 2016 to 2018). Raw CSVs are profiled, cleaned, validated, and modeled into a star schema, then reported in Power BI.

## Architecture

Medallion layers, all in Unity Catalog under `ecommerce`:

- **Bronze:** the nine raw CSVs in the `raw_data` volume, unchanged.
- **Silver:** cleaned, typed, and trimmed tables in `ecommerce.silver`, with data-quality flags kept as columns.
- **Gold:** six dimensions, one fact table, and one review dimension in `ecommerce.gold`, a star schema for reporting.

Pipeline order (Databricks Job `olist_pipeline`): eight silver notebooks, then `gold_build`.

## Repository Structure

- `profiling/`: data profiling notebooks, one per table, plus the cross-table checks.
- `silver/`: cleaning notebooks, one per table, plus the SCD Type 2 sellers notebook.
- `gold/`: `gold_build`, which builds the star schema, the review table, and key checks.
- `docs/`: ER diagram (`er_diagram.png`).
- `power_bi/`: Power BI report and dashboard screenshots.

## Data Profiling

Each table was profiled before cleaning: grain, primary keys, nulls, value domains, whitespace and casing, row counts against source, and referential integrity.

## Data Model

- **Fact:** `fact_order_items`, one row per item sold (price, freight, delivery days, delivery_late).
- **Dimensions:** `dim_customers`, `dim_sellers`, `dim_products`, `dim_geolocation`, `dim_category`, `dim_date`.
- **Review dimension:** `dim_order_reviews`, one row per order with the average review score, related to the fact on `order_id`.
- **Composite keys:** order_payments (order_id + payment_sequential), order_items (order_id + order_item_id), order_reviews (review_id + order_id).
- `customer_unique_id` identifies the real person, while `customer_id` is per order.

## Slowly Changing Dimensions (SCD Type 2, sellers)

`silver.sellers_history` keeps every version of a seller, so questions like "where was this seller on a given date?" can be answered.

- **Columns:** `effective_from`, `effective_to` (9999-12-31 means still current), and `is_current`.
- **Initial load:** every seller starts with `effective_from` = 2018-01-01, the start of the Olist data period.
- **Change example:** seller `3442f8959a84dea7ee197c632cb2df15` moves from SP to RJ on 2018-06-01. The SP row is closed (`effective_to` = 2018-06-01, `is_current` = false), and a new RJ row is added as current.
- **Simulated:** the history is created for learning. Olist has one snapshot per seller, so this change is not from real source data.
- **Limitation:** the change is applied to one seller with an overwrite, not a production MERGE. A repeat run would add another version.

Customers and products use Type 1 (current value only), since their history is not needed for this analysis.

## Data Quality Findings

| Finding | Count | Handling |
|---|---|---|
| Products with 0 g weight | 4 | Set to null, flagged `is_weight_missing` |
| Delivered orders with no delivery date | 8 | Kept, flagged `is_delivered_without_date` |
| Canceled orders with a delivery date | 6 | Kept, flagged `is_canceled_with_date` |
| Credit card payments with 0 installments | 2 | Kept, flagged `is_zero_installment_card` |
| Products with no category | 610 | Labeled "unknown" |
| Categories with no translation | 2 | Documented, shown as blank or untranslated |
| Customer zip prefixes missing from geolocation | 157 | Documented as a known gap |
| Seller zip prefixes missing from geolocation | 7 | Documented as a known gap |

## Business Definitions

- **Total Sales:** sum of item price (freight excluded).
- **Total Orders:** distinct order_id (98,666 in the fact table).
- **Total Items Sold:** count of order items (112,650).
- **Avg Order Value:** Total Sales divided by Total Orders ($137.75).
- **Late Delivery %:** delivered items arriving after the estimated date, divided by delivered items (7.91%).
- **Avg Delivery Days:** average days from purchase to customer delivery (12.41).
- **Avg Review Score:** average of order review scores, calculated for each month and for each state. The overall figure is 4.11.
- **Seller Review Score:** average order review score for orders fulfilled by each seller.
- **Active Sellers:** distinct seller_id with at least one sold item (3,095).
- **Total Freight:** sum of freight value ($2.25M).

## Verified Results

| Table | Rows |
|---|---|
| dim_customers | 99,441 |
| dim_sellers | 3,095 |
| dim_products | 32,951 |
| dim_geolocation | 19,015 |
| dim_category | 72 |
| dim_date | 1,096 |
| fact_order_items | 112,650 |

All key checks (customer, seller, product, date) return 0 orphan rows.

## Power BI Report

Report file: `power_bi/Olist_Sales_Delivery_Report.pbix`. It needs Power BI Desktop and connects to the gold tables in Databricks, so it will only refresh with access to the workspace.

Three pages, with navigation between them and shared Year, State, and Product Category slicers:

- **Sales Overview:** KPI cards, sales by product category, sales by seller state, sales vs last year, and the daily sales trend.
- **Logistics & Delivery:** Avg Delivery Days, Late Delivery %, Avg Review Score by Month (4.11 overall), a state-level delivery table with review scores by state, and average delivery days vs review score by month.
- **Seller Performance:** Total Freight, Total Items Sold, Total Sales, Avg Review Score by Month (4.11), a seller revenue table (sales, orders, average order value, and seller review score), and an order review table.

Screenshots:

![Sales Overview](power_bi/dashboard_sales.png)
![Logistics & Delivery](power_bi/dashboard_logistics.png)
![Seller Performance](power_bi/dashboard_seller.png)

## Known Limitations

- Geolocation is averaged to one point per zip prefix, and the city kept is one spelling when variants exist.
- Two product categories have no English translation, so they appear as a blank or untranslated category.
- 2016 is a partial year (about 50K of sales), so trend conclusions use 2017 and 2018.
- The pipeline rebuilds all tables each run (full refresh, overwrite), not incremental.
- Dimensions are not SCD-versioned; they show current values only.
- SCD Type 2 history for sellers is simulated and applied with overwrite, not MERGE.
- The Power BI report connects to Databricks in DirectQuery mode, so it needs workspace access to refresh.
- The Total Orders and Active Sellers cards are text measures, so they can't be summed or used in other calculations.
- Seller segmentation (RFM) and year-over-year growth on the Sales page are not built, so the report doesn't show seller tiers or growth rates.
