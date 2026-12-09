# 📉 Ample Merchant Churn Prediction

![Python](https://shields.io)
![Domain](https://shields.io)
![Task](https://shields.io)

## 1. 📌 Project Overview
This project builds a Machine Learning pipeline to predict the probability of paid merchants churning (canceling their subscription) in the upcoming month on **Ample**, a Shopify application. Rather than standard binary classification, the model focuses on **risk ranking** to help the Customer Success (CS) team prioritize outreach and optimize retention efforts.

## 2. 🏢 Business Context & Problem Definition

### 2.1 Business Context
* **Product:** Ample is a subscription-based Shopify app generating Monthly Recurring Revenue (**MRR**) from paid merchants.
* **Pain Point:** Merchant cancellations directly result in lost recurring revenue.
* **Objective:** At the end of each month, predict and rank active paid merchants by their probability of churning (MRR dropping to 0) within the next 30 days. Due to limited capacity, the CS team can only proactively reach out to a small fraction of high-risk merchants each month.

### 2.2 Churn Definition & Data Grain
* **Dataset Grain:** `1 row = 1 merchant × 1 snapshot` (filtered strictly to active paid merchants).

| Concept | Business Definition | Source Column |
| :--- | :--- | :--- |
| **Snapshot ($t$)** | Data snapshot captured on the last day of month $t$ | `date_t_eom` |
| **Active Merchant at $t$** | Paid merchant with `eom_mrr > 0` at snapshot $t$ | `eom_mrr` |
| **Churn in Month $t+1$** | Record at snapshot $t+1$ showing `churn_mrr < 0` | `churn_mrr` |
| **Target (`churn_next_30d`)** | `1` if an active merchant at $t$ churns in month $t+1$; `0` otherwise | *Target Label* |

### 2.3 Time-Based Data Splitting
The financial dataset spans **4 consecutive monthly snapshots**. To prevent data leakage and mirror real-world deployment, a strict time-based split is applied:

| Snapshot | Active Merchants | Next-Month Churn | Churn Rate | Role |
| :--- | :---: | :---: | :---: | :--- |
| **2026-06-30** | 8,670 | 247 | 2.85% | **Train** |
| **2026-07-31** | 8,513 | 215 | 2.53% | **Train** |
| **2026-08-31** | 8,376 | 205 | 2.45% | **Test** |
| **2026-09-30** | 8,228 | *Unlabeled* | – | **Score (Inference)** |

* **Labeled Dataset Summary (Train + Test):** Total of **25,559** records with **667** churn events (**2.61%** overall churn rate), presenting a **severe class imbalance** challenge.

---
*(The sections below are placeholders to be populated as the project progresses)*

## 3. 🗂️ Data Sources, Schema & Integration

### 3.1 Dataset Overview
The pipeline integrates three core data sources spanning financial subscriptions, store GMV, and storefront search funnel telemetry:

| Source File | Grain (1 Row Represents) | Total Rows | Unique Shops | Time Range |
| :--- | :--- | :---: | :---: | :---: |
| **`finance_cube_data.csv`** | 1 shop × 1 month-end snapshot | 118,043 | 29,583 | 2026-06-30 to 2026-09-30 |
| **`Get_GMV_of_merchants.csv`** | 1 shop × 1 month × 1 currency | 80,339 | 14,942 | 2026-03 to 2026-09 |
| **`searchs_raw.csv`** | 1 shop × 1 month | 48,927 | 9,323 | 2026-03 to 2026-09 |

### 3.2 Data Dictionary

#### A. `finance_cube_data.csv` — Subscription & MRR Status

| Column | Description |
| :--- | :--- |
| `date_t_eom` | Month-end snapshot date |
| `shop_domain` | Shop identifier in UPPERCASE (contains edge cases such as Stripe IDs `cus_...` and `REDACTED`) |
| `tenure_in_months` | Number of months the shop has used the app up to the snapshot date |
| `bom_mrr` | Beginning-of-Month MRR |
| `eom_mrr` | End-of-Month MRR (always equals `bom_mrr` of the following month) |
| `churn_mrr` | MRR lost due to churn during the month ($\le 0$) |

#### B. `Get_GMV_of_merchants.csv` — Shopify Store Order Volume

| Column | Description |
| :--- | :--- |
| `tenant_id` | Shop identifier in lowercase |
| `order_month` | Order month (`YYYY-MM`) |
| `shop_currency_code` | Store currency (`USD`, `EUR`, `GBP`, etc.) |
| `total_gmv` | Monthly Gross Merchandise Value standardized to USD |

#### C. `searchs_raw.csv` — Storefront Search & Conversion Funnel

| Column | Description |
| :--- | :--- |
| `tenant_id` | Shop identifier in lowercase |
| `order_month` | Activity month (`YYYY-MM`) |
| `total_searches` | Total storefront search queries |
| `total_product_click` | Total product clicks |
| `total_search_click` | Total clicks on search results |
| `total_add_carts` | Total add-to-cart events |
| `total_orders` | Total completed orders |
| `total_sales` | Total attributed sales (raw currency, no currency code column) |

### 3.3 Entity Resolution, Join Coverage & Missing Data Handling
* **Key Standardization:** Shop identifiers suffer from casing mismatches (`shop_domain` in UPPERCASE vs. `tenant_id` in lowercase), which yields zero matches on a naive join. All keys are normalized via `LOWER(TRIM(...))` prior to joining.
* **Cross-Table Match Rates:**
  * Finance $\cap$ GMV: **9,013** matched shops
  * Finance $\cap$ Search: **7,628** matched shops
  * Search $\cap$ GMV: **8,196** matched shops
* **Data Completeness & Imputation Strategy:** Among active merchants in the `2026-06` snapshot (`8,670` shops), **86%** (`7,490`) have matching GMV records and **74%** (`6,401`) have matching Search telemetry for the same month.

### 3.4 Data Architecture & Feature Engineering (`Silver` $\rightarrow$ `Gold`)
The data pipeline follows a **Medallion Architecture** implemented in SQL (`create_silver_view.sql` $\rightarrow$ `training_set/*.sql`), transforming raw logs into an analytical feature mart (`gold.vw_churn_features_base`):

* **Subscription & Tenure Features (`silver.vw_finance_cube_data`):**
  * `tenure_in_months`: Customer lifecycle duration on the app.
  * `bom_mrr`, `eom_mrr`, `churn_mrr`: Monthly recurring revenue levels and intra-month MRR contraction signals.
* **GMV & Revenue Velocity Features (`gold.vw_gmv_monthly_features`):**
  * `gmv_1m`, `gmv_2m`: Rolling 1-month and 2-month store Gross Merchandise Value (USD).
  * `gmv_growth_1m`, `gmv_growth_2m`: Month-over-Month (MoM) and 2-month GMV growth rates to detect store revenue slowdowns prior to app cancellation.
* **Storefront Search Engagement Features (`gold.vw_search_monthly_features`):**
  * `searches_1m`, `searches_2m`: Rolling 1-month and 2-month storefront search query volumes.
  * `searches_growth_1m`, `searches_growth_2m`: 1-month and 2-month search traffic growth rates capturing shifts in shopper engagement and app utilization.


## 4. ⚙️ Modeling & Evaluation Strategy
* **Evaluation Metrics:** `[e.g., PR-AUC, ROC-AUC, Precision@K, Recall@K, Lift@K tailored to CS team outreach capacity]`
* **Algorithms Evaluated:** `[e.g., Logistic Regression, LightGBM, XGBoost, CatBoost...]`
* **Handling Class Imbalance:** `[e.g., Class weights, scale_pos_weight, threshold tuning...]`

## 5. 📈 Experimental Results
* `[Model comparison table evaluated on the 2026-08-31 Test snapshot]`
* `[Cumulative Gains / Lift analysis showing % of churners captured in Top K% riskiest merchants]`

## 6. 💡 Key Insights & Business Recommendations
* **Feature Importance / SHAP Analysis:** `[Top behavioral and financial drivers of merchant churn]`
* **Actionable Recommendations for CS:** `[Targeted retention playbooks by risk tier]`

## 7. 📁 Project Structure & Setup
* `[Repository directory tree, requirements.txt, and CLI instructions to reproduce the pipeline]`
