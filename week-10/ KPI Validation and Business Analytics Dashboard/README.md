# Part 1 – KPI Validation and Business Analytics Dashboard

## Overview

This part of Week 10 focuses on validating key business performance indicators and presenting product, inventory, warehouse, and supplier analytics through dashboards and structured datasets.

The objective is to evaluate operational performance, verify calculated KPIs, and prepare analytical outputs for business reporting and Power BI visualisation.

## Objectives

- Validate product sales and revenue KPIs.
- Analyse inventory levels and stock status across branches.
- Evaluate warehouse movement quantities and transaction volumes.
- Examine supplier purchasing contribution and delivery performance.
- Prepare Power BI-ready datasets.
- Present key findings through HTML dashboards and an Excel summary workbook.

## Project Files

### 1. KPI Validation Datasets

| File | Description |
|---|---|
| `Product_KPI_Validation.csv` | Product-level sales, quantity, revenue and order metrics |
| `Inventory_KPI_Validation.csv` | Product-branch inventory levels and stock status |
| `Warehouse_KPI_Validation.csv` | Warehouse movement quantities and transaction counts |
| `Supplier_KPI_Validation.csv` | Supplier purchasing and delivery performance |
| `KPI_Summary.csv` | Consolidated KPI summary |

### 2. Dashboards

- `CadetX_Week10_Analytics_Dashboard.html`
- `CadetX_Week10_Final_Professional_Dashboard.html`

These dashboards present the analysed business KPIs in a visual reporting format.

### 3. Power BI Datasets

- `PowerBI_Product.csv`
- `PowerBI_Warehouse.csv`
- `PowerBI_Supplier.csv`

These datasets are prepared for importing into Power BI and creating business intelligence visualisations.

### 4. Excel Summary

- `Week10_KPI_Summary.xlsx`

Contains the consolidated KPI summary.

## Key Findings

| KPI | Result |
|---|---:|
| Total revenue | 25,447,392,560 currency units |
| Total quantity sold | 1,368,534 units |
| Products analysed | 30 |
| Total current stock | 19,303,270 units |
| Inventory value | 281,292,700,000 currency units |
| Product-branch combinations classified as overstock | 180 |
| Product-branch combinations below reorder level | 0 |
| Total warehouse IN quantity | 20,397,795 units |
| Total warehouse OUT quantity | 1,124,832 units |
| Total warehouse adjustments | 66,990 units |
| Total warehouse throughput | 21,522,627 units |
| Supplier on-time delivery rate | 80.41% |
| Supplier late delivery rate | 15.10% |

## Important Data Observation

All 180 product-branch combinations were classified as overstock based on the supplied current-stock and maximum-stock fields.

However, the current-stock values appear unusually high compared with the maximum-stock values. This indicates a potential data-quality issue. Therefore, the inventory classification should be interpreted cautiously and should not be treated as confirmed physical stock status.

## Methodology

1. Review the supplied datasets and identify relevant KPI fields.
2. Validate product-level sales and revenue metrics.
3. Calculate and examine inventory stock indicators.
4. Summarise warehouse IN, OUT and adjustment movements.
5. Evaluate supplier purchasing and delivery indicators.
6. Consolidate the KPI results.
7. Prepare HTML dashboards and Power BI-ready datasets.

## Conclusion

Part 1 provides a consolidated view of business performance across products, inventory, warehouse operations, and suppliers.

The validated KPI datasets, Excel summary, and dashboards support business monitoring and further analytical exploration.

**Project:** Heavy Suppliers Warehouse Analysis  
**Week:** 10  
**Part:** 1 – KPI Validation and Business Analytics Dashboard
