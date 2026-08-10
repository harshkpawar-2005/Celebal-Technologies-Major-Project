# Performance Summary

## 1. Overview

This document summarizes the execution results and monitoring outcomes of the **Cross-System Data Drift & Trust Monitoring Platform** implemented using Databricks, PySpark, Apache Spark, SQL, and Delta Lake.

The pipeline follows the Medallion Architecture:

**Source Systems → Bronze → Silver → Reconciliation → Gold Monitoring → Alerts**

The monitored source systems are:

- CRM
- Billing
- Analytics

The project focuses on data quality, cross-system reconciliation, volume monitoring, numeric drift, categorical drift, schema drift, trust scoring, final data-health classification, and alert generation.

---

## 2. Data Processing Summary

### Bronze Layer

The Bronze layer stores the raw source datasets as Delta tables.

| Dataset | Bronze Records |
|---|---:|
| CRM | 10,710 |
| Billing | 11,914 |
| Analytics | 912 |

Bronze tables:

- `workspace.bronze.crm`
- `workspace.bronze.billing`
- `workspace.bronze.analytics`

---

### Silver Layer

The Silver layer cleans and validates the Bronze datasets before monitoring and reconciliation.

| Dataset | Silver Records |
|---|---:|
| CRM | 10,500 |
| Billing | 11,680 |
| Analytics | 912 |

The Billing Silver validation produced:

- **11,680** Silver records
- **0** duplicate transaction IDs
- **232** missing `amount` values

The Silver layer also performs schema validation, null analysis, duplicate handling, data-quality flagging, and cross-system preparation.

---

## 3. Bronze-to-Silver Volume Results

Volume drift compares Bronze and Silver record counts.

| Dataset | Bronze Records | Silver Records | Difference | Change | Status |
|---|---:|---:|---:|---:|---|
| CRM | 10,710 | 10,500 | -210 | -1.96% | Normal |
| Billing | 11,914 | 11,680 | -234 | -1.96% | Normal |
| Analytics | 912 | 912 | 0 | 0.00% | Normal |

### Thresholds

| Volume Change | Status |
|---|---|
| Less than 5% | Normal |
| 5% to less than 10% | Warning |
| 10% or more | Critical |

All three datasets remained within the **Normal** volume threshold.

---

## 4. Cross-System Reconciliation

The reconciliation layer compares the cleaned Silver datasets across the business systems.

### Customer Reconciliation

The pipeline identified:

**1,200 unique customers present in Billing but missing from CRM.**

This demonstrates a record-level cross-system inconsistency that could affect customer-level reporting and downstream analytics.

### Revenue Reconciliation

The Billing and Analytics revenue comparison produced:

| Metric | Result |
|---|---:|
| Comparison rows | 912 |
| Revenue mismatches | 912 |
| Exact revenue matches | 0 |

The result indicates that all 912 comparison rows had a revenue mismatch under the implemented comparison logic.

---

## 5. Numeric Drift

Numeric drift was evaluated for Billing transaction amounts.

### Comparison Periods

- **Baseline:** 2022–2023
- **Recent:** 2024 onward

The analysis includes transaction count, mean, median, standard deviation, minimum, maximum, P25, and P75.

### Key Result

| Metric | Baseline | Recent |
|---|---:|---:|
| Mean transaction amount | 512.94 | 569.49 |
| Mean change | — | **11.02%** |

The configured numeric drift thresholds are:

| Mean Change | Status |
|---|---|
| Less than 10% | Normal |
| 10% to less than 20% | Warning |
| 20% or more | Critical |

Therefore:

**Numeric Drift → Warning**

The 11.02% increase in mean transaction amount is the primary reason Billing receives an overall Warning status.

---

## 6. Categorical Drift

Categorical drift was evaluated using the Billing transaction `status` field.

The monitored categories are:

- `completed`
- `failed`
- `pending`
- `refunded`

The largest observed distribution change was approximately:

**1.20 percentage points**

The configured categorical drift thresholds are:

| Distribution Change | Status |
|---|---|
| Less than 5 percentage points | Normal |
| 5 to less than 10 percentage points | Warning |
| 10 percentage points or more | Critical |

Therefore:

**Categorical Drift → Normal**

The Billing status distribution remained stable between the baseline and recent periods.

---

## 7. Schema Drift

Schema drift validates whether the expected Billing Silver schema has changed.

Expected columns:

- `transaction_id`
- `customer_id`
- `amount`
- `transaction_date`
- `status`
- `amount_missing`

### Result

| Metric | Result |
|---|---:|
| Total columns | 6 |
| Changed columns | 0 |
| Added columns | 0 |
| Removed columns | 0 |
| Type-changed columns | 0 |
| Schema status | **Normal** |

Therefore:

**Schema Drift → Normal**

No structural changes were detected.

---

## 8. Trust Score

The Gold layer generates a persistent `trust_score` table based on the implemented monitoring and reconciliation logic.

Table:

`workspace.gold.trust_score`

The Gold output contains **5 rows**.

The trust-score framework provides a consolidated measure that can be used for downstream data-health monitoring and decision-making.

