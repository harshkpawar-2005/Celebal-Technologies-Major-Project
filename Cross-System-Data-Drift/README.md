# Cross-System Data Drift & Trust Monitoring Platform

## 📌 Project Overview

This project implements an end-to-end data engineering and data quality monitoring pipeline for detecting inconsistencies, data quality issues, and data drift across multiple business systems.

The pipeline works with three source systems:

- **CRM**
- **Billing**
- **Analytics**

The solution follows the **Medallion Architecture**:

**Source Systems → Bronze → Silver → Gold → Monitoring & Alerts**

The project is implemented using **Databricks, Apache Spark, PySpark, SQL, and Delta Lake**.

---

## 🎯 Problem Statement

In a multi-system data environment, the same business information may be stored and processed independently across different systems.

This can lead to:

- Missing records
- Extra records
- Field-level mismatches
- Aggregation inconsistencies
- Volume changes
- Numeric distribution changes
- Categorical distribution changes
- Schema changes
- Data quality issues

Without centralized monitoring, these inconsistencies can remain undetected and affect downstream analytics and business decisions.

The objective of this project is to build a centralized monitoring pipeline that detects these issues and produces actionable data-health results.

---

## 🎯 Objectives

The project aims to:

- Ingest data from multiple source systems
- Store raw data using the Bronze layer
- Clean and validate data using the Silver layer
- Perform cross-system reconciliation
- Detect missing and inconsistent records
- Compare important business fields across systems
- Generate trust scores
- Detect volume drift
- Detect numeric drift
- Detect categorical drift
- Detect schema drift
- Generate an overall data-health status
- Generate persistent alert records for detected anomalies
- Store monitoring results as Delta tables for downstream consumption

---

# 🏗️ Architecture

The project follows the **Medallion Architecture**.

