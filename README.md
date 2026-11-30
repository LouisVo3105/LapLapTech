# LapLapTech Analysis: Turning Visitor Clicks into Content and Product-Update Priorities

LapLapTech is a technology comparison website where visitors browse laptops, check specifications, and compare models side by side. Using real website activity and product data, this project separates casual browsing from active comparison and ranks which laptops need specification updates first. Out of 775K recorded website events, only 12.23% of visits reached the comparison tool, while over 71% of visits came from mobile phones.

## TL;DR

- **Problem:** The website owner and editorial team need to know which laptops attract the most attention, where visitors drop off before comparing products, and which incomplete product pages should be updated first.
- **Key findings:**
  - **Low comparison conversion on mobile:** Across 775K events and 108K product-detail views, only 12.23% of visits used the comparison feature, even though mobile phones (iOS 36.84% and Android 34.7%) accounted for 71.54% of all visits.
  - **Popular laptops lack complete details:** `Lenovo IdeaPad Slim 5 14Q8X9 X1P-42-100` (interest score 0.97 out of 1.00) and `Lenovo IdeaPad Slim 5 OLED` (interest score 0.99) each have only 67% of their product details filled in, placing them at the top of the update queue.
  - **One model is growing against a market dip:** In September 2026 (150 active products, ~2K page views), most top laptops saw fewer views than the month before, while `Asus Zenbook A16` grew to 97 views (+11.49% month-over-month) and 12 comparisons (+33.33% month-over-month).
- **Recommendation:** Simplify the comparison button on mobile screens, fill in the missing details for the top `Update Now` Lenovo models first, and produce a review video for the fast-growing `Asus Zenbook A16`.
- **My role:** Solo analyst and data engineer — built the automated data collection, cleaning, business metrics, and Power BI report from end to end.
- **Stack:** ClickHouse, Python, Google BigQuery, dbt Core, GitHub Actions, Power BI.

## Business context

This analysis serves the LapLapTech website owner, editorial team, tech reviewers, and marketing partners. Because the catalog has 150 active products—too small to represent the entire laptop market—the goal is not to advise laptop manufacturers. Instead, the project helps the website team answer three practical questions:

1. Which products attract sustained visitor attention versus one-time curiosity?
2. Why do most visitors stop at reading a single product page instead of comparing models?
3. Which product pages have missing specifications and should be updated first?

This is an independent portfolio project built on real operational data from the LapLapTech website, shared with the Xóm Data community for learning and practice.

## Data

