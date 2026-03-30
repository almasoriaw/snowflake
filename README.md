# Snowflake AI Studio — Individual Technology Portfolio

**Student:** Alma Soria
**Course:** CMPT 3835 — Machine Learning in the Workplace II
**Group:** 7 | **Team:** 11
**Business Problem:** Predict Customer Churn
**Date:** March 2026

---

## Role: Data Engineer

As the **Data Engineer**, my responsibility was to design and structure the data foundation that all downstream Snowflake AI tools depend on. This included selecting datasets, defining schemas, engineering the churn label, identifying features, and flagging data quality and bias risks for the team.

---

## Snowflake Tool Explored

**Data Design & Structure** — I focused on how to organize data within Snowflake to support multiple AI approaches simultaneously (Cortex Analyst, Cortex Search, Cortex Playground, and ML Functions).

I worked with **two datasets** to provide complementary perspectives on customer churn:

### Dataset A — Snowflake Sample Data (TPC-DS)

| Property | Details |
|---|---|
| **Source** | `SNOWFLAKE_SAMPLE_DATA.TPCDS_SF10TCL` |
| **Scale** | Millions of rows across 6+ normalized tables |
| **Tables Used** | `CUSTOMER`, `CUSTOMER_DEMOGRAPHICS`, `HOUSEHOLD_DEMOGRAPHICS`, `CUSTOMER_ADDRESS`, `STORE_SALES`, `DATE_DIM` |
| **Churn Label** | Derived — customer labeled as churned if last purchase > 180 days before the dataset's most recent date |

```
CUSTOMER  ──┬──>  CUSTOMER_DEMOGRAPHICS
             ├──>  CUSTOMER_ADDRESS
             ├──>  HOUSEHOLD_DEMOGRAPHICS
             └──>  STORE_SALES  ──>  DATE_DIM
```

### Dataset B — Telco Customer Churn (Public)

| Property | Details |
|---|---|
| **Source** | `telco_customer_churn.csv` (modeled on IBM/Kaggle Telco dataset) |
| **Scale** | 7,043 rows, 21 columns, single flat table |
| **Key Columns** | `tenure`, `Contract`, `InternetService`, `MonthlyCharges`, `TotalCharges`, `Churn` |
| **Churn Label** | Pre-existing binary column (`Yes` / `No`, ~27% churn rate) |

---

## How the Datasets Influenced Decisions

Working with two structurally different datasets shaped every design decision:

### Schema Design
- **TPC-DS** required designing a **flattened analytical view** — joining 6 tables on foreign keys to produce one row per customer. This is representative of real enterprise data engineering.
- **Telco** was already flat, but needed validation: correct data types after CSV upload, handling of encoded missingness (`"No internet service"` as a category value), and multicollinearity checks (`TotalCharges ≈ tenure × MonthlyCharges`).

### Label Engineering
- For TPC-DS, I defined churn as **no purchase in the last 180 days** — a business-critical decision that lives in the data layer and affects every downstream model.
- The Telco dataset's pre-existing label removed this decision but raised a new question: **are the two definitions comparable?** Documenting this inconsistency was essential for the team.

### Feature Selection
- TPC-DS offered **transaction-level granularity** (RFM aggregates, geographic data, household demographics) — richer but requiring more engineering.
- Telco provided **service-level features** (OnlineSecurity, TechSupport, StreamingTV) — domain-specific and immediately actionable for telecom retention strategies.

### Cross-Dataset Consistency
The most impactful design insight: ensuring that the same business concept ("churn") is **defined and documented consistently** across sources. Without this, downstream tools produce conflicting, uninterpretable results.

---

## Key Trade-offs and Risks

| Risk | TPC-DS Impact | Telco Impact |
|---|---|---|
| **Class Imbalance** | ~80-90% non-churners — models default to majority class | ~73% non-churners — moderate imbalance, manageable with class weights |
| **Synthetic Data** | Benchmark data lacks real behavioral patterns and seasonality | Modeled on real distributions but still generated — may miss edge cases |
| **Label Leakage** | `days_since_last_purchase` directly tied to churn definition — requires temporal train/test split | Not applicable — label is pre-defined |
| **Multicollinearity** | Low risk (features come from different tables) | High risk — `TotalCharges ≈ tenure × MonthlyCharges` inflates variance in linear models |
| **Proxy Bias** | `cd_education_status`, `hd_income_band_sk`, `ca_state` can proxy for socioeconomic/racial groups | `SeniorCitizen` may lead to age-based discrimination in retention targeting |
| **Encoded Missingness** | NULLs in demographic fields (customers without linked records) | `"No internet service"` / `"No phone service"` — not true feature values, needs careful encoding |
| **Denormalization Cost** | Flat view faster for ML, but harder to maintain and update | Already flat — no trade-off, but lacks granularity for deep analysis |

