# Heavy Suppliers Warehouse Analysis
### A 12-Week Collaborative Data Analytics & Business Intelligence Project

**Project Status:** Completed  
**Project Duration:** 12 Weeks  
**Domain:** Supply Chain, Procurement, Inventory & Warehouse Analytics

---

## Project Overview

The **Heavy Suppliers Warehouse Analysis** is a collaborative 12-week Data Analytics and Business Intelligence project focused on analysing warehouse operations and business processes using multiple interconnected datasets.

The project explores purchasing, sales, inventory, suppliers, products, warehouse operations, invoices, payments, customer behaviour and related business activities.

The objective was to transform raw operational data into structured, validated and meaningful insights that support better business understanding and decision-making.

Across twelve weeks, the project progressed through data exploration, profiling, integration, validation, inventory and warehouse analytics, supplier performance analysis, customer segmentation, demand forecasting, KPI validation, dashboard development and final project consolidation.

## Project Objectives

- Explore and understand the available warehouse datasets.
- Perform data profiling and data quality assessment.
- Identify primary keys, foreign keys and relationships between datasets.
- Clean, prepare and integrate relevant datasets.
- Validate data consistency and document discrepancies.
- Develop meaningful business and operational KPIs.
- Analyse purchasing, sales, inventory and warehouse performance.
- Evaluate supplier reliability and procurement concentration.
- Analyse customer purchasing behaviour and retention indicators.
- Apply demand forecasting techniques.
- Create dashboards and visualisations to communicate findings.
- Develop evidence-based business recommendations.
- Maintain structured weekly documentation and project deliverables.

## Team Members

- Divya Gupta
- Peter Joy Edet
- Mohammed Risleen Afrina

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Python | Data processing, analysis and calculations |
| Pandas | Data manipulation and integration |
| Power BI | Dashboard development and visualisation |
| CSV | Structured datasets and analytical outputs |
| Microsoft Excel | Data inspection, validation and reporting |
| GitHub | Version control, collaboration and documentation |

---

# Weekly Project Progress

## Week 01 – Dataset Exploration and Profiling

The first week focused on understanding the available warehouse datasets and examining their structure.

**Activities:**
- Explored the available warehouse datasets.
- Examined table structures and column information.
- Analysed data types and dataset characteristics.
- Identified potential primary and foreign keys.
- Investigated relationships between tables.
- Performed initial data quality assessments.

**Deliverable:** Initial dataset exploration and profiling documentation.

[View Week 01](./week-01/)

## Week 02 – Data Integration

Week 02 focused on integrating relevant datasets and preparing structured outputs for subsequent analysis.

**Activities:**
- Integrated relevant purchasing, sales and inventory datasets.
- Prepared integrated purchase order, sales order and stock inventory datasets.
- Organised integrated outputs for further analysis.
- Examined missing values and data consistency during integration.

**Integrated datasets:**
- `purchase_orders_integrated.csv`
- `sales_orders_integrated.csv`
- `stock_inventory_integrated.csv`

**Important finding:**

Missing `received_date` values in the examined purchase order records were associated with cancelled purchase orders and delivery status marked as `Not Received`. These were treated as conditionally valid missing values rather than being arbitrarily filled or removed.

**Deliverable:** Integrated datasets and data integration documentation.

[View Week 02](./week-02/)

## Week 03 – Data Validation and Documentation

Week 03 continued the validation and documentation of integrated datasets.

**Activities:**
- Performed validation checks on prepared datasets.
- Documented data inconsistencies and validation observations.
- Prepared data dictionaries to explain dataset fields.
- Organised validation reports and supporting documentation.
- Carried forward unresolved discrepancies for subsequent review.

**Deliverables:**
- Integrated datasets.
- Validation reports and summaries.
- Data dictionary.
- Validation workbook.
- Week 03 sprint notes.

[View Week 03](./week-03/)

## Week 04 – Product Performance Analysis

Week 04 focused on examining product-level sales performance and identifying important business patterns.

**Activities:**
- Analysed sales order and sales line information.
- Examined product-wise sales performance.
- Compared revenue contributions across products.
- Evaluated branch-wise and category-wise sales performance.
- Identified high-performing products and categories.
- Reviewed delivered-sales outputs and analytical scope.
- Documented findings and supporting reports.

**Key findings:**
- P015 Engine Block EB-600 was identified as the highest-revenue product in the documented product analysis.
- CHN001 was identified as the highest-revenue branch.
- Engine was identified as the highest-revenue product category.

**Deliverable:** Product performance analysis, supporting outputs and analytical documentation.

