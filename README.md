# RavenStack Churn Analysis

End-to-end SaaS churn and retention analytics project: SQL data preparation (MySQL), data quality assessment, exploratory analysis, feature engineering, leakage-aware churn modeling with rigorous validation, survival and revenue retention analysis, and Power BI dashboards.

## Results at a Glance

| Metric | Value |
|---|---|
| Active ARR on 31 Dec 2024 | **$121.9M** |
| MRR lost to churned subscriptions in 2024 | **$1.13M** |
| Average monthly gross MRR churn (2024) | **1.65%**, rising to 6.8% in Dec 2024 |
| Subscriptions still active after one year | **84.7%** |
| Segments with a significant churn difference | **0 of 9** |
| Best leakage-free churn model (grouped CV ROC-AUC) | **0.55** vs 0.50 baseline, not deployable |
| Accounts in the High risk band today | **42 accounts, $9.9M ARR** |

## Project Overview

RavenStack Churn Analysis is a complete analytics project designed to understand customer churn for a fictional B2B SaaS company that provides AI-powered collaboration and productivity tools.

The project moves beyond basic churn reporting by integrating customer account profiles, subscription lifecycle data, product usage behavior, support interactions, and churn events into one unified analytical framework.

The main goal is to explain why customers churn, identify key retention risk signals, evaluate revenue exposure, and translate the findings into actionable business insights through Python analysis, SQL preparation, and Power BI dashboards.

## Business Context

RavenStack operates under a subscription-based SaaS model where long-term customer retention directly affects recurring revenue, customer lifetime value, growth efficiency, and account expansion potential.

In this type of business, churn is not only a historical outcome. It is often preceded by measurable signals such as low product engagement, weak feature adoption, product friction, support escalations, poor satisfaction, billing behavior, or plan changes.

Because these signals are stored across multiple relational tables, the project required a unified analytical approach that connects customer, subscription, usage, support, and churn data into a single churn intelligence framework.

## Problem Statement

RavenStack lacks a unified analytical framework that explains customer churn across the full subscription lifecycle.

Although data exists across account information, subscription history, product usage, support tickets, and churn events, these signals are fragmented across different tables. Without integration, the business can observe churn after it happens, but cannot systematically explain why it happened, which customers were most vulnerable, or what signals appeared before attrition.

This project solves that problem by creating an analytical workflow that connects commercial, behavioral, operational, and revenue-related signals into one decision-oriented retention intelligence model.

## Project Objectives

The project was designed to achieve the following objectives:

- Build a reliable relational analytical layer using SQL.
- Validate data quality across completeness, uniqueness, referential integrity, temporal consistency, and business-rule logic.
- Explore churn behavior across customer, subscription, product usage, support, and revenue dimensions.
- Engineer account-level and subscription-level features for churn-oriented analysis.
- Test, with leakage-free validation, whether the available dataset can support reliable churn prediction.
- Build Power BI dashboards to communicate churn insights to business stakeholders.
- Provide practical business recommendations for retention monitoring and future modeling improvement.

## Dataset Description

The project uses the RavenStack synthetic SaaS dataset, a multi-table dataset designed to simulate the customer lifecycle of a subscription-based B2B SaaS business.

The dataset contains five core CSV files:

- `ravenstack_accounts.csv`
- `ravenstack_subscriptions.csv`
- `ravenstack_feature_usage.csv`
- `ravenstack_support_tickets.csv`
- `ravenstack_churn_events.csv`

These files represent the following business areas:

- Customer account profiles
- Subscription lifecycle and revenue structure
- Product feature usage
- Support ticket experience
- Churn events and churn reasons

The dataset is fully synthetic and contains no personally identifiable information.

## Data Model

The RavenStack dataset follows a relational structure built around two main identifiers:

- `account_id`
- `subscription_id`

The main relationships are:

- `accounts` connects to `subscriptions` through `account_id`
- `subscriptions` connects to `feature_usage` through `subscription_id`
- `accounts` connects to `support_tickets` through `account_id`
- `accounts` connects to `churn_events` through `account_id`

This relational structure makes it possible to analyze churn from multiple dimensions, including customer profile, subscription behavior, product engagement, support history, and churn outcome.

## Methodology

The project followed an end-to-end analytics workflow that transformed raw SaaS data into a structured churn and retention intelligence framework.

### 1. SQL-Based Data Preparation

SQL was used as the foundation for relational data preparation.

This stage included:

- Raw CSV ingestion
- Structural validation
- Data type standardization
- Relationship validation
- Controlled joins
- Aggregation of usage and support records
- Customer-level analytical table creation

The SQL layer served as the bridge between the raw relational data and the Python-based analytical workflow.

### 2. Data Quality Assessment and Cleaning

The cleaned relational tables were validated across multiple data quality dimensions:

