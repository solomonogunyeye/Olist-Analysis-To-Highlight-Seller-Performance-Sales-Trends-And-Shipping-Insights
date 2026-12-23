<p align="center">
  <img src="images/Olist Analysis Banner.png">
</p>

# Olist Seller Performance Analysis

## Project Overview

This project analyses the Olist Brazilian e-commerce dataset to understand seller performance, sales trends, revenue volatility, and shipping efficiency. The analysis builds derived seller-performance and seller-delivery base tables from raw order, order-item, seller, review, and product-category data, then uses SQL to identify top-performing sellers, delivery patterns, monthly seasonality, and product revenue leaders.

## Project Objectives

1. Identify Olist shipping efficiency and delivery performance.
2. Identify Olist seller efficiency and revenue contribution.
3. Analyse and identify sales trends across months and categories.
4. Deliver precise seller-level revenue and performance metrics.

## Business and Analytical Questions

- Which sellers generate the most revenue and sales volume?
- How does revenue vary per active day per seller?
- What is the average delivery time, and how does it vary by seller?
- How does sales volume vary across months (seasonality)?
- Which product categories generate the most revenue?
- Which states drive the most revenue?
- Which sellers combine high revenue with high volatility?
- What is the relationship between order date and ship date in specific cities?

## Dataset Overview

| Detail | Info |
|---|---|
| **Source** | Kaggle (Olist Brazilian E-Commerce Public Dataset) |
| **Scope** | Brazilian e-commerce transactions |
| **Source tables** | 5 CSV datasets |
| **Derived tables** | 2 SQL-created base tables (seller performance base, seller delivery base) |

### Data Sources

| File | Rows | Columns | Description |
|---|---|---|---|
| `data/olist_order_items_dataset.csv` | 112,650 | 7 | Order items with price, freight, product, seller |
| `data/olist_order_reviews_dataset.csv` | 99,224 | 8 | Order reviews with scores and comments |
| `data/olist_orders_dataset.csv` | 99,441 | 8 | Orders with status and timestamps |
| `data/product_category_name_translation.csv` | 71 | 2 | Product category name translation (Portuguese → English) |
| `data/olist_sellers_dataset.csv` | 3,095 | 4 | Seller information with location |

### Derived Tables (created via SQL)

| Table | Rows | Columns | Description |
|---|---|---|---|
| `seller_performance_base` | 102,425 | 11 | Seller-order-product grain with delivery days and revenue |
| `seller_delivery_base` | — | — | Seller delivery metrics base |

### Dataset Size — Verified vs. Documented

The previous README stated "500,000+ across 6 Tables." The verified Data-Dictionary documents:

- **5 source tables** totalling 314,481 records (order items 112,650 + reviews 99,224 + orders 99,441 + category translation 71 + sellers 3,095)
- **1 derived table** (`seller_performance_base`, 102,425 records)

The "500,000+" figure could not be reconciled with the verified source-file dimensions and is therefore not presented as verified. The 6-table count includes the derived `seller_performance_base` table; only 5 tables are original source datasets.

## Technology Stack

| Technology | Role |
|---|---|
| **SQL (PostgreSQL)** | Primary analytical tool — table creation, joins, aggregation, window functions, CTEs |
| **Tableau** | Dashboard and reporting platform (`dashboard/dashboard information.twb`) |
| **CSV exports** | Analytical outputs generated from SQL query results |

## Analytical Workflow

**Raw CSV datasets → SQL table creation → Derived base tables → Analytical queries → CSV outputs → Tableau dashboard**

1. **Raw data:** 5 CSV datasets representing orders, order items, sellers, reviews, and product category translations.
2. **Derived tables:** `seller_delivery_base` and `seller_performance_base` created via SQL `CREATE TABLE` with CTEs and joins.
3. **Analytical queries:** 14 SQL queries compute seller revenue, sales volume, delivery days, monthly seasonality, orders per hour, category revenue, state revenue, and seller volatility.
4. **Analytical outputs:** 12 CSV exports in `sql-query-answers/`.
5. **Dashboard:** Tableau workbook (`dashboard/dashboard information.twb`) visualises key findings.

