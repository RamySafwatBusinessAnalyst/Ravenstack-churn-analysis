<p align="center">
  <img src="images/brand/banner.png" alt="RavenStack Churn Analysis" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/Ramy-Safwat-MBA-BusinessAnalyst"><img src="https://img.shields.io/badge/LinkedIn-Ramy%20Safwat-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/SQL-MySQL%208-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-modeling-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Power%20BI-PBIP%20%2B%20TMDL-F2C811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
</p>

**How much recurring revenue is a B2B SaaS company losing, where is it going, and can churn be predicted early enough to act?** This project answers those questions end to end on a 5-table SaaS dataset, from MySQL data preparation to a validated Python analysis and a version-controlled Power BI report. Its most useful result is an honest one: the data shows *when* and *how much* revenue churns, but it does not hold a deployable churn predictor, and the project proves that instead of hiding it.

<p align="center">
  <img src="dashboards/02_revenue_retention_trends.png" alt="Revenue and Retention Trends dashboard" width="90%">
</p>

<p align="center">
  <b><a href="reports/RavenStack_Executive_Brief.pdf">2-page Executive Brief</a></b> ·
  <b><a href="reports/RavenStack_Executive_Deck.pdf">10-slide Deck</a></b> ·
  <b><a href="notebooks/03_retention_analytics_and_model_validation.ipynb">Main Notebook</a></b> ·
  <b><a href="powerbi/">Power BI Project</a></b>
</p>

## Results at a Glance

| Metric | Value |
|---|---|
| Active ARR on 31 Dec 2024 | **$121.9M** (4,514 active subscriptions) |
| MRR lost to ended subscriptions in 2024 | **$1.13M MRR** ($13.5M ARR equivalent), 90% of it in H2 2024 |
| Monthly gross MRR churn | **about 1%** in H1 2024, **6.8%** in December 2024 |
| Share of 2024 lost MRR from subscriptions under 90 days old | **69%** ($781K MRR) |
| Subscriptions still active after one year | **84.7%** |
| Segments with a significant churn difference | **0 of 9** |
| Best leakage-free churn model (grouped CV ROC-AUC) | **0.55** vs 0.50 baseline: not deployable |
| Accounts in the High risk band | **42 accounts, $9.9M ARR** |

## What Makes This Project Different

Many public projects use this same dataset. This one stands apart on four points:

1. **Full pipeline, not a single notebook:** MySQL typing and integration, a documented data quality audit, Python analysis, and a Power BI semantic model in TMDL with 40 documented measures.
2. **Correct SaaS metrics:** Active ARR at a date, churned MRR by period and the monthly gross MRR churn rate, instead of summing every subscription ever created.
3. **Leakage-free validation:** point-in-time snapshots, cross-validation grouped by account, a time-based hold-out, a dummy baseline and a permutation test. A naive K-fold inflates the same model from 0.55 to 0.80 ROC-AUC.
4. **An evidence-based "do not ship" decision:** the model has a real but weak signal (p = 0.02, about 1.5x lift), so the recommendation is to collect better leading indicators, not to deploy.

## Pipeline

```mermaid
flowchart LR
    A[5 raw CSVs<br/>Kaggle] --> B[MySQL 8<br/>raw_* staging]
    B --> C[typed_* tables<br/>types, keys, joins]
    C --> D[Notebook 01<br/>data quality and cleaning]
    D --> E[Notebook 02<br/>EDA and feature engineering]
    E --> F[Notebook 03<br/>retention analytics, survival,<br/>validated model, health score]
    D --> G[Power BI PBIP<br/>TMDL model + 4 report pages]
    F --> G
    F --> H[Findings and<br/>recommendations]
```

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

## Recommendations and Business Impact

| # | Recommendation | Why | Estimated impact |
|---|---|---|---|
| 1 | **Fix onboarding first.** Add a 30/60/90-day success plan and health checks for new subscriptions. | 69% of 2024 lost MRR came from subscriptions that ended within 90 days of starting. | Halving early churn would have kept about **$390K MRR (about $4.7M ARR)** in 2024.* |
| 2 | **Investigate the H2 2024 churn spike**, starting with December (193 subscriptions, $575K MRR lost). | 90% of 2024 lost MRR happened in the second half. | Identifies whether the spike is a product, pricing or data issue before it repeats. |
| 3 | **Prioritise Enterprise retention.** | Enterprise is 78% of 2024 lost MRR ($884K). | Largest dollar lever per account saved. |
| 4 | **Do not deploy a churn classifier yet.** Collect logins, seat use, NPS, failed payments and renewal dates, then re-run the same validation design. | Best leakage-free model reaches 0.55 ROC-AUC. | Avoids spending retention budget on near-random alerts. |
| 5 | **Report segments with sample sizes and confidence intervals.** | 0 of 9 segment differences are significant; Germany's 32% rests on 25 accounts. | Stops noise from being treated as a churn driver. |

<sub>*Illustrative arithmetic: half of the $781K MRR lost from subscriptions under 90 days old. It assumes the saved subscriptions would have stayed active to year end.</sub>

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

## Skills Demonstrated

| Area | Evidence in this repository |
|---|---|
| SQL | Staging, type standardisation, key validation and relational integration in MySQL ([`sql/`](sql/)) |
| Data quality | Completeness, uniqueness, referential integrity, temporal and business-rule checks (notebook 01) |
| Analytics | Point-in-time MRR movement, gross MRR churn rate, cohort retention, Wilson confidence intervals, chi-square tests |
| Statistics | Kaplan-Meier survival curves and log-rank tests implemented from first principles |
| Machine learning | Leakage-aware feature design, grouped CV, SMOTE inside pipelines, threshold tuning, permutation testing |
| BI engineering | Power BI PBIP with a TMDL semantic model, marked Date table, parameterised source, 40 documented DAX measures |
| Communication | Quantified findings, business recommendations and an honest model verdict |

