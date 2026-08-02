# RavenStack Churn Analysis

End-to-end SaaS churn and retention intelligence project covering SQL-based data preparation, data quality assessment, exploratory data analysis, feature engineering, modeling assessment, and Power BI dashboard reporting.

This README is based on the final RavenStack project report. 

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
- Test whether the available dataset can support reliable churn prediction.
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

Although the modeling pipeline was technically successful, predictive performance remained weak. The current dataset supports strong descriptive and diagnostic churn analysis, but it does not provide enough predictive signal for reliable production-grade churn classification.

## Key Findings

### Churn Is Multi-Dimensional

Churn in RavenStack is not explained by a single dominant variable. It is shaped by a combination of subscription structure, product usage, support experience, product friction, and churn-history context.

### Product Usage and Friction Are Important Signals

Usage depth, feature adoption, usage duration, and error-related signals are important analytical dimensions. Product friction appears to be concentrated in selected features rather than spread evenly across the platform.

### Support Experience Adds Operational Context

Support ticket activity, escalation behavior, response time, and satisfaction scores provide valuable business context. Support does not appear to be the only churn driver, but it becomes more meaningful when interpreted alongside product usage and friction signals.

### Trial Subscriptions Require Separate Analysis

Zero-revenue subscriptions were fully explained by trial status. Trial and paid subscriptions should therefore be analyzed separately when evaluating retention performance, MRR, ARR, and revenue exposure.

### Predictive Modeling Is Not Production-Ready

Both account-level and subscription-level models showed weak predictive performance. The project is therefore more valuable as a retention intelligence and churn diagnosis framework than as an automated churn prediction engine.

## Power BI Dashboards

The project includes a Power BI reporting layer designed to translate the analytical findings into an interactive business-facing format.

### 1. Executive Churn Overview

This dashboard provides a high-level view of customer base size, churn exposure, recurring revenue, revenue at risk, and executive-level retention indicators.

![Executive Churn Overview](Dashboards/Executive_churn_overview.png)

### 2. Churn Drivers & Risk Signals

This dashboard focuses on churn-related segmentation, risk indicators, plan-level patterns, billing structure, and churn reasons.

![Churn Drivers](Dashboards/Churn_drivers.png)

### 3. Product Usage & Support Experience

This dashboard highlights product engagement, feature usage, product friction, support burden, escalation behavior, and customer satisfaction patterns.

![Product Usage & Support Experience](Dashboards/Product_Usage.png)

## Repository Structure

```text
RavenStack-Churn-Analysis/
│
├── Data/
│   └── Cleaned datasets and analytical tables
│
├── Notebooks/
│   ├── Data Quality Assessment and Cleaning.ipynb
│   └── EDA_Feature-engineering.ipynb
│
├── SQL/
│   └── SQL_Report.sql
│
├── Project_Report/
│   └── Report.pdf
│
├── Power_bi/
│   └── RavenStack.pbix.zip
│
├── Dashboards/
│   ├── Executive_churn_overview.png
│   ├── Churn_drivers.png
│   └── Product_Usage.png
│
├── README.md
└── LICENSE