| Item | Detail |
|---|---|
| Source | Real operational database from the LapLapTech website, contributed by [Nguyễn Ngọc Duy Luân](https://www.facebook.com/duyluannice) to the [Xóm Data community](https://www.facebook.com/groups/xomdata) |
| Size | 775K website events (`1/15/2025` to `9/22/2026`), 150 active catalog products in September 2026, plus benchmark test results |
| Key fields | Visit identifiers, server timestamps, page names, product IDs, visitor operating systems, product specifications, and measured battery/speed scores |
| Cleaning | Used server-received timestamps instead of device clocks (which contained errors), extracted product IDs and operating systems from nested event records, and counted repeated comparisons of the same laptop within one visit only once |

## Approach (in plain English)

I collected raw website activity and product specification tables into a central cloud database and standardized the timestamps and product names. I then separated casual product-page views from active product comparisons so that a visitor clicking "compare" multiple times in one visit is not double-counted. Finally, I combined each product's recent popularity, month-over-month view growth, and share of missing specifications into a single priority score from 0 to 1.

<details>
<summary>Technical details (click to expand)</summary>

### Architecture

```mermaid
flowchart LR
  A[ClickHouse Source] --> B[Python Ingestion]
  B --> C[BigQuery Raw]
  C --> D[dbt Bronze Views]
  D --> E[dbt Silver Views]
  E --> F[dbt Gold Tables]
  F --> G[Power BI Report]
```

- **Ingestion (`Ingestion/clickhouse_to_bigquery.py`):** Full-refreshes 5 reference and product tables (`brand`, `cpu_model`, `gpu_model`, `laptop_model`, `laptop_benchmark_result`) and incrementally appends `user_event_tracking` using `event_received_on_server_timestamp` as the watermark.
- **Orchestration (`.github/workflows/sync_data.yml`):** GitHub Actions runs the sync daily at 17:00 UTC.
- **Bronze layer (6 views):** Mirrors the raw BigQuery tables with minimal changes.
- **Silver layer (11 views):** Normalizes Unix timestamps (`Asia/Ho_Chi_Minh`), parses JSON fields (`event_data`, `device`) for `page_name`, `device_id`, `sort_by`, and OS, and standardizes session and funnel flags.
- **Gold layer (11 tables):** Exposes reporting marts for daily KPIs, reach-based funnels (overall and by Mobile/Desktop/Other), product traffic, monthly interest scores, comparison segment pairs, sort criteria, and data-update priority.
- **Priority formula (`mart_product_data_quality_priority.sql`):**
  $$\text{Priority Score} = 0.45 \times \text{interest\_score} + 0.20 \times \text{trend\_score} + 0.35 \times (1 - \text{completeness\_score})$$
  Completeness is a flat share across 15 genuine specification and content fields (excluding IDs, audit fields, and optional notes).

</details>

## Key insights

### 1. Mobile visitors dominate traffic, yet rarely reach product comparison
- **Finding:** Across 775K events and 108K product-detail views, only **12.23%** of visits included a comparison action. Mobile operating systems made up **71.54%** of all visits (**36.84%** iOS and **34.7%** Android), compared to **26.07%** on desktop (**21.65%** Windows and **4.42%** Mac OS). When comparing phone visits to computer visits, mobile visits dropped from ~30K product-detail views to ~4K comparison selections.
- **Recommendation:** Redesign the comparison flow for phone screens—such as making the "Add to Compare" button sticky at the bottom of mobile product pages—and test whether easier access lifts comparison usage.
- **Expected impact:** *(Estimated, not yet tested)* Higher comparison engagement from existing mobile traffic without spending more on visitor acquisition.

### 2. Top-interest laptops are missing about a third of their details
- **Finding:** `Lenovo IdeaPad Slim 5 14Q8X9 X1P-42-100` (interest score **0.97**, priority score **0.70**) and `Lenovo IdeaPad Slim 5 OLED` (interest score **0.99**, priority score **0.65**) both sit at **0.67** completeness—meaning one-third of their 15 tracked specification and content fields are empty. Both are flagged `Update Now`.
- **Recommendation:** Assign the editorial team to complete the missing specification fields for `Update Now` products before updating low-traffic models.
- **Expected impact:** *(Estimated, not yet tested)* Better comparison tables for the most-visited laptops and less wasted effort on rarely viewed pages.

### 3. `Asus Zenbook A16` is growing while most top models decline
- **Finding:** In September 2026 (150 active products, ~2K total page views), almost every top laptop saw sharp month-over-month drops in views (for example, `Lenovo Slim 7` fell **-65.53%** and `Asus Vivobook S14 S3407AA` fell **-56.98%**). `Asus Zenbook A16` went the other way, leading with **97** views (**+11.49%**) and **12** comparisons (**+33.33%**), and is only missing a review video (`0.93` completeness).
- **Recommendation:** Produce and link the missing review video for `Asus Zenbook A16`, and check past marketing or launch logs to see whether the broader September drop reflects a prior campaign ending.
- **Expected impact:** *(Estimated, not yet tested)* Capturing rising reader demand for `Asus Zenbook A16` while avoiding misreading a post-campaign dip as lost interest.

## Dashboard / Results

### Overview
![Overview dashboard](docs/assets/OverView.png)
*Most visits end after viewing a single product page on a mobile phone (71.54% mobile OS, 12.23% comparison rate), while two high-interest Lenovo laptops top the `Update Now` queue.*

### Product Interest
![Product Interest dashboard](docs/assets/Product-Interest.png)
*In September 2026, `Asus Zenbook A16` is the only top-viewed laptop growing in both views (+11.49%) and comparisons (+33.33%), while mobile traffic drops off sharply at the comparison step.*

### Product Detail
![Product Detail dashboard](docs/assets/Product-Detail.png)
*Drilling into `Asus Zenbook A16` shows an early traffic spike followed by a steady tail, and flags `Review video` as its only missing field.*

<details>
<summary>Repository structure and how to run (click to expand)</summary>

## Repository structure

```text
LapLapTech/
├── .github/
│   └── workflows/
│       └── sync_data.yml                 # Daily ClickHouse-to-BigQuery sync workflow
├── Ingestion/
│   └── clickhouse_to_bigquery.py         # Full-refresh and incremental ingestion script
├── dbt/
│   ├── analysis/
│   │   └── Dashboard.pbix                # Power BI report
│   ├── models/
│   │   ├── sources.yml                   # BigQuery raw source definitions
│   │   ├── bronze/                       # 6 raw-mirroring views
│   │   ├── silver/                       # 11 cleaned and standardized views
│   │   └── gold/                         # 11 reporting tables + schema tests
│   ├── tests/
│   ├── dbt_project.yml
│   └── profiles.yml
├── docs/
│   └── assets/
│       ├── OverView.png
│       ├── Product-Interest.png
│       └── Product-Detail.png
├── context.md                            # Business context and analytical backlog
├── requirements.txt                      # Python and dbt dependencies
└── README.md
```

## How to run

1. **Clone the repository and install dependencies:**

```bash
git clone https://github.com/LouisVo3105/LapLapTech.git
cd LapLapTech
pip install -r requirements.txt
```

2. **Set environment variables** for ClickHouse and BigQuery (`CLICKHOUSE_HOST`, `CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD`, `GCP_PROJECT_ID`, `GCP_SERVICE_ACCOUNT_JSON`, and optionally `BIGQUERY_RAW_DATASET`, `BIGQUERY_DBT_DATASET`, `BIGQUERY_LOCATION`).

3. **Run the ingestion script and dbt models:**

```bash
python Ingestion/clickhouse_to_bigquery.py
cd dbt
dbt build
```

4. **Open the report:** Open `dbt/analysis/Dashboard.pbix` in Power BI Desktop and connect it to your BigQuery Gold dataset.

</details>

## Limitations and next steps

- **Small catalog:** With 150 active products (including a few non-laptop `Mobile Device` entries), the dataset reflects this website's audience, not the entire electronics market.
- **Attention is not purchase intent:** Page views and comparisons show what visitors are curious about, not what they actually buy.
- **Reach-based funnel:** Each funnel step counts visits that touched that action at least once, regardless of order—which is why "Select Device for Comparison" (6K) is higher than "Add to Comparison" (4K).
- **Heuristic priority weights:** The 45% / 20% / 35% weights in the update-priority score are a starting rule of thumb and should be tuned with editorial feedback.
- **No content inventory:** Without a table of existing articles and videos, this project identifies product-data gaps rather than proving missing editorial coverage.
- **Next steps:** Add a content-inventory table to measure true content gaps, run a mobile UX test on the comparison button, and validate the September traffic drop against past campaign dates.

## Glossary

| Term | Meaning |
|---|---|
| Session | A single visit to the website by one user, grouping all their clicks and page views together. |
| Product-detail view | Opening a specific laptop's information page (`DeviceDetail`). |
| Comparison-session rate | The percentage of all website visits in which the visitor used the product comparison feature at least once. |
| Reach-based funnel | A step-by-step view of user actions where each bar counts visits that reached that action at least once, even if steps happened out of order. |
| Completeness score | The share of 15 tracked specification and content fields (from 0.00 to 1.00) that are filled in for a product. |
| Data-update priority score | A score from 0.00 to 1.00 combining how popular a product is, whether its views are growing, and how much information is missing. |
| Month-over-month (MoM) | The percentage change between the current month and the previous month. |

## Contact

- **GitHub:** [LouisVo3105](https://github.com/LouisVo3105/LapLapTech)
<!-- TODO: Add LinkedIn and email address -->
