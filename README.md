# Retail Sales & Operations Analytics — Power BI Dashboard

An end-to-end Power BI project that transforms a deliberately messy, unstructured retail dataset into a clean, industry-standard star schema — then builds a 5-page executive dashboard on top of it.

This project follows the same workflow used in real BI projects at companies: explore → model → validate → secure → report. It's not just charts on top of raw tables — most of the effort went into building a trustworthy data model *before* a single visual was created.

---

## 🎯 Project Overview

**Goal:** Take a chaotic, denormalized retail dataset (23+ raw tables with duplicate records, inconsistent naming, and no clear relationships) and turn it into a production-quality Power BI semantic model with row-level security and a multi-page analytical dashboard.

**Domain:** B2B Retail / Sales operations

---

## 🧱 Data Model

![Star Schema Data Model](screenshots/model.png)

Built a full **star schema** (technically a galaxy schema, since multiple fact tables share dimensions) using Power Query, following consistent naming standards (`snake_case`, `dim_` / `fact_` prefixes, `_key` suffix for surrogate keys).

### Dimensions
- `dim_customer` — consolidated from 6 raw tables (customer master, contacts, addresses, cities, regions, user details)
- `dim_product` — products + subcategories, with a manufactured surrogate key
- `dim_geo` — shipping/billing city & region, used as a role-playing dimension
- `dim_campaign` — marketing campaign context
- `dim_order_flags` — a junk dimension consolidating order channel, status, and priority
- `dim_date` — auto-generated with `CALENDARAUTO()`, extended with year/month attributes

### Fact Tables
| Fact Table | Type | Grain |
|---|---|---|
| `fact_sales` | Transactional | One row per order line item |
| `fact_inventory` | Transactional | Product × month stock snapshot |
| `fact_campaign_spent` | Transactional | Campaign × day spend/clicks/impressions |
| `fact_promotion_coverage` | **Factless fact** | Campaign–product coverage mapping |
| `fact_order_process` | **Accumulating snapshot** | One row per order, tracking order → ship → deliver → invoice → pay milestones |
| `fact_sales_target` | Transactional | Month-level revenue targets |

### Key Modeling Decisions
- Resolved a classic **header/detail** transactional pattern by building the core fact table from the *detail* grain (order line items), not the header
- Built an **accumulating snapshot fact** to track multi-stage order fulfillment in a single row — enabling stage-duration analysis
- Deliberately **never connected fact tables directly** — all cross-fact analysis flows through shared dimensions (`dim_customer`, `dim_product`, `dim_date`)
- Removed unnecessary columns (hash keys, source IDs, long text fields) to protect performance and reduce confusion
- Validated every merge against protected control totals to catch silent data breakage (e.g., caught and fixed a duplicate-product data quality issue that was fanning out fact table rows)

---

## 🔒 Row-Level Security (RLS)

Implemented a **regional access role** so each business user only sees data for their assigned region:
```dax
[region] = LOOKUPVALUE(security[region], security[user_email], USERPRINCIPALNAME())
```
Security filters propagate from `dim_customer` → `fact_sales` and `fact_order_process`, validated using Power BI Desktop's "View As Role" feature.

---

## 📊 Dashboard Pages

### 1. Executive Overview
![Executive Overview](screenshots/page1.png)
YoY growth, target attainment, regional performance, top products/customers.

### 2. Sales Deep Dive
![Sales Deep Dive](screenshots/page2.png)
Category & channel breakdown, average order value trend, discount tracking.

### 3. Customer Deep Dive
![Customer Deep Dive](screenshots/page3.png)
Segment performance, customer revenue concentration analysis.

### 4. Operations / Order Fulfillment
![Operations](screenshots/page4.png)
Built on the accumulating snapshot fact; identifies the dominant bottleneck in the order-to-cash cycle.

### 5. Marketing
![Marketing](screenshots/page5.png)
Campaign spend by channel, CTR, budget utilization, and product-promotion coverage gaps.

---

## 🔍 Key Business Insights

- **Revenue concentration risk:** ~59% of total revenue comes from just 10 of ~28 customers
- **Fulfillment bottleneck:** Invoice-to-payment takes ~22 days on average — nearly 4x longer than order-to-ship, ship-to-deliver, and deliver-to-invoice combined
- **Unpromoted revenue:** Several products generate meaningful sales with zero marketing campaign support

---

## 🛠️ Tools & Techniques Used
- Power BI Desktop (Power Query, Data Modeling, DAX)
- Star schema design, junk dimensions, role-playing dimensions, factless facts, accumulating snapshot facts
- Row-Level Security (RLS)
- DAX: `CALCULATE`, `RANKX`, `TOPN`, `AVERAGEX`, `SAMEPERIODLASTYEAR`, `DATEDIFF`

---

## 📁 Repository Contents

​```
project_01.pbix          # Full Power BI file (data model + report)
dataset.xlsx             # Source dataset used for the model
screenshots/              # Page-by-page dashboard images
  datamodel.png
  page1_overview.png
  page2_sales.png
  page3_customers.png
  page4_operations.png
  page5_marketing.png
README.md                 # This file
​```             


## 📌 Notes
- This project uses a synthetic/practice dataset designed to simulate real-world data quality issues (duplicate records, inconsistent formats, mixed grains)
- A public demo version (RLS removed) is available here: **https://app.powerbi.com/groups/me/reports/2f8bdfd4-42e3-4e12-be76-858c3d90e075/6a40b2b8bb0946248132?experience=power-bi**

---

## 📬 Contact
Aditya Chaudhary — [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7482467628783935488/) · [GitHub](https://github.com/adityachaudhary0)
