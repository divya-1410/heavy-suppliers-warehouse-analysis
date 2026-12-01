# Week 10 – Business Analytics, Customer Insights and Anomaly Detection

## Project Overview

Week 10 focuses on validating business and operational KPIs, presenting supply chain performance through analytical dashboards, understanding customer behaviour, and investigating unusual inventory movement patterns.

The work is divided into two parts:

- **Part 1 – KPI Validation and Business Analytics Dashboard**
- **Part 2 – Customer Insights and Anomaly Detection**

Together, these activities aim to provide a clearer understanding of business performance, warehouse operations, supplier performance, customer behaviour, and potential operational risks.

---

## Part 1 – KPI Validation and Business Analytics Dashboard

### Objectives

- Validate key performance indicators across product, inventory, warehouse, and supplier operations.
- Analyse product sales, revenue, and order performance.
- Evaluate inventory health and stock status.
- Examine warehouse movement and throughput.
- Assess supplier purchasing contribution and delivery performance.
- Present the findings through interactive-style HTML dashboards and Power BI-ready datasets.

### Key Deliverables

**Dashboard files**
- `CadetX_Week10_Analytics_Dashboard.html`
- `CadetX_Week10_Final_Professional_Dashboard.html`

**KPI validation datasets**
- `Product_KPI_Validation.csv`
- `Inventory_KPI_Validation.csv`
- `Warehouse_KPI_Validation.csv`
- `Supplier_KPI_Validation.csv`
- `KPI_Summary.csv`

**Power BI datasets**
- `PowerBI_Product.csv`
- `PowerBI_Warehouse.csv`
- `PowerBI_Supplier.csv`

**Summary workbook**
- `Week10_KPI_Summary.xlsx`

### Key Findings

| KPI | Reported Result |
|---|---:|
| Total product revenue | 25,447,390,000 LKR |
| Total quantity sold | 1,368,534 units |
| Total products analysed | 30 |
| Total current stock | 19,303,270 units |
| Overstock product-branch combinations | 180 |
| Understock product-branch combinations | 0 |
| Warehouse IN quantity | 20,397,795 units |
| Warehouse OUT quantity | 1,124,832 units |
| Total warehouse throughput | 21,522,627 units |
| Supplier on-time rate | 72.47% |
| Supplier late rate | 13.61% |

**Inventory data-quality observation:** All 180 product-branch combinations were classified as overstock based on the supplied current-stock and maximum-stock fields. This result requires caution because the current-stock values show a significant data-quality issue and should not be treated as a reliable representation of physical inventory.

---

## Part 2 – Customer Insights and Anomaly Detection

### Objectives

- Develop customer analytics insights using previously completed customer segmentation and retention analysis.
- Examine customer cohort behaviour and retention patterns.
- Investigate inventory movements for unusual patterns.
- Identify potential stock adjustments and operational risks.
- Validate ledger consistency and distinguish genuine anomalies from data-quality issues.
- Document the methodology, evidence, limitations, and findings.

### Customer Insights

The customer analysis uses the previously developed customer segmentation, RFM analysis, retention indicators, and cohort information.

Key customer-level context from the earlier analysis:

| Metric | Result |
|---|---:|
| Total customers | 500 |
| Distinct orders | 20,000 |
| Delivered orders | 18,033 |
| Cancelled orders | 1,967 |
| Potential at-risk customers | 134 (26.8%) |

The 134 potential at-risk customers were identified using a purchase-gap indicator. This is a risk-screening measure and does not confirm that these customers have permanently churned.

The cohort analysis was interpreted cautiously because the original cohort calculation logic was unavailable. Blank future-period values were treated as unavailable observations rather than zero retention.

### Inventory Movement Analysis

The stock ledger was examined to identify unusual movement patterns and assess the consistency of recorded inventory balances.

**Key findings:**