---

## Real-World Business Use Case

### Telecom Customer Retention at Scale

A mid-sized telecom provider uses Snowflake as its unified data platform. The Data Engineer's role mirrors this assignment:

1. **Data Ingestion** — Billing records, call detail records (CDRs), customer service transcripts, and contract terms are ingested into Snowflake via Snowpipe (streaming) and scheduled batch loads.

2. **Analytical View** — The Data Engineer designs a nightly-refreshed `CUSTOMER_360` view that joins billing, usage, support, and contract tables — similar to our TPC-DS flattening exercise.

3. **Churn Label** — Customers who port their number out or cancel service are labeled as churned. A secondary "at-risk" label flags customers whose usage dropped >50% month-over-month — similar to our 180-day derivation.

4. **Dual-Data Validation** — A public benchmark dataset (like our Telco CSV) is used to validate model assumptions and A/B test new features before deploying to production. This mirrors our dual-dataset approach.

5. **Downstream Tools** — The same `CUSTOMER_360` view feeds:
   - **Cortex Analyst** for business user queries ("What's our churn rate in Ontario this quarter?")
   - **Snowflake ML Functions** for batch churn scoring
   - **Cortex Search** over support ticket text
   - **Cortex Playground** for generating retention email drafts

The Data Engineer's schema design is the **single point of truth** that all tools depend on. A mistake here propagates everywhere.

---

## Reflection

### Technical

Designing data for AI is fundamentally about encoding **business logic into the data layer**. The churn label, feature aggregations, and join logic all embed assumptions that propagate through every downstream tool. Working with two datasets reinforced this:

- The TPC-DS dataset demanded complex joins, temporal logic, and label derivation — the kind of work that separates a data warehouse from an ML-ready data platform.
- The Telco dataset was "ready to use" but still required validation — multicollinearity, encoded missingness, and type checking after CSV staging.

Snowflake's architecture made it practical to work with both simultaneously. The separation of storage and compute, native CSV staging, and pre-loaded sample data meant I could iterate on designs without infrastructure overhead. The key takeaway: **the Data Engineer doesn't just prepare data — they define what the business problem means in quantitative terms.** The 180-day churn threshold is not a technical decision; it's a business decision expressed as SQL.

### Ethical

The Data Engineer is the **first line of defense** against bias in AI systems. Every feature inclusion, label definition, and data quality decision shapes the fairness of downstream predictions.

Specific ethical concerns from this project:

- **Demographic features as proxies** — Including `SeniorCitizen` (Telco) or `hd_income_band_sk` (TPC-DS) enables richer predictions but risks discriminatory outcomes. A model that learns "senior citizens churn more" could lead to **deprioritizing retention efforts for older customers** — the opposite of equitable service.

- **Label definition as a values statement** — Choosing 180 days vs. 90 days as the churn threshold changes who gets flagged. A shorter threshold flags more customers, potentially triggering more retention outreach — but also more false positives and wasted resources. The "right" threshold depends on business values, not just model metrics.

- **Dual-dataset as a bias check** — If a churn driver appears in both datasets (e.g., short tenure), it's more likely a genuine signal. If it appears in only one (e.g., `SeniorCitizen`), it warrants closer scrutiny. The dual-dataset approach inadvertently created a **fairness validation layer** — a practice I would recommend for any production churn system.

Responsible data engineering means **documenting these choices transparently**, flagging risks to the team, and advocating for fairness audits before any model reaches production.

---

## Artifacts

| Artifact | Description |
|---|---|
| [Snowflake_Exploration.ipynb](Snowflake_Exploration.ipynb) | Full group notebook with all 5 parts completed |
| [telco_customer_churn.csv](telco_customer_churn.csv) | Generated Telco Customer Churn dataset (7,043 rows, 21 columns) |

---

> *CMPT 3835 — Machine Learning in the Workplace II | Snowflake AI Studio Challenge | March 2026*