```text
                    SOURCE SYSTEMS
              ┌─────────┬─────────┬──────────┐
              │   CRM   │ Billing │ Analytics│
              └────┬────┴────┬────┴─────┬────┘
                   │         │          │
                   └─────────┼──────────┘
                             ▼
                    ┌────────────────┐
                    │  BRONZE LAYER  │
                    │   Raw Data     │
                    └───────┬────────┘
                            ▼
                    ┌────────────────┐
                    │  SILVER LAYER  │
                    │ Clean & Validate│
                    │ Reconciliation │
                    └───────┬────────┘
                            ▼
                    ┌────────────────┐
                    │   GOLD LAYER   │
                    │   Monitoring   │
                    │ Drift Detection│
                    │  Trust Scores  │
                    │    Alerts      │
                    └───────┬────────┘
                            ▼
                  ┌────────────────────┐
                  │ Business Monitoring│
                  │ & Investigation    │
                  └────────────────────┘
                  
# 🥉 Bronze Layer

The Bronze layer stores the raw source data with minimal transformation.

The three source datasets are:

-  CRM customer data
-  Billing transaction data
-  Analytics data

The raw datasets are loaded into Spark and persisted as Delta tables.

### Bronze Tables
```
workspace.bronze.crm
workspace.bronze.billing
workspace.bronze.analytics
```
The Bronze layer preserves the source data before applying cleaning and transformation logic.

---

# 🥈 Silver Layer

The Silver layer transforms the raw Bronze data into cleaned and validated datasets.

## Silver Layer Operations

The following operations are performed:

-  Schema inspection
-  Data type validation
-  Null-value analysis
-  Duplicate detection
-  Exact deduplication
-  Missing-value flagging
-  Data quality checks
-  Record-level validation
-  Cross-system reconciliation

### Silver Tables
```
workspace.silver.crm
workspace.silver.billing
workspace.silver.analytics
```
The Silver layer acts as the trusted data foundation for the Gold monitoring layer.

---

# 🔎 Cross-System Reconciliation

The pipeline compares data across CRM, Billing, and Analytics.

The reconciliation process identifies:

-  Customers present in one system but missing from another
-  Record-level inconsistencies
-  Field-level mismatches
-  Revenue mismatches
-  Aggregation inconsistencies

### Customer Reconciliation

The project identifies customers that exist in Billing but are missing from CRM.

Example:
```
Unique customers in Billing but missing in CRM: 1200
```
This helps identify cross-system record-level inconsistencies.

### Revenue Reconciliation

Billing revenue is compared against Analytics revenue to identify aggregation-level inconsistencies.

The project detected:
```
Total comparison rows: 912
Revenue mismatches:    912
Exact revenue matches: 0
```
These reconciliation results are used as part of the monitoring and trust-scoring process.

---

# 🧹 Data Quality Monitoring

The Silver layer performs multiple data-quality checks before the data is used for monitoring.

The checks include:

-  Duplicate records
-  Null values
-  Missing revenue/amount values
-  Invalid or unexpected values
-  Data-type validation
-  Record-count comparisons
-  Cross-system consistency

For example, the project performed duplicate analysis and null-value flagging before producing the Silver datasets.
```
## BLOCK 2
```
---

# 🥇 Gold Layer

The Gold layer contains business-ready monitoring and drift-detection outputs.

The final Gold layer contains **eight persistent Delta tables**:
```
workspace.gold.monitoring_summary
workspace.gold.trust_score
workspace.gold.volume_drift
workspace.gold.numeric_drift
workspace.gold.categorical_drift
workspace.gold.schema_drift
workspace.gold.final_drift_summary
workspace.gold.alerts
```
These tables provide structured monitoring outputs that can be consumed by dashboards, reporting systems, or future alerting workflows.

---

# 📊 Drift Detection

The project implements four types of drift detection:

1.  Volume Drift
2.  Numeric Drift
3.  Categorical Drift
4.  Schema Drift

---

## 1. Volume Drift

Volume drift measures changes in record counts between the relevant processing stages.

The configured thresholds are:

| Change | Status |
|---|---|
| Less than 5%        | Normal   |
| 5% to less than 10% | Warning  |
| 10% or more         | Critical |

The Billing dataset showed approximately **1.96% fewer records** after the Bronze-to-Silver transformation, which remains within the Normal threshold.

---

## 2. Numeric Drift

Numeric drift compares the distribution of Billing transaction amounts between a baseline period and a recent period.

### Time Periods

- **Baseline:** 2022–2023
- **Recent:** 2024 onward

The analysis considers:

-  Transaction count
-  Mean
-  Median
-  Standard deviation
-  Minimum
-  Maximum
-  25th percentile
-  75th percentile

### Numeric Drift Thresholds

| Mean Change | Status |
|---|---|
| Less than 10%        | Normal   |
| 10% to less than 20% | Warning  |
| 20% or more          | Critical |

### Result

The mean Billing transaction amount increased by **11.02%**.

Therefore:
```
Numeric Drift → Warning
```
This is the primary reason the Billing dataset receives an overall Warning status.

---

## 3. Categorical Drift

Categorical drift compares the distribution of Billing transaction statuses between the baseline and recent periods.

The statuses analyzed include:

- `completed`
- `failed`
- `pending`
- `refunded`

The change is measured in percentage points.

### Categorical Drift Thresholds

| Distribution Change | Status |
|---|---|
| Less than 5 percentage points       | Normal   |
| 5 to less than 10 percentage points | Warning  |
| 10 percentage points or more        | Critical |

### Result

The largest observed status distribution change was approximately **1.20 percentage points**.

Therefore:
```
Categorical Drift → Normal
```
---

## 4. Schema Drift

Schema drift detects structural changes in the dataset.

The implementation checks for:

-  Added columns
-  Removed columns
-  Data type changes

The Billing Silver dataset has six expected columns:
```
transaction_id
customer_id
amount
transaction_date
status
amount_missing
```
### Schema Drift Result
```
Total columns:       6
Changed columns:     0
Added columns:       0
Removed columns:     0
Type changes:        0
Schema Status:       Normal
```
Therefore:
```
Schema Drift → Normal
```
---

# 🏆 Trust Score

The Gold layer generates trust-score information based on the reconciliation and monitoring results.

The trust score provides a consolidated view of data consistency and quality across the monitored systems.

The results are persisted in:
```
workspace.gold.trust_score
```
This provides a foundation for downstream monitoring and data-health reporting.

---

# 🚨 Alerting

The pipeline converts detected **Warning** and **Critical** conditions into persistent alert records.

Each alert contains:

-  Dataset
-  Alert type
-  Severity
-  Message
-  Timestamp

Alerts are stored in:
```
workspace.gold.alerts
```
### Current Alert

The current monitoring run generated:
```
Dataset:    Billing
Alert Type: Numeric Drift
Severity:   Warning
```
Message:
```
Billing has numeric drift requiring investigation.
```
The alert is persisted as a Delta table for downstream monitoring and investigation.

> Note: The current implementation generates and persists alert records. External email, Teams, or other notification delivery is considered future scope.

---

# 📋 Final Data Health

The final monitoring layer combines the available monitoring dimensions into an overall health status.

The status logic is:
```
Critical
    ↓
If any evaluated drift dimension is Critical

Warning
    ↓
If no Critical issue exists but at least one dimension is Warning

Normal
    ↓
