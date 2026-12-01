# Part 2 – Customer Insights and Anomaly Detection

## Overview

This part of Week 10 focuses on understanding customer behaviour and investigating inventory movement patterns to identify unusual activities, potential operational risks, and data-integrity issues.

The analysis combines previously developed customer analytics with a detailed investigation of the stock ledger.

## Objectives

- Develop and refine customer analytics insights.
- Examine customer segmentation, retention, and cohort behaviour.
- Analyse inventory movements for unusual patterns.
- Investigate stock adjustments and potential operational risks.
- Validate stock ledger consistency.
- Distinguish genuine anomalies from data errors or expected operational variations.
- Document the investigation methodology and supporting evidence.

## Project Structure

### 1. Customer Insights

This section contains customer-level analysis and supporting datasets.

| File | Description |
|---|---|
| `cohort_interpretation_notes.csv` | Interpretation and limitations of cohort retention data |
| `cohort_size_inference.csv` | Exploratory cohort-size estimates, clearly marked as unverified |
| `week8_customer_context.csv` | Customer analytics context from the previous customer analysis |

### 2. Inventory Movement Analysis

This section contains the stock ledger investigation and supporting analytical outputs.

| File | Description |
|---|---|
| `ledger_integrity_checks.csv` | Stock ledger integrity and reconciliation checks |
| `movement_type_summary.csv` | Summary of inventory movements by type |
| `branch_adjustment_summary.csv` | Adjustment analysis by branch |
| `product_adjustment_summary.csv` | Adjustment analysis by product |
| `monthly_adjustment_summary.csv` | Monthly adjustment trends |
| `same_day_adjustment_clusters.csv` | Multiple adjustment movements occurring on the same product-branch-date |
| `adjustment_kpis.csv` | Consolidated adjustment indicators |
| `SOURCE_DATA_NOTE.md` | Notes about the source stock ledger |

### 3. Documentation

- `Methodology_and_Definitions.md`
- `Sprint_Notes_Week-10.md`

These documents describe the investigation approach, definitions, limitations, and project activities.

### 4. Reports

- `Week10_Findings_Report.docx`
- `Week10_Analysis_Workbook.xlsx`

These provide the consolidated findings and supporting analytical tables.

## Customer Insights – Key Findings

The earlier customer analysis provides the following context:

| Metric | Result |
|---|---:|
| Total customers | 500 |
| Distinct orders | 20,000 |
| Delivered orders | 18,033 |
| Cancelled orders | 1,967 |
| Potential at-risk customers | 134 |
| Potential at-risk customer share | 26.8% |

The at-risk indicator is based on purchase-gap analysis and should not be interpreted as confirmed customer churn.

Cohort data was interpreted cautiously because the original calculation logic was unavailable. Blank future-period values were treated as unavailable observations rather than zero retention.

## Inventory Movement Investigation

The stock ledger contained:

- 237,230 movement records.
- 30 products.
- 6 branches.
- 180 product-branch combinations.
- 2,454 adjustment movements.

### Ledger Integrity Findings

- No duplicate movement IDs were identified.
- No exact duplicate records were identified.
- No movement-type and reference-type mismatches were found.
- All quantities were positive.
- No negative running balances were identified.
- All movement dates were successfully parsed.
- IN and OUT movements with available previous balances reconciled with their expected balance changes.
- 2,441 adjustments with available previous balances reconciled in absolute balance magnitude.
- 13 first movements could not be independently reconciled because a preceding opening balance was unavailable.

## Adjustment Analysis

| Indicator | Result |
|---|---:|
| Total adjustments | 2,454 |
| Positive adjustments | 1,219 |
| Negative adjustments | 1,222 |
| Unclassified first movements | 13 |
| Positive adjustment quantity | 33,269 units |
| Negative adjustment quantity | 33,300 units |
| Net classified adjustment quantity | -31 units |

Multiple negative adjustments on the same date were identified for certain product-branch combinations and documented for further review.

### Important Interpretation

Negative inventory adjustments indicate downward corrections in recorded inventory balances. They do not independently prove theft, damage, or confirmed stock shrinkage.

Further investigation would require physical stock-count records, adjustment reason codes, approval records, and supporting operational documents.

## Methodology

1. Review customer segmentation, retention, and cohort information.
2. Examine the stock ledger structure and validate its records.
3. Check for missing values, duplicate records, invalid movement types, and date inconsistencies.
4. Calculate balance changes within each product-branch sequence.
5. Compare expected movement quantities with recorded balance changes.
6. Analyse adjustment movements by type, branch, product, and date.
7. Identify unusual adjustment clusters.
8. Document findings, evidence, limitations, and areas requiring further investigation.

## Limitations

- Customer cohort calculations could not be independently reconstructed because the original calculation logic was unavailable.
- First movements in product-branch sequences lacked opening balances.
- Adjustment reason codes and physical stock-count evidence were not available.
- Potential customer churn and inventory risks are indicators for investigation, not confirmed outcomes.

## Conclusion

Part 2 combines customer behaviour analysis with inventory movement anomaly investigation.

The customer analysis provides insight into customer activity and potential retention risks, while the stock ledger investigation evaluates the consistency of recorded movements and identifies adjustment patterns requiring further review.

The findings support better customer monitoring, inventory control, and operational decision-making.

**Project:** Heavy Suppliers Warehouse Analysis  
**Week:** 10  
**Part:** 2 – Customer Insights and Anomaly Detection
