# Business Recommendations
## Heavy Suppliers, Inventory & Warehouse Analytics

**Project:** Heavy Suppliers, Inventory & Warehouse Analytics  
**Project Phase:** Week 12 – Final Project Consolidation  
**Prepared by:** Divya Gupta

---

## 1. Introduction

This document presents business recommendations based on the findings from the 12-week Heavy Suppliers, Inventory & Warehouse Analytics project.

The analysis covered sales performance, procurement, supplier reliability, inventory management, warehouse operations, customer behaviour and demand forecasting.

The recommendations focus on improving operational efficiency, strengthening data quality, reducing potential supply-chain risks and supporting evidence-based business decisions.

The recommendations are based on documented project findings. Where calculations remain provisional or unresolved, the proposed actions prioritise further investigation rather than immediate operational changes.

---

## 2. Data Quality and KPI Governance

### Findings

The project identified inconsistencies across several KPI outputs:

- Different supplier on-time delivery percentages were reported because of different calculation methods and denominators.
- Sales revenue figures differed across all-record and delivered-sales outputs.
- Purchase-order line counts contained a 100-record discrepancy.
- Inventory valuation outputs differed by ₹22,590.
- Current-stock totals differed by four units across reporting weeks.

### Recommendations

1. Establish a central KPI dictionary documenting metric definitions, formulas, units, denominators and source tables.
2. Implement automated validation checks before publishing analytical results.
3. Standardise order-status filters across sales and procurement reports.
4. Maintain consistent reporting periods and data refresh dates.
5. Introduce reconciliation checks between source datasets, analytical outputs and dashboards.
6. Assign responsibility for reviewing and approving changes to important business KPIs.

### Expected Business Benefit

Improved data reliability, consistent reporting and greater confidence in management decisions.

---

## 3. Supplier and Procurement Management

### Findings

The supplier analysis identified:

- Strict on-time delivery rate: 80.41%.
- Early-or-on-time delivery rate: 84.90%.
- Late delivery rate: 15.10%.
- Largest supplier procurement contribution: 12.90%.
- Top three supplier contribution: 38.12%.
- Supplier concentration HHI: 1,250.46.

The results indicate that supplier performance and delivery delays deserve continued monitoring.

### Recommendations

1. Monitor supplier delivery performance using received purchase orders as the denominator.
2. Track early, on-time and late deliveries separately.
3. Investigate suppliers with recurring delivery delays.
4. Compare supplier lead times with actual delivery performance.
5. Develop alternative sourcing arrangements for important products where feasible.
6. Review procurement concentration periodically to identify emerging dependency risks.
7. Maintain supplier scorecards incorporating reliability, lead time, procurement spend and quality information.

### Expected Business Benefit

Better supplier accountability, improved procurement planning and reduced exposure to delivery disruptions.

---

## 4. Inventory Management

### Findings

The inventory analysis covered 180 product–branch combinations.

All 180 combinations were flagged because recorded current stock exceeded recorded maximum stock. Additionally, 14 combinations showed differences between current inventory and the latest stock-ledger running balance.

The documented inventory valuation also differed between reporting outputs.

### Recommendations

1. Investigate the current-stock-above-maximum condition across all product–branch combinations.
2. Verify the definition, units and business meaning of the maximum-stock field.
3. Reconcile the 14 mismatched inventory balances with the stock ledger.
4. Validate inventory valuation calculations using consistent unit costs and snapshot dates.
5. Review ABC classification thresholds before using them for inventory prioritisation.
6. Establish periodic physical stock counts and reconciliation procedures.
7. Investigate stock adjustments using documented reason codes.

### Expected Business Benefit

Improved inventory accuracy, better stock visibility and more reliable inventory planning.

---

## 5. Warehouse Operations

### Findings

The six branches have a combined documented floor capacity of 226,080 square feet.

However, the available data does not establish occupied floor area, usable storage volume or actual storage utilisation.

Historical movement analysis identifies Chennai as the highest-throughput branch and Ahmedabad as the lowest.

### Recommendations

1. Record occupied storage area and usable storage volume for every branch.
2. Maintain standardised warehouse capacity definitions.
3. Monitor inbound and outbound movements separately.
4. Track branch-level throughput and inventory movement trends.
5. Review warehouse layouts and storage allocation using verified operational measurements.
6. Introduce periodic warehouse capacity and stock reconciliation reports.