- Completeness
- Duplicate records
- Key uniqueness
- Referential integrity
- Date and datetime parsing
- Binary and categorical consistency
- Numeric range validation
- Business-context validation

The final assessment confirmed that the dataset was structurally sound, relationally consistent, temporally reliable, and ready for downstream analysis.

Key cleaning decisions included:

- Missing `subscriptions.end_date` values were retained as valid open-ended subscriptions.
- Missing `churn_events.feedback_text` values were treated as optional churn feedback.
- Duplicate `usage_id` values were documented as a non-blocking identifier issue.
- `satisfaction_score = 0` was treated as not rated rather than true dissatisfaction.
- Zero-revenue subscriptions were retained as valid trial subscriptions.
- Rare zero-usage records were retained as low-impact edge cases.

### 3. Exploratory Data Analysis

Exploratory data analysis was used to understand churn patterns across the full customer lifecycle.

The EDA covered:

- Account and subscription structure
- Revenue and billing behavior
- Product usage patterns
- Feature adoption breadth
- Product friction and error activity
- Support ticket volume and escalation behavior
- Satisfaction patterns
- Churn reasons and refund behavior
- Cross-domain churn patterns

The EDA showed that churn was not driven by one obvious standalone factor. Instead, churn appeared to reflect a combination of commercial, behavioral, product, and support-related signals.

### 4. Feature Engineering

Feature engineering was performed at both the account level and subscription level.

The engineered features included:

- Usage per subscription
- Usage duration per subscription
- Feature adoption breadth
- Error-related indicators
- Support ticket burden
- Escalation rate
- Satisfaction-related signals
- MRR and ARR exposure
- MRR per seat
- ARR per seat
- Trial and paid subscription indicators
- Upgrade and downgrade context
- Refund-per-churn-event measures
- Reactivation-related churn indicators

This stage transformed raw relational data into structured churn-oriented features that could support statistical analysis and baseline modeling.

### 5. Modeling Assessment

Baseline churn modeling was performed using both account-level and subscription-level datasets.

The modeling workflow included:

- Leakage-aware feature reduction
- Feature refinement
- Skew mitigation
- Class-imbalance handling
- Logistic Regression
- Random Forest
- Account-level modeling
- Subscription-level modeling

All account-level and subscription-level models scored between 0.48 and 0.53 ROC-AUC, which is chance level.

### 6. Retention Analytics and Model Validation

The final notebook re-examines the target and the validation design, and adds the time dimension:

- Churn label consistency checks across accounts, churn events and subscription lifecycles
- Segment churn rates with sample sizes, 95% Wilson confidence intervals and chi-square tests
- Point-in-time monthly MRR (new vs churned), gross MRR churn rate and subscription churn rate
- Kaplan-Meier subscription survival curves with log-rank tests, and start-quarter cohort retention
- A point-in-time snapshot model: features from the 90 days before each month-end, label = subscription ends in the next 90 days
- Grouped cross-validation (by account), a dummy baseline, a time-based hold-out and a label-permutation test
- A transparent account health score with a back-test, and a ranked at-risk account list

## Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **The recurring-revenue base grew strongly** to **$10.16M active MRR ($121.9M ARR)** on 31 Dec 2024, because new MRR exceeded churned MRR every month. | Notebook 03, section 13.3 |
| 2 | **Revenue churn is rising.** Gross MRR churn averaged **1.65% a month in 2024**, near 1% in the first half and climbing to 2.6% in November and **6.8% in December** ($575K MRR lost in one month). | 13.3 |
| 3 | **92% of subscriptions survive 90 days and 85% survive a year.** Most losses happen early: the median churned subscription ended 42 days after it started. | 13.4 |
| 4 | **Plan tier and billing frequency do not change survival** (log-rank p = 0.77 and 0.42). Annual billing does not protect against churn here. | 13.4 |
| 5 | **No segment shows a statistically significant churn difference** (0 of 9 tests at the 5% level). Germany's 32% churn rate rests on only 25 accounts (95% CI 17% to 52%). DevTools (31%, p = 0.07) is the only lead worth testing further. | 13.2 |
| 6 | **The account-level churn label is inconsistent with the churn event table.** The flag means "churned at any point", yet 35 flagged accounts have no churn event and 277 unflagged accounts do. This weak link is a likely reason the account-level models scored at chance. | 13.1 |
| 7 | **Behaviour barely anticipates churn.** With a leakage-free design, the best model (Random Forest) reaches **0.55 ROC-AUC** in grouped cross-validation and 0.57 on a later test period. The signal is real (permutation p = 0.02) but gives only about 1.5x lift, too weak to deploy. | 13.5 |
| 8 | **Validation design matters more than the algorithm.** A naive K-fold lets the same subscription appear in training and validation folds and inflates the Random Forest to 0.80 ROC-AUC. | 13.5 |
| 9 | **42 accounts ($9.9M ARR) are flagged High risk** by a transparent health score. The back-test shows the score does not predict churn on this data, so it is offered as an engagement checklist, not a forecast. | 13.6 |

