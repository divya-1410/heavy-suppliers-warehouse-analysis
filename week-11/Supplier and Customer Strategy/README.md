# Week 11 – Part 2: Supplier and Customer Strategy

## Project Overview
This part of Week 11 focuses on developing strategic recommendations using supplier performance, customer behaviour, forecasting results, and inventory replenishment insights.

The objective is to support better supplier relationship management, customer retention, demand planning, and data-driven business decisions.

## Objectives
- Evaluate supplier contribution, delivery reliability, and dependency.
- Identify supplier-related risks and monitoring priorities.
- Develop customer-retention recommendations using behavioural analysis.
- Summarise forecasting and reorder-policy insights.
- Connect strategic recommendations with analytical KPIs.
- Document limitations and proposed actions.

## Key Analytical Findings

### 1. Supplier Performance
The supplier analysis reported:
- On-time delivery rate: 84.90%.
- Late delivery rate: 15.10%.
- Largest supplier contribution: approximately 12.91%.

These indicators can support supplier performance monitoring and dependency assessment.

**Validation note:** The reported on-time delivery rate of 84.90% differs from the approximately 80.40% reported in earlier project analysis. The reporting period and calculation denominator should be reconciled before treating either figure as final.

### 2. Customer Strategy
Customer segmentation and retention recommendations are intended to identify valuable customers and customers who may require targeted engagement.

The strategy should consider:
- Customer recency and purchase frequency.
- Customer monetary contribution.
- Repeat-purchase behaviour.
- Potentially at-risk customer groups.
- Targeted retention and engagement campaigns.

**Data completion note:** Actual customer segment counts and purchasing results are not fully populated in the submitted strategy report. The Supplier Data and Customer Data sheets in the dashboard data workbook also require population and validation.

### 3. Forecasting Performance
The forecasting analysis reported:
- Best overall model: Exponential Smoothing.
- Pooled WAPE: 40.02%.
- Forecast horizon: 13 weeks.
- Total forecast demand: 48,531.91 units.
- Average weekly forecast demand: approximately 3,733 units.
- Products analysed: 30.

The WAPE result indicates that forecast accuracy should continue to be monitored and improved.

### 4. Reorder Policy Review
The reorder-policy screening covered:
- Product-branch records: 180.
- Records flagged for review: 179 (99.44%).
- Average daily demand: 3.13 units.
- Average reorder gap: 35.74 units.
- CHN001 recorded the highest average demand/reorder gap.

These flags represent records requiring policy review. They do not confirm actual stockouts or automatically indicate that purchase orders should be placed.

## Strategic Recommendations

### Supplier Management
1. Monitor supplier on-time delivery and late delivery rates regularly.
2. Conduct periodic supplier performance reviews.
3. Track supplier contribution and dependency.
4. Investigate repeated delivery delays.
5. Establish supplier-level performance KPIs.

### Customer Retention
1. Use validated RFM segments to identify customer groups requiring attention.
2. Develop targeted retention campaigns for valuable and potentially at-risk customers.
3. Monitor repeat-purchase rates and customer engagement.
4. Track customer retention KPIs over time.
5. Complete and validate the customer segmentation data before publishing final segment-level recommendations.

### Forecasting and Inventory
1. Monitor forecast accuracy using WAPE and other suitable error measures.
2. Review forecast performance periodically.
3. Validate demand and lead-time inputs before applying reorder policies.
4. Investigate all flagged product-branch records.
5. Avoid treating screening results as confirmed stockouts or automatic replenishment instructions.

## KPI Monitoring
Recommended KPIs include:
- Supplier on-time delivery rate.
- Supplier late delivery rate.
- Supplier contribution percentage.
- Customer repeat-purchase rate.
- Customer retention rate.
- Customer segment distribution.
- Forecast WAPE.
- Average weekly demand.
- Number and percentage of reorder records flagged for review.

## Limitations and Pending Validation
- Supplier on-time delivery figures require reconciliation with earlier project results.
- Customer segment counts and purchasing results need to be populated and validated.
- Supplier Data and Customer Data dashboard sheets are currently unpopulated.
- Forecast WAPE of 40.02% indicates that forecast performance should be monitored carefully.
- Reorder screening flags are not confirmed stockouts or purchase instructions.
- Forecast and reorder recommendations depend on the accuracy of the underlying demand and lead-time data.

## Deliverables
- `Week11_Strategy_and_Recommendations.docx`
- `Week11_Strategy_Analysis.xlsx`
- `Week11_Conclusion.docx`
- `Week11_PowerBI_Dashboard_Data.xlsx`
- `CadetX_Week11_Professional_Dashboard.html`

## Conclusion
Part 2 brings together supplier, customer, and forecasting insights to develop practical business strategies.

The recommendations focus on improving supplier reliability, strengthening customer retention, monitoring forecast accuracy, and reviewing inventory replenishment policies.

Further validation and completion of the customer and supplier dashboard data are required before the findings can be considered final.