## Methodology and Analytical Decisions

### Analytical Decision — Derived Base Tables (Order-Product Grain)

**Problem:** Joining orders, order items, and sellers repeatedly for every analytical query is inefficient and error-prone.

**Decision:** Create `seller_delivery_base` and `seller_performance_base` as derived tables at order-product grain.

**Reasoning:** Pre-joining and pre-aggregating at order-product grain preserves transaction-level detail while removing the need for repeated join functions in downstream queries.

**SQL Implementation:** `sql-queries/creation of the seller delivery base.sql` and `sql-queries/creation of the seller performance base.sql`

**Evidence:** Data-Dictionary.md documents both base tables (102,425 rows, 11 columns for seller performance base).

**Observed Result:** Derived tables contain seller_id, order_id, order timestamps, delivery days, revenue, quantity, product_id, and order_status.

**Limitation:** The `avg_delivery_days` column in the seller performance base is delivery days per order, not a true seller-level average; a true seller-level average requires a second grouping on `seller_id` on top of this table.

### Analytical Decision — NULL Delivery Timestamps

**Problem:** Delivery timestamp columns contain NULL values.

**Decision:** NULL delivery timestamps are retained rather than imputed or excluded.

**Reasoning:** NULLs represent orders not yet delivered at the time of data collection, cancellations, in-transit orders, or failed deliveries. Removing them would artificially inflate delivery performance metrics by excluding the worst-performing orders.

**Evidence:** `sql-query-answers/order delivery.csv`

**Limitation:** Delivery performance metrics are computed on delivered orders only; NULL delivery records are excluded from duration calculations.

### Analytical Decision — Seller-Level Revenue Grain

**Problem:** Revenue calculations must be attributed to the correct level of granularity.

**Decision:** Revenue is computed at order-product grain in the base table, then aggregated to seller level where needed.

**Reasoning:** Order-product grain preserves transaction-level detail; seller-level aggregation is a downstream operation, not baked into the base table.

**Limitation:** Metrics such as "revenue per active day" and "average seller revenue" require a defined denominator (active days, seller count) that must be specified at query time; the base table does not pre-compute these.

## Implementation and Evidence Traceability

| Analytical Question | SQL Query | CSV Output | Key Finding |
|---|---|---|---|
| Average order value per seller | `average order value per seller.sql` | `average order value per seller.csv` | Seller-level AOV |
| Average delivery days per seller | `avg delivery days per seller.sql` | `avg delivery days per seller.csv` | Seller delivery performance |
| Average revenue per day | `avg revenue per day(top 100).sql` | `avg revenue per day(top 100).csv` | Top sellers by daily revenue |
| Monthly seasonality | `monthly seasonality.sql` | `monthly seasonality.csv` (and `monthly seasonality by month.csv`) | March–August peak revenue |
| Order delivery | `order delivery.sql` | `order delivery.csv` | Delivery status distribution |
| Orders per hour | `orders per hour.sql` | `orders per hour.csv` | Hourly order distribution |
| Revenue per active day | `revenue per active days.sql` | `revenue per active days.csv` | Seller daily revenue |
| Revenue per seller | `revenue per seller.sql` | `revenue per seller.csv` | Seller revenue ranking |
| Sales volume per seller | `sales volume per seller.sql` | `sales volume per seller.csv` | Seller order volume |
| High revenue + high volatility | `Sellers with high revenue and high volatility.sql` | `Sellers with high revenue and high volatility.csv` | Volatile high performers |
| Top product by revenue | `top product per revenue.sql` | `top product per revenue.csv` | Category revenue leaders |

**Note:** The git history shows `sql-queries/avg revenue per day.sql` and `sql-query-answers/avg revenue per day.csv` were deleted in prior commits. The README does not reference these deleted files.

## Results and Analytical Findings

### Revenue and Sales Volume