### Recommendations

1. **Report churn on a point-in-time basis:** active MRR/ARR at a date, churned MRR for a period, and the monthly gross MRR churn rate trend.
2. **Investigate the second-half 2024 rise in churn**, starting with the December spike and short-lived subscriptions (most churn happens in the first 90 days, so onboarding is the first place to look).
3. **Do not deploy a churn classifier on the current data.** Collect stronger leading indicators (logins, seat utilisation, NPS, failed payments, renewal dates) and re-run the same validation design.
4. **Present segment differences with sample sizes and confidence intervals** so that noise is not mistaken for a driver.

## Retention Analytics Highlights

![Monthly MRR movement and churn rate](images/monthly_mrr_movement_and_churn_rate.png)

![Subscription survival curves](images/subscription_survival_curves.png)

![Segment churn with confidence intervals](images/segment_churn_confidence_intervals.png)

![Model validation and permutation test](images/model_validation_permutation_test.png)

## Power BI Dashboards

Four report pages built on a relational semantic model (accounts linked to subscriptions, usage, tickets and churn events) with a marked Date table and 40 documented DAX measures. The project is version-controlled as a PBIP in [`powerbi/`](powerbi/); its README lists every KPI definition and the value it should show after refresh.

### 1. Executive Churn Overview

Customer base, churned accounts, **Active ARR ($122M at 31 Dec 2024)** and Churned MRR, with active revenue by plan, industry and country.

![Executive Churn Overview](dashboards/01_executive_churn_overview.png)

### 2. Revenue & Retention Trends

Active MRR at each month-end, new vs churned MRR, the monthly gross MRR churn rate (about 1% in H1 2024, 6.8% in December 2024) and the list of accounts to review first from the health score.

![Revenue & Retention Trends](dashboards/02_revenue_retention_trends.png)

### 3. Churn Drivers & Risk Signals

Churn rates by industry, country, plan, billing frequency and trial status, churn reasons and churned MRR by plan. None of these segment differences is statistically significant, which the titles state.

![Churn Drivers & Risk Signals](dashboards/03_churn_drivers_risk_signals.png)

### 4. Product Usage & Support Experience

Feature usage, error rates, support ticket volume, escalation rate, satisfaction and first-response time by plan and priority.

![Product Usage & Support Experience](dashboards/04_product_usage_support.png)

## Repository Structure

```text
Ravenstack-churn-analysis/
├── sql/
│   ├── 01_raw_ingestion_and_type_standardization.sql
│   └── 02_relational_integration_and_base_table.sql
├── notebooks/
│   ├── 01_data_quality_assessment_and_cleaning.ipynb
│   ├── 02_eda_feature_engineering_and_modeling.ipynb
│   └── 03_retention_analytics_and_model_validation.ipynb
├── data/                  # not committed: see data/README.md
│   ├── raw/
│   ├── interim/
│   └── processed/
├── images/                # charts exported by notebook 03
├── powerbi/               # Power BI project (PBIP): TMDL semantic model + PBIR report
├── dashboards/            # Power BI page images (exported from the report PDF)
├── docs/
│   └── sql_methodology.md
├── reports/
│   └── RavenStack_Project_Report.pdf
├── requirements.txt
├── LICENSE
└── README.md
```

## How to Reproduce

1. **Get the data.** Download the [RavenStack dataset from Kaggle](https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset) and place the five CSV files in `data/raw/` (see [`data/README.md`](data/README.md)).
2. **Run the SQL layer (MySQL 8).** Import the raw CSVs as `raw_*` tables, then run `sql/01_raw_ingestion_and_type_standardization.sql` and `sql/02_relational_integration_and_base_table.sql`. Export the `typed_*` tables to `data/interim/`.
3. **Set up Python.**
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
4. **Run the notebooks in order** from the `notebooks/` folder: `01` → `02` → `03`. Each notebook runs top to bottom and writes its outputs to `data/processed/` and `images/`.

## Data Source

[SaaS Subscription & Churn Analytics Dataset (RavenStack)](https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset) on Kaggle, created by **River @ Rivalytics**. The data is fully synthetic (generated with Python) and contains no personal information. It is published under the **MIT license**, and the author asks that any use credit **River @ Rivalytics**. The CSV files are not copied into this repository; download them from Kaggle (see [`data/README.md`](data/README.md)).

## License

The code, notebooks and written analysis in this repository are released under the [MIT License](LICENSE). The dataset is MIT-licensed by its author, River @ Rivalytics.
