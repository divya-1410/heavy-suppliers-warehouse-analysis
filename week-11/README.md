# Week 11 – Strategy and Recommendations

## Project Overview

Week 11 focuses on translating the analytical findings from previous project weeks into practical, evidence-based business recommendations.

The work brings together inventory and warehouse performance, product demand, forecasting, supplier reliability, customer behaviour, and operational risk analysis.

The objective is to identify improvement opportunities, prioritise proposed actions, connect recommendations with relevant KPIs, and document the assumptions and limitations behind each recommendation.

The week is divided into two parts:

- **Part 1 – Operational and Inventory Strategy**
- **Part 2 – Supplier and Customer Strategy**

---

# Part 1 – Operational and Inventory Strategy

## Objectives

- Translate validated product and inventory findings into inventory optimisation strategies.
- Develop warehouse improvement recommendations using operational analysis.
- Identify potential cost-reduction opportunities.
- Prioritise recommendations according to evidence, impact, and feasibility.
- Document assumptions and limitations.

## Analysis Scope

The analysis combines:
- Week 10 product and inventory KPI validation.
- Product sales and inventory-value analysis.
- Week 9 demand profiles and forecasting outputs.
- Week 10 inventory movement and adjustment analysis.
- Warehouse operational movement indicators.

## Key Findings

### 1. Inventory Position and Data Quality

- 180 product-branch records covering 30 products and 6 branches.
- Reported current stock: 19,303,266 units.
- Reported maximum stock: 57,916 units.
- All 180 records were mechanically classified as overstock.
- Current stock was approximately 177.4 to 854.2 times the corresponding maximum stock.

This indicates a major data-quality concern. The stock quantity, maximum-stock unit, scale, and snapshot basis must be validated before inventory reduction or purchasing decisions are made.

### 2. Product and Inventory Value Concentration

- Total reported product revenue: 25,447,392,560 currency units.
- Total quantity sold: 1,368,534 units.
- The five highest-value products account for 59.85% of reported inventory value.
- P015 and P014 together account for 37.59% of reported inventory value.

These products should receive priority during inventory quantity and valuation validation.

### 3. Demand and Forecasting Insights

The historical Week 9 forecast comparison identified lower forecast averages for several products:

| Product | Forecast change |
|---|---:|
| P009 | -17.52% |
| P005 | -13.96% |
| P025 | -11.54% |
| P007 | -10.93% |
| P010 | -10.86% |
| P023 | -10.64% |

These are historical planning signals from the January–March 2025 forecasting exercise, not current forecasts. They support reviewing demand assumptions rather than automatically reducing orders.

### 4. Warehouse and Inventory Movement

- Recorded inbound quantity: 20,397,795 units.
- Recorded outbound quantity: 1,124,832 units.
- Adjustment movements: 2,454.
- Adjustment rate: approximately 1.03%.

The inbound/outbound difference requires further examination of measurement periods, transaction grain, and operational definitions. Adjustment activity did not establish confirmed physical stock shrinkage.

## Strategic Recommendations

1. Validate inventory units, scale, effective dates, and maximum-stock definitions.
2. Revalidate inventory valuation, prioritising P015, P014, P021, P004, and P019.
3. Refresh product-level demand forecasts before changing replenishment policies.
4. Review replenishment parameters for products with declining historical forecast signals.
5. Strengthen inventory adjustment documentation and approval controls.
6. Monitor branch and product adjustment rates using movement volumes and supporting evidence.
7. Introduce warehouse productivity measurements such as receiving-to-putaway time, picking time, dispatch time, labour hours, and order fill rate.
8. Capture storage, handling, labour, carrying, and expedited procurement costs to enable future savings calculations.

**Cost-reduction limitation:** No financial savings estimate is provided because the available data do not contain sufficient carrying-cost, labour, storage, handling, or other operating-cost information.

---

# Part 2 – Supplier and Customer Strategy

## Objectives

- Develop supplier recommendations using contribution, reliability, dependency, and risk analysis.
- Develop customer-retention strategies using RFM segmentation and purchasing behaviour.
- Connect forecasting and reorder insights with inventory decisions.
- Link recommendations to measurable KPIs.
- Consolidate findings, limitations, and proposed management actions.

