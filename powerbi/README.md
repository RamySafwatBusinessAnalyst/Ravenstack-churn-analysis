# Power BI report (PBIP)

The report is saved in the **Power BI Project (PBIP)** format, so the semantic model (TMDL) and every visual (JSON) are plain text and version-controlled.

| Path | Contents |
|---|---|
| `RavenStack.pbip` | Open this file in Power BI Desktop |
| `RavenStack.SemanticModel/` | Tables, relationships, DAX measures (TMDL) |
| `RavenStack.Report/` | Pages and visuals (PBIR JSON) |

## Open and refresh

1. Run notebooks `01` and `03` so that `data/processed/` contains `final_*_clean.csv` and `at_risk_accounts.csv`.
2. Open `RavenStack.pbip` in Power BI Desktop (December 2024 release or later).
3. **Transform data → Edit parameters → `DataFolder`**: set it to the full path of your `data/processed/` folder, ending with a backslash.
4. **Refresh**.

## Model design

- **One Date table** (`Date`, marked as date table). Auto date/time is turned off, which removes seven hidden auto-generated date tables.
- Active relationships from `Date` to churn events and feature usage; inactive relationships to subscription start and end dates and account signup date, used through `USERELATIONSHIP` in the revenue measures.
- Measures are grouped in display folders: Accounts & Churn, Revenue, Subscriptions, Product Usage, Support, Account Health. Every measure has a description (hover over it in the Data pane).

## KPI definitions

| Measure | Definition |
|---|---|
| Active MRR / Active ARR | MRR (x12 for ARR) of subscriptions active on the last date in context; 31 Dec 2024 by default |
| New MRR | MRR of subscriptions that started in the period |
| Churned MRR / Churned ARR | MRR / ARR of subscriptions that ended in the period. Revenue already lost; previously labelled "MRR at Risk" |
| Gross MRR Churn Rate % | Churned MRR in the period / Active MRR at the start of the period |
| Account Churn Rate % | Accounts flagged "churned at any point" / all accounts |
| Total MRR / Total ARR | Sum over all subscriptions ever created. Kept for reference only; not a revenue figure for any date |

## Expected values after refresh (checked in Python, notebook 03)

| Visual | Expected |
|---|---|
| Active ARR card | $121,915,296 |
| Active Subscriptions card | 4,514 |
| Churned MRR card (all time) | $1,179,139 |
| Active MRR by plan tier | Enterprise $7,546,876 · Pro $1,924,818 · Basic $687,914 |
| Active MRR by industry | FinTech $2,416,050 · DevTools $2,165,043 · Cybersecurity $1,974,256 · EdTech $1,844,424 · HealthTech $1,759,835 |
| Churned MRR by plan tier | Enterprise $926,345 · Pro $180,271 · Basic $72,523 |
| High-risk accounts | 42 accounts, $9,875,520 ARR |
