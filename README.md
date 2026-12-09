# 📉 Churn-Prediction (Ample Merchant)

## 1. 📌 Project Overview
This project delivers an end-to-end **SQL & Machine Learning** pipeline built on a **Medallion Architecture (`Silver` $\rightarrow$ `Gold`)** and **HistGradientBoosting** to predict 30-day subscription churn for paid merchants on **Ample** (a Shopify app). Utilizing **Top-K risk ranking** instead of rigid probability thresholds, the system helps the Customer Success (CS) team achieve **9.0×** higher churn capture (22.0% precision) within the Top 100 outreach tier compared to random selection.

---

## 2. 🏢 Business Context & Problem Definition

### 2.1 Business Context
* **Product:** Ample generates Monthly Recurring Revenue (**MRR**) from paid Shopify merchants.
* **Problem & Objective:** Merchant cancellations (`churn_mrr < 0`) erode revenue. The model scores and ranks active paid merchants at month-end by their churn risk score over the next 30 days to maximize retention ROI under limited CS outreach capacity.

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

* **Preprocessing Pipeline (`ColumnTransformer`):**
  * *Skewed Volume Features* (`bom_mrr`, `eom_mrr`, `gmv_1m`, `gmv_2m`, `searches_1m`, `searches_2m`): Log-transformed (`np.log1p`) and standardized (`StandardScaler`).
  * *Growth Rate Features* (`gmv_growth_1m`, `gmv_growth_2m`, `searches_growth_1m`, `searches_growth_2m`): Median imputation with binary missingness indicators (`SimpleImputer(strategy="median", add_indicator=True)`) followed by `StandardScaler`.
  * *Tenure Feature* (`tenure_in_months`): Standardized via `StandardScaler`.
* **Validation Strategy:** 5-fold `StratifiedGroupKFold` grouped by `shop_key` on the June–July 2026 training set (`17,183` rows across `8,769` unique merchants) to preserve class ratios while preventing data leakage across monthly snapshots of the same merchant.
* **Algorithms Evaluated:**
  1. **Logistic Regression** (Baseline)
  2. **Random Forest**
  3. **HistGradientBoosting** (Selected Primary Model)
* **Handling Class Imbalance:** Applied balanced class weighting (`class_weight="balanced"`) to penalize minority class errors under the ~2.6% churn rate, shifting from fixed probability thresholds to **risk-score ranking**.
* **Evaluation Metrics:**
  * *Model Selection:* **PR-AUC** (primary metric for severe class imbalance) and **ROC-AUC**.
  * *Business Alignment:* **Precision@K**, **Recall@K**, and **Lift@K** (for \(K \in \{50, 100, 200\}\)) aligned with Customer Success monthly outreach capacity.

---

## 5. 📈 Experimental Results

### 5.1 Cross-Validation Model Comparison (June–July 2026 Train Set)
**HistGradientBoosting** was selected as the primary model for achieving the highest mean PR-AUC on the imbalanced churn class:

| Model | CV PR-AUC (Mean) | CV ROC-AUC (Mean) | Role |
| :--- | :---: | :---: | :--- |
| Logistic Regression | 0.0764 | 0.6978 | Baseline |
| Random Forest | 0.0923 | **0.7176** | Runner-up |
| **HistGradientBoosting** | **0.0991** | 0.7088 | **Selected Primary Model** |

### 5.2 Out-of-Time Test Performance (`2026-08-31` Snapshot)
Retrained on the full June–July dataset and evaluated on the independent August 2026 test set (`8,376` merchants; `2.45%` churn rate):

| Metric | Test Result |
| :--- | :---: |
| **PR-AUC** | **0.0848** |
| **ROC-AUC** | **0.7134** |
| **Baseline Churn Rate** | 2.45% |

### 5.3 Cumulative Gains & Lift Analysis — Top-K Outreach Prioritization
Rather than relying on an arbitrary classification threshold, merchants are ranked by model churn risk score to guide CS outreach:

