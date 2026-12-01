# Olist E-commerce Data Engineering Pipeline

An end-to-end data pipeline built in Databricks on the public Olist Brazilian e-commerce dataset (about 100k orders, 2016 to 2018). Raw CSVs are profiled, cleaned, validated, and modeled into a star schema for reporting.

## Architecture

Medallion layers, all in Unity Catalog under `ecommerce`:

- **Bronze:** the nine raw CSVs in the `raw_data` volume, unchanged.
- **Silver:** cleaned, typed, and trimmed tables in `ecommerce.silver`, with data-quality flags kept as columns.
- **Gold:** six dimensions and one fact table in `ecommerce.gold`, a star schema for reporting.

Pipeline order (Databricks Job `olist_pipeline`): eight silver notebooks, then `gold_build`.

## Repository Structure

- `profiling/`: data profiling notebooks, one per table, plus the cross-table checks.
- `silver/`: cleaning notebooks, one per table, plus the sellers history (SCD Type 2) notebook.
- `gold/`: `gold_build`, which builds the star schema and key checks.
- `docs/`: ER diagram (coming soon).

## Data Profiling

Each table was profiled before cleaning: grain, primary keys, nulls, value domains, whitespace and casing, row counts against source, and referential integrity.

## Data Model

- **Fact:** `fact_order_items`, one row per item sold (price, freight, delivery days, delivery_late).
- **Dimensions:** `dim_customers`, `dim_sellers`, `dim_products`, `dim_geolocation`, `dim_category`, `dim_date`.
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
| Categories with no translation | 2 | Documented, not translated |
| Customer zip prefixes missing from geolocation | 157 | Documented as a known gap |
| Seller zip prefixes missing from geolocation | 7 | Documented as a known gap |

## Business Definitions

- **Total Sales:** sum of item price.
- **Total Orders:** distinct order_id.
- **Late Delivery %:** share of delivered items with delivery after the estimated date.
- **Avg Delivery Days:** average days from purchase to customer delivery.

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

## Known Limitations

- Geolocation is averaged to one point per zip prefix, and the city kept is one spelling when variants exist.
- Two product categories have no English translation.
- The pipeline rebuilds all tables each run (full refresh, overwrite), not incremental.
- Dimensions are not SCD-versioned; they show current values only.
- SCD Type 2 history for sellers is simulated and applied with overwrite, not MERGE.

## Credits

Layout and KPI ideas were inspired by a public Olist Power BI project. All data modeling, cleaning rules, measures, and findings were built independently.