## Limitations and Next Steps

- **Synthetic data.** The dataset is generated, so patterns such as the December 2024 spike may be artefacts of the generator rather than business behaviour.
- **Weak churn label.** The account-level churn flag does not match the churn event table (35 flagged accounts with no event, 277 unflagged accounts with one). Subscription end dates were used as the reliable target.
- **No leading indicators.** There are no login, seat-utilisation, NPS or billing-failure fields, which limits any churn model.
- **Next steps:** a small Streamlit app for account risk lookup, automated notebook checks in GitHub Actions, and reusable data validation tests.

## Project Background

<details>
<summary><b>Business context, problem statement and objectives</b></summary>

RavenStack is a fictional B2B SaaS company selling AI-powered collaboration tools on monthly and annual subscriptions. In this model, churn directly reduces recurring revenue, customer lifetime value and expansion potential, and it is often preceded by measurable signals in product usage, support experience and billing behaviour.

Those signals sit in separate tables (accounts, subscriptions, feature usage, support tickets and churn events). Without integrating them, the business can see churn after it happens but cannot explain it or spot the accounts most at risk.

The project set out to:

- Build a reliable relational layer in SQL.
- Validate data quality across completeness, uniqueness, referential integrity, temporal consistency and business rules.
- Explore churn across customer, subscription, usage, support and revenue dimensions.
- Engineer account-level and subscription-level features.
- Test, with leakage-free validation, whether the data supports reliable churn prediction.
- Communicate the results in Power BI and as business recommendations.

</details>

<details>
<summary><b>Dataset and data model</b></summary>

Five CSV files: `ravenstack_accounts.csv`, `ravenstack_subscriptions.csv`, `ravenstack_feature_usage.csv`, `ravenstack_support_tickets.csv` and `ravenstack_churn_events.csv`. The data is fully synthetic and contains no personal information.

- `accounts` → `subscriptions` through `account_id`
- `subscriptions` → `feature_usage` through `subscription_id`
- `accounts` → `support_tickets` through `account_id`
- `accounts` → `churn_events` through `account_id`

</details>

<details>
<summary><b>Detailed methodology (SQL, data quality, EDA, features, modeling, retention analytics)</b></summary>

The project followed an end-to-end analytics workflow that transformed raw SaaS data into a structured churn and retention intelligence framework.

#### 1. SQL-Based Data Preparation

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

#### 2. Data Quality Assessment and Cleaning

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

#### 3. Exploratory Data Analysis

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

#### 4. Feature Engineering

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

#### 5. Modeling Assessment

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

#### 6. Retention Analytics and Model Validation

The final notebook re-examines the target and the validation design, and adds the time dimension:

- Churn label consistency checks across accounts, churn events and subscription lifecycles
- Segment churn rates with sample sizes, 95% Wilson confidence intervals and chi-square tests
- Point-in-time monthly MRR (new vs churned), gross MRR churn rate and subscription churn rate
- Kaplan-Meier subscription survival curves with log-rank tests, and start-quarter cohort retention
- A point-in-time snapshot model: features from the 90 days before each month-end, label = subscription ends in the next 90 days
- Grouped cross-validation (by account), a dummy baseline, a time-based hold-out and a label-permutation test
- A transparent account health score with a back-test, and a ranked at-risk account list

</details>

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
├── images/                # charts exported by notebook 03; brand/ holds the banner
├── powerbi/               # Power BI project (PBIP): TMDL semantic model + PBIR report
├── dashboards/            # Power BI page images (exported from the report PDF)
├── docs/
│   └── sql_methodology.md
├── reports/
│   ├── RavenStack_Executive_Brief.pdf   # 2-page summary for decision makers
│   ├── RavenStack_Executive_Deck.pdf    # 10-slide presentation (.pptx source alongside)
│   ├── RavenStack_Executive_Deck.pptx
│   └── RavenStack_Project_Report.pdf    # full technical report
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
5. **Open the dashboard.** Open `powerbi/RavenStack.pbip` in Power BI Desktop, set the `DataFolder` parameter to your `data/processed/` folder and click Refresh. Check the cards against the expected values in [`powerbi/README.md`](powerbi/README.md).

## Data Source

[SaaS Subscription & Churn Analytics Dataset (RavenStack)](https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset) on Kaggle, created by **River @ Rivalytics**. The data is fully synthetic (generated with Python) and contains no personal information. It is published under the **MIT license**, and the author asks that any use credit **River @ Rivalytics**. The CSV files are not copied into this repository; download them from Kaggle (see [`data/README.md`](data/README.md)).

## About the Author

**Ramy Safwat**, Data Scientist and Business Analyst (MBA). I build end-to-end analytics projects that go from raw data to decisions, with an emphasis on correct metrics and honest validation.

- LinkedIn: [Ramy Safwat](https://www.linkedin.com/in/Ramy-Safwat-MBA-BusinessAnalyst)
- Portfolio: [datascienceportfol.io/PortfolioGallery](https://datascienceportfol.io/PortfolioGallery)
- GitHub: [RamySafwatBusinessAnalyst](https://github.com/RamySafwatBusinessAnalyst)

## License

The code, notebooks and written analysis in this repository are released under the [MIT License](LICENSE). The dataset is MIT-licensed by its author, River @ Rivalytics.