---

## 9. Gold Monitoring Outputs

The final Gold layer contains the following persistent Delta tables:

| Gold Table | Rows |
|---|---:|
| `monitoring_summary` | 5 |
| `trust_score` | 5 |
| `volume_drift` | 3 |
| `numeric_drift` | 1 |
| `categorical_drift` | 4 |
| `schema_drift` | 1 |
| `final_drift_summary` | 3 |
| `alerts` | 1 |

All eight tables are persisted under:

`workspace.gold`

---

## 10. Final Data Health

The final monitoring layer combines the evaluated monitoring dimensions into an overall dataset health status.

| Dataset | Volume | Numeric | Categorical | Schema | Overall |
|---|---|---|---|---|---|
| CRM | Normal | Not Evaluated | Not Evaluated | Not Evaluated | **Normal** |
| Billing | Normal | Warning | Normal | Normal | **Warning** |
| Analytics | Normal | Not Evaluated | Not Evaluated | Not Evaluated | **Normal** |

### Status Logic

- **Critical** → if any evaluated monitoring dimension is Critical
- **Warning** → if no Critical issue exists but at least one evaluated dimension is Warning
- **Normal** → if all evaluated dimensions are Normal
- **Not Evaluated** → when a monitoring dimension is not applicable to the dataset

---

## 11. Alert Generation

The monitoring pipeline converts Warning and Critical conditions into persistent alert records.

The current execution generated:

| Dataset | Alert Type | Severity | Message |
|---|---|---|---|
| Billing | Numeric Drift | Warning | Billing has numeric drift requiring investigation. |

The alert is stored in:

`workspace.gold.alerts`

The current implementation persists the alert for downstream monitoring and investigation.

---

## 12. Key Findings

### Billing

Billing is the only dataset with an overall **Warning** status.

The reason is:

**11.02% increase in mean transaction amount**

Other evaluated Billing dimensions remained healthy:

- Volume Drift → **Normal**
- Numeric Drift → **Warning**
- Categorical Drift → **Normal**
- Schema Drift → **Normal**
- Overall Status → **Warning**

### Cross-System Consistency

The reconciliation stage identified:

- **1,200** Billing customers missing from CRM
- **912** Billing/Analytics revenue comparison rows
- **912** revenue mismatches

These results demonstrate that cross-system inconsistencies can exist even when individual pipeline quality checks remain healthy.

---

## 13. Execution and Performance Observations

The implementation was executed in Databricks using Apache Spark and PySpark.

The monitoring outputs are stored as Delta tables, allowing the results to be queried independently from the notebook Python session.

The completed Gold layer contains:

- 5 monitoring-summary rows
- 5 trust-score rows
- 3 volume-drift rows
- 1 numeric-drift row
- 4 categorical-drift rows
- 1 schema-drift row
- 3 final-health rows
- 1 alert row

The project was implemented as a batch monitoring workflow.

### Performance Note

No formal end-to-end benchmark was performed for large-scale production workloads. Therefore, the project does not claim a specific throughput or latency SLA.

The current implementation is intended as a functional monitoring pipeline and foundation for future optimization and production-scale testing.

---

## 14. Monitoring Coverage

| Capability | Result |
|---|---|
| Multi-source ingestion | Implemented |
| Bronze Delta storage | Implemented |
| Silver data cleaning | Implemented |
| Data-quality validation | Implemented |
| Cross-system reconciliation | Implemented |
| Trust-score generation | Implemented |
| Volume drift | Implemented |
| Numeric drift | Implemented |
| Categorical drift | Implemented |
| Schema drift | Implemented |
| Final data-health classification | Implemented |
| Persistent alert generation | Implemented |

---

## 15. Future Performance Improvements

For production-scale deployment, the following improvements can be considered:

### Incremental Processing

Process only newly arrived or changed records instead of recomputing the entire dataset.

### Partitioning

Partition large Delta tables using appropriate business or date columns to reduce scan costs.

### Delta Optimization

Use Delta Lake optimization techniques such as compaction and appropriate clustering strategies when data volume increases.

### Streaming

Extend the batch workflow using Spark Structured Streaming for continuously arriving data.

### Monitoring Dashboard

Connect the Gold tables to a dashboard to visualize:

- Data-health status
- Trust scores
- Drift trends
- Active alerts
- Historical monitoring results

### Advanced Anomaly Detection

Replace or complement fixed thresholds with statistical or machine-learning based anomaly detection for more adaptive monitoring.

---

## 16. Conclusion

The completed pipeline successfully demonstrates an end-to-end data engineering and monitoring workflow:

**Multi-Source Data → Bronze → Silver → Reconciliation → Gold Monitoring → Drift Detection → Final Health → Alerts**

The most significant observed issue is the **11.02% numeric drift in Billing transaction amounts**, which correctly results in a **Warning** classification and a persistent alert.

At the same time, Billing volume, categorical distribution, and schema remain within normal thresholds.

The Gold layer provides persistent Delta-based monitoring outputs that can serve as the foundation for future dashboards, streaming monitoring, external notifications, and advanced anomaly detection.