[View Week 04](./week-04/)

## Week 05 – Inventory Analysis and Dashboard Development

Week 05 focused on examining inventory-related information and developing analytical outputs to understand stock conditions and inventory performance.

**Activities:**
- Conducted inventory analysis.
- Examined stock health and related indicators.
- Performed inventory valuation analysis.
- Analysed inventory turnover.
- Prepared multiple analytical CSV outputs.
- Developed and organised dashboard materials.
- Documented assumptions and provisional findings.

**Deliverables:**
- Inventory analysis workbook.
- Eight analytical CSV outputs.
- Dashboard materials.
- Week 05 README and sprint notes.

**Data note:** Stock-health, valuation and turnover results were treated as provisional pending further validation.

[View Week 05](./week-05/)

## Week 06 – Warehouse Operations and Efficiency

Week 06 focused on warehouse capacity, space utilisation, inventory distribution, throughput and operational efficiency across six branches.

### Warehouse Capacity Analysis

| Branch | Capacity (sq. ft.) |
|---|---:|
| Delhi Central | 45,230 |
| Pune Distribution | 38,750 |
| Chennai South Hub | 41,890 |
| Hyderabad Logistics | 36,210 |
| Kolkata East Depot | 29,880 |
| Ahmedabad West Hub | 34,120 |
| **Total** | **226,080** |

Delhi Central recorded the highest capacity, while Kolkata East Depot recorded the lowest.

### Inventory and Product Analysis

- Analysed 180 inventory records covering 30 products across six branches.
- Found no duplicate product–branch combinations.
- Identified that all 180 records had `current_stock` greater than `max_stock`, requiring further source-data validation.
- Examined dimensions for all 30 products.
- Calculated individual geometric volume estimates ranging from 0.000256 m³ to 0.728 m³.

### Space Utilisation

Actual warehouse space utilisation could not be calculated because occupied floor area, usable storage volume, storage configuration and reliable stock measurements were unavailable.

The limitation was documented instead of reporting unsupported utilisation percentages.

### Throughput and Operational Efficiency

| Movement Type | Transactions | Quantity |
|---|---:|---:|
| Inbound | 127,611 | 20,397,795 |
| Outbound | 107,165 | 1,124,832 |
| Adjustments | 2,454 | — |

Combined inbound and outbound quantity: **21,522,627**.

Additional analysis included:
- Branch-wise throughput comparisons.
- Monthly and yearly throughput trends.
- Product-wise movement summaries.
- Product–branch activity comparisons.
- Warehouse operational profiles.

Chennai South Hub recorded the highest reported branch throughput at 3,692,804, while Ahmedabad West Hub recorded the lowest at 3,539,666.

**Data limitations:**

The available stock ledger contained 998 transactions covering one product at one branch. Therefore, it could not independently validate movement across all products and warehouses.

Dashboard transaction KPI cards also required reconciliation with CSV transaction summaries.

**Deliverables:**
- Capacity and space utilisation report.
- Branch capacity summary.
- Inventory validation results.
- Product dimension summary.
- Throughput and movement summaries.
- Warehouse operational profile.
- Product–branch activity analysis.
- Power BI dashboard and screenshot.
- Week 06 documentation.

[View Week 06](./week-06/)

## Week 07 – Supplier Risk and Diversification Analysis

Week 07 focused on supplier performance, delivery reliability, procurement concentration and supplier-related risks.

**Activities:**
- Evaluated supplier delivery performance.
- Analysed early, on-time and late purchase order receipts.
- Examined supplier reliability and lead times.
- Compared supplier procurement contributions.
- Evaluated supplier concentration using the Herfindahl-Hirschman Index (HHI).
- Identified suppliers requiring additional performance monitoring.
- Documented supplier risk and diversification insights.

**Key findings:**
- 21,630 received purchase orders were included in the reconciled delivery analysis.
- Strict on-time delivery rate: 80.41%.
- Early-or-on-time delivery rate: 84.90%.
- Late delivery rate: 15.10%.
- Supplier concentration HHI: approximately 1,250.46.
- Largest individual supplier contribution: approximately 12.90%.

**Deliverable:** Supplier risk, delivery performance and procurement diversification analysis.

[View Week 07](./week-07/)

## Week 08 – Customer Value, Retention and Churn Indicators

Week 08 focused on understanding customer purchasing behaviour, historical customer value, repeat purchases and customer segmentation.