| Metric | Value |
|---|---|
| Total revenue | R$13,591,643.70 |
| Top sellers' revenue share | 2.7% of sellers contribute 46% of total revenue |

### Delivery Performance

| Metric | Value |
|---|---|
| Sellers with delivery span < 20 days | 97% |
| Successful deliveries | 97% of orders |

### Monthly Seasonality

March through August show the highest revenue density. September, October, and December show notable revenue decline despite December being a major holiday month.

### Seller Performance

| Metric | Finding |
|---|---|
| Revenue per active day | Highest: R$6,729; 2.7% of sellers earn > R$1,000/active day |
| Revenue volatility | Top 20% of sellers have volatility < 50% of total revenue standard deviation |

### Key Findings

1. **Revenue concentration:** A small share of sellers (2.7%) drives a large share of revenue (46%), indicating a long-tail seller distribution.
2. **Delivery efficiency:** 97% of sellers deliver within 20 days, and 97% of orders are successfully delivered.
3. **Seasonal pattern:** Revenue peaks March–August; September–October decline despite no major commercial holidays; November shows a sales spike (Christmas purchases); December is largely a travel period.
4. **Seller reliability:** The top 20% of sellers show low revenue volatility (< 50% of total revenue standard deviation), indicating dependable partners.

## Visual Documentation

The `images/` directory contains:
- `Olist Analysis Banner.png` — Project banner
- `dashboard prv.png` through `dashboard prv 6.png` — Dashboard screenshots (6 views)
- `sql screenshot.png` through `sql screenshot 8.png` — SQL query screenshots (8 views)

All dashboard and SQL images are preserved in the repository. The dashboard is implemented as a Tableau workbook (`dashboard/dashboard information.twb`).

## Business Implications

- **Seller concentration:** The 2.7%/46% revenue concentration suggests Olist should prioritise retaining and supporting its top sellers, who drive disproportionate revenue.
- **Delivery performance:** With 97% of sellers delivering within 20 days and 97% order success, delivery is generally reliable; the remaining 3% of problematic deliveries warrant targeted investigation.
- **Seasonal inventory planning:** The March–August revenue peak and September–October decline inform inventory and staffing planning; the November spike (Christmas purchases) and December travel pattern suggest demand shifts rather than uniform year-end demand.
- **Seller reliability:** Low-volatility top sellers are dependable partners; high-revenue/high-volatility sellers present both opportunity and risk.

## Data Integrity and Validation

- **NULL delivery timestamps:** Retained (not imputed); represent undelivered, cancelled, in-transit, or failed orders. Excluding them would inflate delivery metrics.
- **Derived table grain:** `seller_performance_base` is built at order-product grain; seller-level metrics require downstream aggregation.
- **Duplicate handling:** Multiple duplicate rows removed during data cleaning (specific count not documented).
- **Date standardisation:** Dates confirmed to YYYY-MM-DD format; previously misaligned dates corrected.
- **SQL output verification:** Each analytical query has a corresponding CSV export; outputs align with query logic (GROUP BY, ORDER BY, LIMIT clauses).

## Limitations and Analytical Constraints

- **Dataset size discrepancy:** The README previously stated "500,000+ across 6 Tables"; verified source data totals 314,481 records across 5 source tables plus 1 derived table (102,425 rows). The 500,000+ figure is not supported by the source files and is not presented as verified.
- **Typo in key columns:** The previous README listed "Crders, Customers, Sellers, Reviews" — "Crders" appears to be a typo for "Orders"; the actual source tables are orders, order_items, sellers, reviews, and product_category_name_translation.
- **NULL delivery handling:** Delivery performance metrics exclude NULL delivery timestamps; this understates total order volume but avoids inflating performance.
- **Derived table dependency:** Seller-level metrics require aggregation on top of the base table; the base table itself is at order-product grain.
- **Revenue figure:** Total revenue (R$13,591,643.70) is stated in the README but could not be independently recomputed from the retained CSV exports during this review.

## Skills Demonstrated