### Expected Business Benefit

Better warehouse visibility, more informed space planning and improved operational coordination.

---

## 6. Customer Management and Retention

### Findings

The customer analysis covered 500 customers.

RFM segmentation identified 118 customers in the At Risk – Low Recency segment, while a separate purchase-gap heuristic flagged 134 potentially at-risk customers.

The documented repeat-purchase rate was 100% within the observed dataset and period.

These classifications represent historical analytical indicators rather than confirmed customer churn.

### Recommendations

1. Use RFM segmentation to organise customer engagement activities.
2. Prioritise follow-up with customers showing declining purchasing activity.
3. Develop targeted retention campaigns for relevant customer segments.
4. Monitor repeat-purchase behaviour over longer observation periods.
5. Track customer purchasing frequency and time between purchases.
6. Evaluate campaign effectiveness using subsequent purchasing behaviour.
7. Develop more robust churn indicators when sufficient historical data becomes available.

### Expected Business Benefit

Improved customer engagement, more targeted retention activities and stronger understanding of purchasing behaviour.

---

## 7. Demand Forecasting and Replenishment

### Findings

The historical forecasting analysis selected Exponential Smoothing as the best overall model, with a pooled WAPE of 40.02%.

The documented 13-week forecast total was 48,531.91 units.

A total of 179 out of 180 product–branch combinations were flagged for reorder-policy review.

These results are historical analytical outputs and have not been independently reproduced as part of this final report.

### Recommendations

1. Evaluate forecasting models against actual demand using consistent holdout periods.
2. Compare forecasting performance across products and branches.
3. Establish suitable safety-stock and reorder-point policies.
4. Incorporate supplier lead times and current inventory into replenishment planning.
5. Review flagged product–branch combinations before making purchasing decisions.
6. Monitor forecast errors and periodically retrain models.
7. Avoid automatic purchase-order generation based solely on historical reorder flags.

### Expected Business Benefit

More informed replenishment planning, improved demand visibility and reduced risk of inappropriate purchasing decisions.

---

## 8. Implementation Priorities

The following table organises the recommendations into practical implementation stages.

| Priority | Action | Suggested Timeframe |
|---|---|---|
| High | Reconcile sales revenue scope and currency | Immediate |
| High | Investigate inventory maximum-stock anomalies | Immediate |
| High | Reconcile stock-ledger mismatches | Immediate |
| High | Resolve purchase-order line-count discrepancy | Immediate |
| High | Standardise supplier delivery KPIs | Immediate |
| Medium | Establish supplier performance scorecards | Short Term |
| Medium | Improve customer retention monitoring | Short Term |
| Medium | Validate inventory ABC classifications | Short Term |
| Medium | Review demand forecasting performance | Short Term |
| Long Term | Implement automated data-quality monitoring | Long Term |
| Long Term | Develop warehouse utilisation tracking | Long Term |
| Long Term | Establish integrated operational dashboards | Long Term |

---

## 9. Expected Overall Business Outcomes

Implementing these recommendations can support the organisation in:

- Improving the reliability of operational data.
- Strengthening supplier performance monitoring.
- Improving inventory record accuracy.
- Supporting more informed warehouse planning.
- Developing better customer engagement strategies.
- Improving demand-planning processes.
- Establishing consistent and transparent KPI reporting.
- Supporting evidence-based operational decisions.

These are expected benefits, not quantified financial savings. Specific financial impact should be calculated only when reliable carrying costs, handling costs, labour costs and other relevant financial inputs are available.

---

## 10. Conclusion

The project demonstrates the value of integrating operational datasets to understand the relationship between sales, suppliers, inventory, customers and warehouse activities.

The recommendations focus on converting analytical observations into practical improvements while recognising the limitations of the available data.

The immediate priority should be resolving inconsistencies in important operational metrics and improving data governance. Once the underlying information becomes more reliable, the organisation can build stronger supplier management, inventory optimisation, customer retention and demand-planning processes.

A consistent data foundation will enable more dependable reporting and better long-term business decisions.

---

**End of Business Recommendations**