**Activities:**
- Analysed customer purchasing patterns.
- Examined repeat purchase behaviour.
- Evaluated historical customer value.
- Applied Recency, Frequency and Monetary (RFM) analysis.
- Segmented customers based on purchasing behaviour.
- Identified historical customer inactivity indicators.
- Examined customer retention and churn-related indicators.

### RFM Customer Segmentation

The analysis covered 500 customers across seven segments.

| Customer Segment | Customers |
|---|---:|
| At Risk – Low Recency | 118 |
| Hibernating Customers | 82 |
| Potential Loyalists | 70 |
| Champions | 68 |
| Loyal Customers | 67 |
| Other Customers | 58 |
| Recent Customers | 37 |
| **Total** | **500** |

Additional observations:
- 500 customers were classified as repeat customers within the analysed dataset and observation period.
- 100 customers were identified as high-value customers using the documented 80th-percentile threshold.
- A separate purchase-interval heuristic flagged 134 potentially at-risk customers.

**Important note:** RFM at-risk customers and purchase-gap heuristic flags are separate classifications. Historical inactivity indicators do not establish confirmed customer churn.

**Deliverable:** Customer value, repeat purchase, retention indicators and RFM segmentation analysis.

[View Week 08](./week-08/)

## Week 09 – Demand Forecasting and Replenishment Analysis

Week 09 focused on analysing historical demand patterns and evaluating forecasting methods to support inventory planning.

**Activities:**
- Examined historical demand patterns.
- Prepared product–branch demand data.
- Evaluated forecasting approaches.
- Compared model performance using forecasting error metrics.
- Reviewed forecast accuracy.
- Generated a historical 13-week demand forecast.
- Identified product–branch combinations requiring reorder-policy review.

**Key findings:**
- Exponential Smoothing was documented as the best-performing overall method in the evaluated exercise.
- Pooled WAPE: approximately 40.02%.
- Historical 13-week forecast total: approximately 48,531.91 units.
- 179 out of 180 product–branch combinations were flagged for reorder-policy review.

**Important note:** These are historical analytical results, not live demand predictions. Reorder-review flags are indicators for investigation and do not confirm stockouts or automatic purchase requirements.

**Deliverable:** Demand forecasting analysis, model evaluation and replenishment insights.

[View Week 09](./week-09/)

## Week 10 – KPI Validation and Business Analytics Dashboard

Week 10 focused on validating business KPIs and consolidating analytical results into dashboard-oriented outputs.

**Activities:**
- Reviewed KPI calculation methods.
- Examined product and supplier performance metrics.
- Validated key business indicators.
- Compared reported values across analytical outputs.
- Organised KPI validation datasets.
- Prepared business analytics dashboard materials.
- Documented inconsistencies and calculation considerations.

**Key areas reviewed:**
- Product sales value.
- Supplier delivery performance.
- Inventory valuation.
- Stock quantities.
- Business performance indicators.

**Important note:** Differences in revenue scope, supplier delivery definitions and inventory figures were documented for further reconciliation rather than silently treated as resolved.

**Deliverable:** KPI validation outputs, business analytics dashboard materials and supporting documentation.

[View Week 10](./week-10/)

## Week 11 – Advanced Analytics and Final KPI Review

Week 11 continued the review and consolidation of analytical outputs, with particular attention to customer and supplier insights, KPI consistency and dashboard-related reporting.

**Activities:**
- Reviewed customer segmentation and purchasing insights.
- Examined supplier performance indicators.
- Continued KPI reconciliation.
- Reviewed inventory and business performance figures.
- Identified inconsistencies between previously reported metrics.
- Organised analytical findings and supporting documentation.
- Prepared outstanding observations for final project consolidation.

**Key validation consideration:**

The supplier delivery figures were reviewed to distinguish strict on-time delivery from early-or-on-time delivery. The reconciled strict on-time rate was 80.41%, while 84.90% represented early-or-on-time delivery.

**Deliverable:** Consolidated analytical outputs, KPI review observations and supporting project documentation.

[View Week 11](./week-11/)

## Week 12 – Final Project Consolidation and Submission

Week 12 marked the final phase of the twelve-week project.

The objective was to bring together the work completed throughout the project, review important KPIs, document findings and limitations, prepare business recommendations and complete the final submission.

**Activities:**
- Consolidated project objectives, methodology and analytical findings.
- Reviewed and validated important business KPIs.
- Reconciled supplier delivery performance definitions.
- Documented unresolved sales, inventory and warehouse data limitations.
- Prepared the final project report.
- Consolidated business recommendations.
- Prepared the final project presentation.
- Organised final project documentation.
- Completed the final GitHub submission.

