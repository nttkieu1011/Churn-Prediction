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

## 3. 🗂️ Data Sources & Feature Engineering
* **Data Sources:** `[e.g., Financial/MRR logs, App usage telemetry, Support tickets, Shopify store metadata...]`
* **Data Cleaning & Filtering Rules:** `[Any merchant exclusion criteria applied]`
* **Feature Engineering:** `[Engineered feature groups: MRR trends, usage velocity, tenure, engagement decay...]`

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