If all evaluated dimensions are Normal
```
Metrics that are not applicable to a particular dataset are marked as:
```
Not Evaluated
```
---

# 📈 Final Results

The final monitoring results are:

| Dataset | Volume Drift | Numeric Drift | Categorical Drift | Schema Drift | Overall Status |
|---|---|---|---|---|---|
| CRM                                                                         | Normal | Not Evaluated | Not Evaluated | Not Evaluated | Normal      |
| Billing                                                                     | Normal | Warning       | Normal        | Normal        | **Warning** |
| Analytics                                                                   | Normal | Not Evaluated | Not Evaluated | Not Evaluated | Normal      |

---

# 🔍 Key Findings

## Billing

The Billing dataset is classified as **Warning**.

The main reason is the **11.02% increase in mean transaction amount** between the baseline and recent periods.

Other Billing monitoring dimensions remained healthy:
```
Volume Drift       → Normal
Numeric Drift      → Warning
Categorical Drift  → Normal
Schema Drift       → Normal
Overall Status     → Warning
```
The system therefore generates a:
```
Billing → Numeric Drift → Warning
```
alert.

---

# 🗂️ Gold Monitoring Tables

The final Gold layer contains:

| Table | Purpose |
|---|---|
| `monitoring_summary`  | Consolidated monitoring information |
| `trust_score`         | Data consistency/trust metrics      |
| `volume_drift`        | Volume-change monitoring            |
| `numeric_drift`       | Numeric distribution monitoring     |
| `categorical_drift`   | Categorical distribution monitoring |
| `schema_drift`        | Schema-change monitoring            |
| `final_drift_summary` | Overall dataset health              |
| `alerts`              | Warning/Critical monitoring alerts  |

All eight tables are persistent Delta tables in:
```
workspace.gold
## BLOCK 3
```
---

# 🛠️ Technologies Used

- **Python**
- **PySpark**
- **Apache Spark**
- **Databricks**
- **Delta Lake**
- **SQL**
- **Medallion Architecture**

---

# 📁 Project Structure
```
Cross-System-Data-Drift/
│
├── README.md
│
├── Cross-System-Data-Drift.ipynb
│
└── screenshots/
    ├── bronze/
    ├── silver/
    └── gold/
```
The notebook contains the complete implementation of the Bronze, Silver, and Gold pipeline along with reconciliation, drift detection, trust scoring, final health classification, and alert generation.

---

# 🔮 Future Scope

The current implementation focuses on batch-based monitoring.

The following enhancements can be added in future versions:

### Near-Real-Time Monitoring

Implement **Spark Structured Streaming** to continuously monitor incoming data.
```
Streaming Source
      ↓
Spark Structured Streaming
      ↓
Bronze
      ↓
Silver
      ↓
Gold Monitoring
```
### External Notifications

Integrate alerts with:

-  Email
-  Microsoft Teams
-  Slack
-  Incident-management systems

### AI/ML-Based Anomaly Detection

Machine-learning models can be introduced to identify complex anomalies beyond fixed threshold rules.

Potential techniques include:

-  Statistical anomaly detection
-  Isolation Forest
-  Clustering
-  Time-series anomaly detection

### Automated Remediation

Future versions can automatically trigger corrective workflows when specific data-quality issues are detected.

### Generalized Schema Monitoring

Schema drift detection can be extended to continuously monitor all source systems rather than individual datasets.

### Monitoring Dashboard

The Gold tables can be connected to a dashboarding tool to provide:

-  Data-health overview
-  Trust scores
-  Drift trends
-  Active alerts
-  Historical monitoring results

---

# 🎓 Project Outcome

This project demonstrates an end-to-end **data engineering and data quality monitoring workflow** using Databricks and PySpark.

The implemented pipeline covers:
```
Multi-Source Data
        ↓
Data Ingestion
        ↓
Bronze Layer
        ↓
Data Cleaning & Validation
        ↓
Silver Layer
        ↓
Cross-System Reconciliation
        ↓
Trust Score
        ↓
Drift Detection
   ├── Volume
   ├── Numeric
   ├── Categorical
   └── Schema
        ↓
Final Data Health
        ↓
Alert Generation
        ↓
Gold Delta Tables
```
The final implementation provides a centralized foundation for identifying data inconsistencies and monitoring data health across multiple business systems.

---

# 📌 Implementation Status

| Capability | Status |
|---|---|
| Multi-source ingestion       | ✅ Implemented   |
| Bronze layer                 | ✅ Implemented   |
| Silver layer                 | ✅ Implemented   |
| Data quality checks          | ✅ Implemented   |
| Cross-system reconciliation  | ✅ Implemented   |
| Trust score                  | ✅ Implemented   |
| Volume drift                 | ✅ Implemented   |
| Numeric drift                | ✅ Implemented   |
| Categorical drift            | ✅ Implemented   |
| Schema drift                 | ✅ Implemented   |
| Final health classification  | ✅ Implemented   |
| Alert generation             | ✅ Implemented   |
| Persistent Gold Delta tables | ✅ Implemented   |
| Streaming monitoring         | 🔮 Future scope |
| External notifications       | 🔮 Future scope |
| AI/ML anomaly detection      | 🔮 Future scope |
| Automated remediation        | 🔮 Future scope |

---

# 👨‍💻 Project

**Project:** Cross-System Data Drift & Trust Monitoring Platform

**Platform:** Databricks

**Architecture:** Medallion Architecture

**Processing Engine:** Apache Spark / PySpark

**Storage Format:** Delta Lake

**Monitoring Layers:** Bronze → Silver → Gold

---

## Conclusion

The project demonstrates how Databricks and PySpark can be used to build a centralized data quality and drift monitoring solution across multiple business systems.

The complete workflow is:

**Data Ingestion → Data Quality → Reconciliation → Trust Scoring → Drift Detection → Data Health → Alert Generation**

The Gold layer provides persistent, structured monitoring outputs that can serve as the foundation for future dashboards, real-time monitoring, external notifications, and AI-powered anomaly detection.