## 1. Supplier Strategy

The submitted Part 2 report identifies an overall supplier on-time delivery rate of 84.90%.

Recommended actions:

- Monitor supplier on-time and late delivery rates monthly.
- Investigate recurring late deliveries.
- Review supplier contribution and dependency.
- Maintain alternative sourcing options where operationally appropriate.
- Conduct quarterly supplier dependency reviews.

Relevant KPIs:
- On-Time Delivery Rate
- Supplier Contribution Percentage
- Late Delivery Rate

The reported supplier on-time figure requires reconciliation with earlier project results before it is treated as the final project KPI.

## 2. Customer Retention Strategy

RFM segmentation and previous customer analytics provide a foundation for targeted retention strategies.

Recommended actions:

- Prioritise high-value customers for personalised relationship management.
- Develop re-engagement campaigns for potentially at-risk customers.
- Introduce loyalty rewards and personalised offers to encourage repeat purchases.
- Refresh customer segments periodically using updated purchasing behaviour.

Relevant KPIs:
- Customer Retention Rate
- Repeat Purchase Rate
- Customer Monetary Value
- Customer Segment Distribution

Customer segmentation is based on historical behaviour and does not guarantee future purchasing activity.

## 3. Forecasting and Reorder Insights

The submitted forecasting comparison identifies Exponential Smoothing as the best overall model.

| Metric | Result |
|---|---:|
| Best overall model | Exponential Smoothing |
| Pooled WAPE | 40.02% |
| Forecast period | 13 weeks |
| Total forecast demand | 48,531.91 units |
| Average weekly demand | 3,733 units |
| Product count | 30 |

The reorder-risk screening identified:

- 180 product-branch records.
- 179 records requiring reorder-policy review.
- Review flag rate: 99.44%.
- Average daily demand: 3.13 units.
- Average reorder gap: 35.74 units.
- CHN001 recorded the highest average demand and reorder gap.

These flags represent policy-review indicators, not confirmed stockouts or automatic purchasing instructions.

## Strategic Recommendations

1. Conduct monthly supplier performance reviews.
2. Monitor supplier concentration and maintain alternative sourcing options.
3. Establish targeted retention campaigns for high-value and potentially at-risk customer segments.
4. Introduce personalised offers and loyalty initiatives.
5. Monitor forecasting accuracy and bias monthly.
6. Use rolling-origin validation to evaluate forecasting models more reliably.
7. Review reorder levels and safety-stock policies after validating inventory balances.
8. Refresh customer and supplier KPIs regularly.

---

# Scrum Master Responsibilities

The Scrum Master coordinates the completion, consistency, and documentation of both parts.

Key responsibilities include:

- Tracking deliverables and recommendation completion.
- Connecting recommendations to their supporting analytical evidence.
- Reviewing consistency between reports, dashboards, spreadsheets, and previous project findings.
- Ensuring that recommendations do not overstate causation or predictive certainty.
- Recording assumptions, limitations, and outstanding data corrections.
- Maintaining consolidated Week 11 documentation.

## Outstanding Review Items

The following items require attention before the submission is considered fully validated:

1. Reconcile the supplier on-time delivery rate of 84.90% with the earlier project result of approximately 80.40%.
2. Insert verified customer RFM segment counts and purchasing results into the Part 2 report.
3. Populate the Supplier Data and Customer Data sheets in the Power BI dashboard workbook.
4. Verify that the final dashboard reflects the corrected and validated KPI figures.
5. Confirm that all recommendations have supporting evidence and clearly stated limitations.

---

# Overall Conclusion

Week 11 translates the previous analytical work into proposed strategies for improving inventory management, warehouse operations, supplier performance, customer retention, and demand planning.

Part 1 prioritises inventory data validation, product-level review, improved replenishment planning, adjustment governance, and better operational measurement.

Part 2 focuses on supplier reliability, customer relationship management, forecasting improvement, and reorder-policy review.

The combined recommendations provide a structured action plan for management while recognising the limitations of historical data, forecast uncertainty, and unresolved data-quality issues.

**Project:** Heavy Suppliers Warehouse Analysis  
**Week:** 11 – Strategy and Recommendations  
**Team:** Divya Gupta, Peter Joy Edet, Mohamed Risleen Afrina