**Final deliverables:**
- `Final_Project_Report.docx`
- `Final_KPI_Validation.xlsx`
- `Business_Recommendations.md`
- `Final_Project_Presentation.pptx`
- Week 12 project documentation.

**Final outcome:** The twelve-week project was completed and the final repository link was submitted.

[View Week 12](./week-12/)

---

# Consolidated Project Findings

The project brought together twelve source tables containing approximately 618,055 documented records.

| Project Metric | Result |
|---|---:|
| Total documented records | 618,055 |
| Source tables | 12 |
| Branches | 6 |
| Suppliers | 8 |
| Products | 30 |
| Customers | 500 |
| Received purchase orders in supplier delivery analysis | 21,630 |
| Strict supplier on-time delivery | 80.41% |
| Early-or-on-time delivery | 84.90% |
| Supplier concentration HHI | 1,250.46 |
| Inventory product–branch combinations | 180 |
| Stock-ledger mismatches | 14 |
| RFM customer segments | 7 |
| RFM at-risk customers | 118 |
| Historical pooled forecast WAPE | 40.02% |
| Historical 13-week forecast | 48,531.91 units |
| Reorder-policy review flags | 179 |

*These figures reflect documented analytical outputs. Provisional and historical metrics should be interpreted with the limitations recorded in the relevant weekly documentation.*

---

# Key Business Recommendations

Based on the consolidated analytical findings, the project identified the following opportunities for improvement:

1. **KPI Governance:** Establish standard KPI definitions, calculation methods and validation procedures.
2. **Supplier Management:** Monitor strict on-time delivery, supplier reliability, lead times and procurement concentration.
3. **Inventory Accuracy:** Investigate stock-ledger mismatches and review stock-limit indicators.
4. **Warehouse Management:** Capture occupied-space and usable-volume measurements to enable reliable utilisation reporting.
5. **Customer Retention:** Use RFM segmentation to guide targeted customer engagement.
6. **Demand Planning:** Improve forecasting through updated data, regular model evaluation and reviewed replenishment policies.
7. **Data Quality:** Introduce automated validation and reconciliation procedures.

---

# Project Limitations

The project documented several limitations that should be considered when interpreting the results:

- Sales currency and revenue scope require further confirmation.
- Inventory master and stock-ledger values contain inconsistencies.
- Warehouse space utilisation could not be reliably calculated because occupied-space and usable-volume measurements were unavailable.
- Historical customer classifications do not establish confirmed customer churn.
- Forecasting results represent historical analytical exercises rather than live demand predictions.
- Some KPI differences require further source-level reconciliation.

These limitations were documented to maintain transparency and avoid unsupported business conclusions.

---

# Project Repository Structure

```text
heavy-suppliers-warehouse-analysis/
│
├── cleaned_data/
│
├── power-bi/
│
├── week-01/
├── week-02/
├── week-03/
├── week-04/
├── week-05/
├── week-06/
├── week-07/
├── week-08/
├── week-09/
├── week-10/
├── week-11/
├── week-12/
│
├── README.md
└── .gitattributes
```

Each weekly folder contains its respective analysis files, datasets, reports, dashboards, sprint notes and supporting documentation, where applicable.

---

# Documentation and Collaboration

GitHub served as the central platform for maintaining weekly deliverables, organising datasets, documenting analytical findings and tracking project progress.

The project followed a collaborative weekly workflow supported by sprint documentation, task distribution, analytical reviews and shared project deliverables.

## Team Responsibilities

| Team Member | Project Responsibility |
|---|---|
| Divya Gupta | Data analysis and final project consolidation |
| Peter Joy Edet | Final project validation |
| Mohammed Risleen Afrina | Scrum Master and sprint documentation |

---

# Final Project Status

**Project:** Heavy Suppliers Warehouse Analysis  
**Duration:** 12 Weeks  
**Current Progress:** Completed  
**Final Phase:** Week 12 – Final Project Consolidation  
**Submission Status:** Submitted

**GitHub Repository:**  
https://github.com/divya-1410/heavy-suppliers-warehouse-analysis

---

## Project Completion

The Heavy Suppliers Warehouse Analysis project successfully concluded its twelve-week collaborative analytical journey.

From initial dataset exploration and integration to supplier evaluation, inventory analysis, customer segmentation, demand forecasting, KPI validation and final project consolidation, the programme brought together multiple areas of business intelligence and data analytics.

The completed work demonstrates the importance of structured data preparation, transparent validation, analytical thinking and evidence-based decision-making.

**12 Weeks. One Team. One Complete Journey.**

**End of Project – CadetX.**