| Outreach Tier (Top-K) | Actual Churners Captured | Precision@K (Churn Rate) | Recall@K (% Total Churn) | Lift vs. Baseline (2.45%) |
| :--- | :---: | :---: | :---: | :---: |
| **Top 50** | 7 | 14.00% | 3.41% | **5.7×** |
| **Top 100** | **22** | **22.00%** | **10.73%** | **9.0×** |
| **Top 200** | **32** | 16.00% | 15.61% | **6.5×** |

* **Key Takeaway:** Targeting the **Top 100** highest-risk merchants yields a **22.00%** churn concentration (**9.0×** lift over random outreach) and captures **10.73%** of all upcoming churners while contacting just **1.2%** of the active merchant base.

---

## 6. 💡 Key Insights, Limitations & Recommendations

### 6.1 Actionable Recommendations for Customer Success
* **Tier 1 — High-Priority Outreach (Top 100 Risk Score):** Assign proactive 1-on-1 CS check-ins, onboarding audits, or targeted retention incentives immediately after month-end scoring to maximize ROI on limited team capacity.
* **Tier 2 — Automated / Scalable Intervention (Top 101–200 Risk Score):** Enroll merchants in automated lifecycle email sequences, feature adoption tips, or self-serve health checks to capture an additional ~5% of potential churners at low operational cost.
* **Score Interpretation Caveat:** Because `class_weight` was used without post-hoc probability calibration, output scores should be treated strictly as **relative risk rankings** rather than literal churn probabilities.

### 6.2 Current Limitations & Future Roadmap
* **Feature Expansion:** Currently relies on 11 financial, GMV, and search metrics; future iterations should incorporate app configuration depth, feature adoption logs, and customer support ticket history.
* **Historical Horizon & Calibration:** Expand training data beyond 2 months to capture seasonality, benchmark LightGBM/XGBoost/CatBoost, and apply probability calibration (Platt Scaling / Isotonic Regression).
* **Production MLOps & Feedback Loop:** Establish monthly score monitoring for data drift and track CS intervention outcomes to measure true incremental retention lift.

---

## 7. 📁 Project Structure & Setup

### 7.1 Repository Directory Tree
```text
Churn-Prediction/
├── Data/                           # Raw and processed datasets (gitignored)
├── load&transform/                 # ETL scripts & Silver layer SQL views
│   ├── create_silver_view.sql      # Cleans & standardizes raw tables into Silver views
│   └── load_data.py                # Loads raw CSV datasets into the database
├── training_set/                   # Gold layer feature engineering & label SQL scripts
│   ├── churn_features.sql          # Joins Finance, GMV, and Search views into Gold base
│   ├── create_churn_label.sql      # Generates 30-day forward churn target labels
│   ├── gmv_feature.sql             # Computes rolling 1m/2m GMV and growth rates
│   ├── search_feature.sql          # Computes rolling 1m/2m search volume and growth rates
│   └── training_set.sql            # Finalizes time-split train/test/score datasets
├── notebooks/                      # Jupyter notebooks for EDA, modeling & evaluation
│   ├── 01_eda.ipynb                # Exploratory Data Analysis & missingness checks
│   ├── 02_modeling&evaluation.ipynb# Pipeline preprocessing, StratifiedGroupKFold CV & tuning
│   └── 03_model_conclusion.ipynb   # Out-of-time Test evaluation, Top-K Lift & limitations
├── .gitignore
└── README.md
```

### 7.2 Setup & Reproduction
```bash
# 1. Clone the repository
git clone https://github.com
cd Churn-Prediction

# 2. Create a virtual environment and install dependencies
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

# 3. Reproduce the pipeline
# Step A: Run load&transform/load_data.py and create_silver_view.sql to build Silver views
# Step B: Execute SQL scripts in training_set/ to generate churn_training_set.csv
# Step C: Run notebooks/01_eda.ipynb -> 02_modeling&evaluation.ipynb -> 03_model_conclusion.ipynb
```
