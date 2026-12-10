# Olist Brazilian E-commerce Analysis

![Excel](https://img.shields.io/badge/Excel-Power%20Query-217346?style=flat&logo=microsoftexcel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CTEs%20%26%20Window%20Functions-CC2927?style=flat&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20Dashboard-F2C811?style=flat&logo=powerbi&logoColor=black)
![Data Source](https://img.shields.io/badge/Data-Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)

An end-to-end analysis of about two years of orders from Olist, a Brazilian online marketplace (September 2016 to October 2018). The project cleans eight raw CSV files in Excel Power Query, models them in MySQL, answers business questions with SQL, and presents the results in a four-page Power BI dashboard.

The main finding: Olist grew quickly, but 97% of customers bought only once, and late deliveries in the north and northeast were pulling review scores down.

## At a glance

| Metric | Value |
|---|---|
| Delivered orders analyzed | 96,478 |
| Revenue (delivered orders) | 15.42M BRL |
| Revenue and order growth, Jan to Oct 2018 vs Jan to Oct 2017 | about +72% |
| Customers who never bought again | 96.88% (repeat purchase rate 3.12%) |
| National late delivery rate | 8.11% |
| Worst state for late delivery | Alagoas, about 24% |
| Share of revenue from Sao Paulo state | about 37% |

## Dashboard preview

### Executive Overview
![Executive Overview](screenshots/Executive%20Overview.png)

### Revenue & Product Performance
![Revenue & Product Performance](screenshots/Revenue%20%26%20Product%20Performance.png)

### Customer Behavior
![Customer Behavior](screenshots/Customer%20Behavior.png)

### Delivery & Operations
![Delivery & Operations](screenshots/Delivery%20%26%20Operations.png)

## Business scenario

Olist connects small and medium sellers with customers in all 27 Brazilian states. Going into late 2018, leadership saw order volume rising but worried about slowing growth, late deliveries in some regions, very few repeat customers, and uneven satisfaction across product categories.

I took the role of a data analyst on the BI team. The task was to analyze the transaction history and recommend priorities for the 2019 growth strategy. The full brief is in `docs/business_problem.docx`.

## Key findings

| Area | Finding |
|---|---|
| Revenue and growth | Revenue and order volume both grew about 72% in Jan to Oct 2018 compared with the same months of 2017. Sao Paulo state alone accounts for about 37% of revenue. |
| Products | Health and beauty is the top category by revenue (about 1.42M BRL) without being the top category by order count. Bed, bath and table has the most orders (9,272) but the lowest average review score (4.00) among the five largest categories. |
| Retention | Only 2,997 of 96,096 customers placed a second order. At a 3.12% repeat rate, Olist depends almost entirely on acquiring new customers. |
| Delivery | Average delivery takes about 12.5 days, and 8.11% of orders arrive after the estimated date. Alagoas, Maranhao, Piaui, Ceara and Sergipe all have late rates of 15% or more. |
| Satisfaction | States with higher late-delivery rates have lower average review scores, so logistics performance shows up directly in customer ratings. |

## Recommendations

1. **Retention.** Send a re-engagement offer (for example, a discount on a second purchase) shortly after a first order. Even a small rise in the repeat rate adds revenue without extra acquisition cost.
2. **Regional logistics.** Review carrier performance and delivery promises in Alagoas, Maranhao and Piaui, where late rates are highest.
3. **Category quality.** Audit sellers and fulfillment in bed, bath and table. High volume combined with the lowest rating is where dissatisfaction spreads fastest.
4. **Revenue concentration.** Recruit sellers and run buyer promotions in Minas Gerais, Rio de Janeiro and Rio Grande do Sul to reduce reliance on Sao Paulo.

The longer write-up is in `docs/insights_and_recommendations.docx`.

## Project workflow

```
Raw CSVs (Kaggle)  ->  Excel Power Query  ->  MySQL  ->  SQL analysis  ->  Power BI (DAX)  ->  Insights report
   8 tables             clean + reshape      schema,      KPIs, CTEs,      4-page dashboard
                                             keys,        window           with slicers
                                             indexes      functions
```

1. Downloaded the Olist dataset from Kaggle (8 CSV files, about 100K orders).
2. Cleaned the tables in Excel Power Query (details below).
3. Designed a relational schema in MySQL with primary keys, composite keys and indexes, and loaded the data with `LOAD DATA LOCAL INFILE`.
4. Wrote SQL queries for revenue trends, category performance, delivery performance and customer retention.
5. Connected Power BI to MySQL through ODBC, built a data model with a custom date table, and wrote 20+ DAX measures.
6. Built a four-page dashboard and summarized the findings in a business-facing report.

## Data cleaning and preparation

Raw files are in `data/raw/`. The cleaned versions are in `data/cleaned/`. Row counts are the same before and after for every table, so no records were dropped.

| Step | Tables affected | Before | After |
|---|---|---|---|
| Renamed columns | customers, sellers, products | `customer_zip_code_prefix`, `product_name_lenght` | `customer_zip_code`, `product_name_length` (fixes the spelling typo in the source) |
| Set data types | orders, order_items, order_payments | Text dates, prices like `58.90` | Date/time columns, decimal columns (`58.9`) |
| Replaced empty dates | orders | Blank cell | Placeholder date `1900-01-00 00:00:00` in `order_approved_at`, `order_delivered_carrier_date` and `order_delivered_customer_date` |
| Standardized CSV export | all | Quoted fields | Unquoted fields, UTF-8 with BOM |
| Left unchanged | products, reviews, translation | Missing categories, empty review text | Kept as-is, because missing categories and empty comments are real information |

Checks run on the raw data showed no duplicate rows, no stray whitespace, and consistent lowercase city names, so no further text cleanup was needed.

### Known limitations

These are documented so anyone reusing the data knows what to watch for.

- **Placeholder dates.** About 4,900 blank order dates (160 approval, 1,783 carrier, 2,965 customer delivery) became `1900-01-00`, not NULL. Almost all belong to orders that were never delivered and are filtered out by `order_status = 'delivered'`. Only 24 delivered orders are affected (14 approval, 2 carrier, 8 customer delivery), which does not change the reported rates. A cleaner approach is to load them as NULL.
- **Timestamp precision.** Seconds were truncated to zero in the cleaned timestamps (for example `10:56:33` became `10:56:00`). Delivery-day calculations are in whole days, so results are barely affected.
- **Zip codes.** Leading zeros were lost (`09790` became `9790`) because zip codes were stored as numbers. They should be stored as text if joined to external geographic data.
- **Text encoding.** Accented characters in review comments and in three seller city names show as garbled text (for example `Ã³` for `ó`). The reviews' text columns are not used in the analysis, and the affected seller cities are a handful of rows.
- **Reviews.** The reviews table contains 814 repeated `review_id` values, which conflicts with the primary key in the schema. The score analysis uses one review per order.
- **Category translation.** Two Portuguese category names (`pc_gamer` and `portateis_cozinha_e_preparadores_de_alimentos`) have no English translation in the source file.
- **Geolocation.** The raw geolocation table (about 1M rows) was not used. State-level maps rely on the state codes in the customers and sellers tables.

## SQL analysis highlights

Queries are in `sql/analysis.sql`, grouped into four sections.

| Analysis | Techniques |
|---|---|
| Monthly revenue and orders | `DATE_FORMAT`, `SUM`, `GROUP BY` |
| Month-over-month growth | CTE, `LAG` |
| Top categories by revenue | Joins, `DENSE_RANK` |
| Late delivery flag and rate | `CASE WHEN`, `DATEDIFF` |
| Late delivery rate and review score by state | Joins, `AVG`, `GROUP BY` |
| Repeat purchase rate | CTE, `COUNT DISTINCT`, `HAVING` |
| Retention and churn classification | CTE, conditional aggregation |

## DAX measures

Built in Power BI and stored in the `.pbix` file:

- Revenue: Total Revenue, Total Orders, AOV, Revenue Per Customer, Category Revenue Share
- Delivery: Avg Delivery Days, Late Delivery Rate, On-Time Delivery Rate
- Customers: Repeat Customers, Repeat Purchase Rate, Churn Rate, Customer Lifetime Value, Cancellation Rate
- Growth: MoM Revenue Growth, YoY Revenue Growth

## Dashboard pages

1. **Executive Overview.** KPI cards with prior-year comparison, monthly revenue and order trends, top states, revenue map, year slicer.
2. **Revenue & Product Performance.** Top 10 categories and seller cities, plus a category matrix with conditional formatting for revenue, review score, delivery days and late rate.
3. **Customer Behavior.** Churn, repeat customers, repeat purchase rate and cancellation cards, a churned vs returning donut chart, review score distribution, and delivery days vs review score by state.
4. **Delivery & Operations.** Delivery time and on-time rate, late rate by state, delivery time trend, and a map of average delivery days.

## Repository structure

```text
brazilian-ecommerce-analysis/
├── README.md
├── dashboard/
│   └── olist_dashboard.pbix
├── data/
│   ├── raw/                         # Original Kaggle CSV files
│   └── cleaned/                     # Cleaned CSV files used by MySQL
├── docs/
│   ├── business_problem.docx
│   └── insights_and_recommendations.docx
├── screenshots/                     # Dashboard screenshots
└── sql/
    ├── schema.sql                   # Tables, keys, indexes, data loading
    └── analysis.sql                 # Business analysis queries
```

## How to run it

1. **Dashboard only.** Install the free [Power BI Desktop](https://powerbi.microsoft.com/desktop/) and open `dashboard/olist_dashboard.pbix`. The screenshots in `screenshots/` show every page.
2. **Rebuild the database.** In MySQL Workbench, open `sql/schema.sql`. Update each `LOAD DATA LOCAL INFILE` path to the absolute path of the corresponding CSV file inside `data/cleaned/` on your machine (use forward slashes in Windows paths, for example `C:/Users/YourName/.../data/cleaned/orders.csv`). Run `schema.sql` first, then run `sql/analysis.sql`.
3. **Inspect the data.** The CSV files open in any spreadsheet tool. Use UTF-8 encoding when importing.

## Skills demonstrated

Data cleaning and validation, relational modeling, SQL (joins, CTEs, window functions, aggregations), KPI design, DAX, Power BI dashboard design, and turning analysis into business recommendations.

## About

**Aniket Kumar**

[GitHub](https://github.com/aniket12july) · [LinkedIn](https://www.linkedin.com/in/aniketkumar12) · aniket12july@gmail.com

Data source: [Olist Brazilian E-commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle.
