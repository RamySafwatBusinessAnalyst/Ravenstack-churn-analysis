# Data

The RavenStack dataset is a third-party, fully synthetic multi-table SaaS dataset (no personal data). It is **not copied** into this repository. Download it from [Kaggle](https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset) and place the files as shown below.

| Folder | Contents | Produced by |
|---|---|---|
| `data/raw/` | The five original CSV files (`ravenstack_accounts.csv`, etc.): accounts, subscriptions, feature usage, support tickets, churn events | Dataset download |
| `data/interim/` | `typed_accounts.csv`, `typed_subscription.csv`, `typed_feature_usage.csv`, `typed_support_tickets.csv`, `typed_churn_events.csv` | Export of the MySQL `typed_*` tables built by `sql/01_raw_ingestion_and_type_standardization.sql` |
| `data/processed/` | `final_*_clean.csv`, engineered feature tables, `at_risk_accounts.csv`, `key_results.csv` | `notebooks/01` to `03` |

| Table | Rows | Grain |
|---|---|---|
| accounts | 500 | one row per customer account |
| subscriptions | 5,000 | one row per subscription |
| feature_usage | 25,000 | one row per daily feature-usage record |
| support_tickets | 2,000 | one row per ticket |
| churn_events | 600 | one row per churn event |

**Source:** [SaaS Subscription & Churn Analytics Dataset](https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset) (Kaggle, version 1).
**Author:** River @ Rivalytics.
**License:** MIT, as shown on the Kaggle listing. The author's data card asks that any educational or portfolio use credit **River @ Rivalytics**.

Note from the data card: `accounts.churn_flag` means "churned at any point" (historical), and `subscriptions.churn_flag` means the subscription has ended.