| Skill Category | Specific Competencies |
|---|---|
| **SQL Analytics** | CTEs, window functions, JOINs, GROUP BY, aggregation, date extraction |
| **Database Design** | Derived base-table creation, grain definition, primary/foreign key documentation |
| **Seller Performance Analysis** | Revenue ranking, sales volume, delivery performance, volatility analysis |
| **Time-Series Analysis** | Monthly seasonality, order-purchase timestamp analysis |
| **Data Validation** | NULL handling, duplicate removal, date standardisation |
| **Business Intelligence** | Dashboard design (Tableau), seller segmentation, revenue concentration analysis |
| **Data Storytelling** | Translating seller metrics into business implications |

## Repository Structure

```text
Olist Analysis/
│
├── data/
│   ├── olist_order_items_dataset.csv              # 112,650 rows, 7 columns
│   ├── olist_order_reviews_dataset.csv            # 99,224 rows, 8 columns
│   ├── olist_orders_dataset.csv                   # 99,441 rows, 8 columns
│   ├── product_category_name_translation.csv      # 71 rows, 2 columns
│   └── olist_sellers_dataset.csv                  # 3,095 rows, 4 columns
│
├── dashboard/
│   └── dashboard information.twb                  # Tableau dashboard workbook
│
├── images/
│   ├── Olist Analysis Banner.png                  # Project banner
│   ├── dashboard prv.png … prv 6.png              # Dashboard screenshots (6)
│   └── sql screenshot.png … sql screenshot 8.png  # SQL screenshots (8)
│
├── sql-queries/                                     # 14 analytical SQL queries
│   ├── average order value per seller.sql
│   ├── avg delivery days per seller.sql
│   ├── avg revenue per day(top 100).csv             # Note: CSV stored in sql-queries
│   ├── creation of the seller delivery base.sql
│   ├── creation of the seller performance base.sql
│   ├── monthly seasonality by month.csv             # Note: CSV stored in sql-queries
│   ├── monthly seasonality.sql
│   ├── order delivery.sql
│   ├── orders per hour.sql
│   ├── revenue per active days.sql
│   ├── revenue per seller.sql
│   ├── sales volume per seller.sql
│   ├── Sellers with high revenue and high volatility.sql
│   └── top product per revenue.sql
│
├── sql-query-answers/                               # 12 corresponding CSV exports
│   ├── average order value per seller.csv
│   ├── avg delivery days per seller.csv
│   ├── avg revenue per day(top 100).csv
│   ├── monthly seasonality by month.csv
│   ├── monthly seasonality.csv
│   ├── order delivery.csv
│   ├── orders per hour.csv
│   ├── revenue per active days.csv
│   ├── revenue per seller.csv
│   ├── sales volume per seller.csv
│   ├── Sellers with high revenue and high volatility.csv
│   └── top product per revenue.csv
│
├── Data-Dictionary.md                               # Field-level definitions (6 tables)
├── README.md
└── LICENSE                                          # MIT License
```

**Note:** Two CSV files (`avg revenue per day(top 100).csv` and `monthly seasonality by month.csv`) are stored in `sql-queries/` rather than `sql-query-answers/`; this reflects the repository's existing structure and is preserved as-is.

## Reproducibility

**Requirements:** PostgreSQL with access to load the 5 source CSV datasets; Tableau (optional, for the dashboard workbook).

**To inspect the SQL analysis:**
1. Open each `sql-queries/*.sql` file alongside its matching `sql-query-answers/*.csv` to see the query definition and its result.
2. Review `creation of the seller delivery base.sql` and `creation of the seller performance base.sql` to understand the derived table structures.
3. Open `dashboard/dashboard information.twb` in Tableau to explore the interactive dashboard.

**To reproduce query results:** Load the 5 source CSVs into PostgreSQL, execute the base-table creation scripts, then run the analytical queries and compare against the corresponding CSV exports.

## License

The code and documentation in this repository are released under the [MIT License](LICENSE). The Olist dataset is a third-party dataset (Kaggle); its original terms continue to apply and are not altered by this license.