- 237,230 inventory movement records analysed.
- 30 products across 6 branches.
- 180 product-branch combinations.
- 2,454 adjustment movements identified.
- No duplicate movement IDs or exact duplicate records found.
- No movement-type and reference-type mismatches found.
- All recorded IN and OUT movements with an available previous balance reconciled with their expected balance changes.
- 2,441 adjustments with an available previous balance reconciled in absolute balance magnitude.
- 13 first movements in product-branch sequences could not be independently reconciled because an opening balance was unavailable.

### Adjustment Analysis

| Indicator | Result |
|---|---:|
| Total adjustment movements | 2,454 |
| Positive adjustments | 1,219 |
| Negative adjustments | 1,222 |
| Unclassified first movements | 13 |
| Positive adjustment quantity | 33,269 units |
| Negative adjustment quantity | 33,300 units |
| Net classified adjustment quantity | -31 units |

Some product-branch combinations contained multiple negative adjustments on the same date. These clusters were documented for further investigation.

**Important interpretation:** Negative adjustments represent downward inventory balance corrections. They do not independently establish theft, damage, or confirmed stock shrinkage. Physical stock-count records, adjustment reason codes, approvals, and supporting documents would be required to establish the underlying cause.

### Part 2 Deliverables

**Customer Insights**
- `cohort_interpretation_notes.csv`
- `cohort_size_inference.csv`
- `week8_customer_context.csv`

**Inventory Movement Analysis**
- `ledger_integrity_checks.csv`
- `movement_type_summary.csv`
- `branch_adjustment_summary.csv`
- `product_adjustment_summary.csv`
- `monthly_adjustment_summary.csv`
- `same_day_adjustment_clusters.csv`
- `adjustment_kpis.csv`
- `SOURCE_DATA_NOTE.md`

**Documentation**
- `Methodology_and_Definitions.md`
- `Sprint_Notes_Week-10.md`

**Reports**
- `Week10_Findings_Report.docx`
- `Week10_Analysis_Workbook.xlsx`

---

## Methodology

The Week 10 analysis combines KPI validation, descriptive analytics, data-quality checks, customer segmentation interpretation, and inventory movement reconciliation.

The main activities include:

1. Reviewing and validating the supplied business KPI datasets.
2. Summarising product, inventory, warehouse, and supplier performance.
3. Preparing dashboard-ready datasets and business analytics dashboards.
4. Reviewing customer segmentation, retention, and cohort information.
5. Checking stock ledger records for missing values, duplicate records, invalid movement types, and chronological inconsistencies.
6. Comparing running-balance changes with expected movement quantities.
7. Analysing adjustment movements by type, product, branch, and date.
8. Documenting unusual patterns and distinguishing verified inconsistencies from observations requiring further investigation.

---

## Data Limitations and Interpretation

- Inventory current-stock values show significant inconsistencies with maximum-stock values. Inventory conclusions based on these fields should therefore be treated cautiously.
- The original cohort calculation logic was unavailable, so cohort percentages were not assumed to represent conventional cumulative retention.
- The first movement for each product-branch sequence lacks a preceding ledger balance, limiting independent reconciliation.
- Adjustment movements alone cannot establish the reason for inventory loss or correction.
- Potential customer churn and operational risks are indicators for further review, not confirmed outcomes.
- KPI units and currency labels are reported as provided in the submitted source files and should be checked for consistency before external financial interpretation.

---

## Overall Conclusion

Week 10 brings together business KPI validation, dashboard preparation, customer analytics, and inventory anomaly investigation.

Part 1 provides a consolidated view of product, inventory, warehouse, and supplier performance through validated KPI datasets and dashboards.

Part 2 extends the analysis into customer behaviour and inventory movement integrity. The stock ledger passed the major checks performed, while adjustment clusters and inventory data-quality concerns were documented for further investigation.

The combined findings provide a foundation for better business monitoring, customer understanding, operational review, and data-driven decision-making.

---

**Week:** 10  
**Project:** Heavy Suppliers Warehouse Analysis  
**Team:** Divya Gupta, Peter Joy Edet, Mohamed Risleen Afrina
