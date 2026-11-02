# LaplapTech Analytics Pipeline
> An end-to-end analytics pipeline that moves real-world product and clickstream data from ClickHouse to BigQuery, transforms it with dbt, and serves analytics-ready marts to business insights.

LaplapTech is a technology product comparison website. This project studies how visitors browse, evaluate, and compare laptops, then converts those behaviors into recommendations for technology reviewers, content teams, and marketing agencies.

The goal is not simply to demonstrate that the pipeline runs. I use the project to document how an analyst moves from an ambiguous question, through ad hoc exploration and grain definition, into tested dbt models and a report that can support a decision. Both the useful conclusions and the limitations are part of the portfolio.

## Report preview

The report is built directly on the Gold marts described below — three pages: an overview landing page, a product-interest explorer, and a per-product drillthrough detail page. Each finding below is tied to a specific question from the [ad hoc analysis backlog](context.md#7-ad-hoc-analysis-backlog) in `context.md`, not a free-floating observation. Numbers are a snapshot from one time window, not a validated trend.

### Overview

![Overview page](docs/assets/OverView.png)
- **Q6 — funnel conversion and drop-off:** 715K events and 108K product-detail views in this window, with only a 12.23% comparison-session rate — most visits stop at browsing rather than reaching the comparison tool.
- **Q6 — funnel methodology check:** the funnel is reach-based, not strictly sequential, and the data confirms it directly: "Select device for comparison" (6K) has *higher* reach than "Add to comparison" (4K) in the same window. Each bar should be read as "sessions that touched this step at least once," not as a strict pipeline.
- **Q7 — OS distribution:** visitor OS skews heavily mobile — iOS (36.84%) and Android (34.7%) together account for 71.54% of sessions, versus Windows (21.65%) and macOS (4.42%). For a laptop-comparison site, that is a signal worth testing against content and UX decisions that currently assume a desktop-first visitor.
- **Q13 — high interest + incomplete specs:** `Lenovo IdeaPad Slim 5 14Q8X9 X1P-42-100` currently leads the content/data-update priority queue (interest 0.97, completeness 0.67 → priority score 0.70).

### Product Interest

![Product Interest page](docs/assets/Product-Interest.png)

- **Q8/Q9 — most-viewed and most-compared products:** he catalog contains 150 products in September 2026, with 57 classified as High Interest and approximately 2K total page views. `Asus Zenbook A16` leads in views (97).
- **Q14 — is the catalog keeping pace with attention:** Most products show negative month-over-month changes in views and comparisons, potentially indicating an unusually high traffic level in the previous period driven by a marketing campaign, promotion, or product launch rather than a genuine decline in customer demand. However, `Asus Zenbook A16` bucks this trend, recording 97 views (+11.49%) and 12 comparisons (+33.33%). Its positive performance suggests sustained or growing customer interest, making it a product worth monitoring and investigating for factors contributing to its stronger engagement. The broader traffic decline should be validated against historical trends and marketing campaign data.
- **Scope note, not an ad hoc question:** the active catalog is not laptops-only — a small number of non-laptop devices (e.g. a phone) are present and classified under `Mobile Device`. Worth remembering when reading "product catalog" elsewhere in this project.
### Product Detail

![Product Detail page](docs/assets/Product-Detail.png)

- **Q13 — same question, single-product view:** drillthrough from either page above lands here filtered to one product, showing its own interest score, view/comparison growth, and missing specification fields instead of a catalog-wide average.
- **Q14 — trend shape, not just a growth percentage:** the monthly page-view trend can show an early sharp spike followed by a long noisy tail — a very different shape than the growth-rate percentage alone would suggest, and it invites a "what happened around that spike" follow-up rather than a conclusion.

# Dataset provenance and attribution

The dataset was contributed by [**Nguyễn Ngọc Duy Luân (Duy Luân Dễ Thương)**](https://www.facebook.com/duyluannice). It was shared with the [**Xóm Data** community](https://www.facebook.com/groups/xomdata) as a practical learning dataset from the LaplapTech website project.

According to the original community introduction, the data comes from an operational ClickHouse database hosted in the contributor's own data center. It was shared so learners could practice with realistic relational and clickstream data rather than relying only on fully cleaned demonstration datasets such as Superstore or Titanic.

### Architectural components

| Layer | Technology | Responsibility |
|---|---|---|
| Source | ClickHouse | Stores operational product, benchmark, and clickstream data |
| Ingestion | Python, Pandas, PyArrow | Extracts ClickHouse data and loads it into BigQuery |
| Cloud warehouse | BigQuery | Stores raw data and dbt-built analytical relations |
| Transformation | dbt Core | Applies Bronze, Silver, and Gold modeling logic |
| Orchestration | GitHub Actions | Runs scheduled ingestion and optionally executes `dbt build` |
| Serving | Power BI / Looker Studio | Presents analysis from stable Gold marts |

## Technology stack

- **Source database:** ClickHouse
- **Cloud warehouse:** Google BigQuery
- **Ingestion:** Python, Pandas, PyArrow, `clickhouse-connect`
- **Transformation:** dbt Core and dbt BigQuery
- **Orchestration:** GitHub Actions
- **Visualization:** Power BI
- **Version control:** Git and GitHub

## Source data model

The ingestion job synchronizes six source tables:

```text
brand
cpu_model
gpu_model
laptop_benchmark_result
laptop_model
user_event_tracking
```

Product and reference tables use full refresh. `user_event_tracking` currently uses a timestamp watermark and append-based incremental loading.
### `user_event_tracking` - clickstream data

The largest and most behaviorally rich table records actions such as page views, searches, clicks, comparison events, and chart sorting. The `event_data` and `device` columns contain JSON payloads, creating realistic parsing, validation, and schema-evolution challenges.

Examples of extracted attributes include:

```text
device_id
page_name
search keyword
operating system
comparison device IDs
comparison sort criterion
sort direction
```

### `laptop_model` - product master data

This table describes each laptop and connects it to brand, CPU, and GPU entities. Available attributes include battery capacity, laptop and charger weight, screen size and dimensions, screen PPI, TDP values, product-segment flags, and product-image metadata.

### `laptop_benchmark_result` - measured performance data

This table contains practical test results collected for laptop models and joins back through `laptop_model_id`. Depending on the record, fields include office and gaming battery duration, plugged-in and battery Geekbench 6 results, notes, and review-video information.

This creates an analytical bridge between:

```text
observed user interest
<-> product specifications
<-> measured performance
```

### `brand`, `cpu_model`, and `gpu_model` - normalized dimensions

These tables separate descriptive entities from the laptop master table. They provide realistic practice for multi-table joins and can support a star-like analytical model in the warehouse or BI semantic layer.

## dbt model layers

### Bronze

Six views preserve the BigQuery raw tables with minimal transformation.

### Silver

Eleven views standardize product entities, Boolean fields, timestamps, event attributes, and conformed behavioral facts. Server-received time is used as the canonical analytics timestamp because client-local timestamps were found to contain large anomalies.

| Model | Grain | Purpose |
|---|---|---|
| `silver_user_event_tracking` | One row per event | Standardized timestamps plus parsed `page_name`, `device_id`, and `behavior_group` |
| `silver_device_traffic_event` | One row per valid DeviceDetail event | Product-detail traffic events |
| `silver_session_activity` | One row per session | Session activity and behavioral flags |
| `silver_session_funnel` | One row per DeviceDetail session | Reach flag per funnel step (not strictly ordered) |
| `silver_comparison_session_device` | One row per session and device | Distinct devices involved in comparison sessions |
| `silver_comparison_sort_event` | One row per sort event | Exact `device_ids`, `sort_by`, and `sort_direction` |
| Plus five dimension and benchmark views | Source entity | Brand, CPU, GPU, laptop master, and benchmark results |

Logic that is used by only one reporting mart is inlined directly into that mart as a CTE, so the project keeps a clean Bronze -> Silver -> Gold structure without a separate intermediate layer.

### Gold

| Model | Grain | Analytics use |
|---|---|---|
| `mart_daily_site_kpis` | One row per date | Website traffic, user, session, discovery, and comparison KPIs |
| `mart_behavior_funnel_daily` | One row per date and funnel step | Funnel conversion and drop-off |
| `mart_behavior_funnel_by_platform` | One row per date, device category, and funnel step | Funnel conversion and drop-off split by Mobile/Desktop/Other |
| `mart_device_traffic` | One row per date and product | Product-detail views and viewing sessions |
| `mart_compared_devices_daily` | One row per date and product | Daily comparison interest |
| `mart_most_compared_devices` | One row per product | All-time comparison ranking derived from the daily mart |
| `mart_product_interest` | One row per month and product | View/comparison interest score and segment |
| `mart_comparison_segment_pairs` | One row per segment pair | Product segments commonly considered in the same session |
| `mart_comparison_sort_criteria` | One row per segment pair, criterion, and direction | Specifications actively used to sort comparison tables |
| `mart_product_data_quality_priority` | One row per active product | Product-data update priority |
| `mart_user_os` | One row per session and OS | Operating-system distribution for sessions |

## Core analytical definitions

### General product interest

A valid event whose JSON payload has `page_name = 'DeviceDetail'` and a valid `device_id`.

### Comparison interest

A product appearing in comparison-related events within a session. Duplicate product IDs inside the same session are counted once.

### Exact comparison sorting context

The `comparison_chart_sort_selection` payload contains:

```json
{
  "device_ids": ["27", "44", "24"],
  "sort_by": "office_battery_life",
  "sort_direction": "asc"
}
```

This payload makes it possible to associate a sorting criterion with the exact products present in that comparison, rather than inferring them from every event in the session.

### Product-data update priority

The current scoring version combines:

```text
product interest
+ recent interest trend
+ overall spec/content completeness
```

Completeness is a single flat score across every genuine spec/content field (15 fields) — an earlier version ranked fields into critical/important/optional tiers, but that ranking had no defensible basis, so it was deliberately cut in favor of a simpler, more honest measure (see `DEVLOG.md`, 2026-08-26). The weighting is a first-pass heuristic by design: it favors a defensible, explainable starting point over a statistically tuned one, and gets recalibrated as real usage data accumulates.

## Repository structure

```text
laplaptech-analysis/
├── .github/
│   └── workflows/
├── README.md
├── QUICKSTART.md
├── context.md
├── DEVLOG.md
├── requirements.txt
├── docs/
│   └── assets/
│       ├── laplaptech-architecture.png
│       ├── laplaptech-architecture.excalidraw
│       ├── report-overview.png
│       ├── report-product-interest.png
│       └── report-product-detail.png
├── ingestion/
│   └── clickhouse_to_bigquery.py
└── dbt/
    ├── README.md
    ├── dbt_project.yml
    ├── profiles.yml
    ├── models/
    │   ├── sources.yml
    │   ├── model_tests.yml
    │   ├── bronze/
    │   ├── silver/
    │   └── gold/
    ├── analyses/
    ├── macros/
    ├── seeds/
    ├── snapshots/
    └── tests/
```