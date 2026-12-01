# Week 10 — Methodology and Definitions

## Inventory ledger
- Movement direction is taken from `movement_type`: IN, OUT, ADJUSTMENT.
- Expected reference pairing: IN → PO; OUT → SO; ADJUSTMENT → ADJ.
- Records are grouped by product and branch in source row order.
- Running-balance delta = current running balance − previous running balance.
- IN reconciliation: delta = +quantity.
- OUT reconciliation: delta = −quantity.
- ADJUSTMENT reconciliation: absolute(delta) = quantity.
- The first record in each product-branch group has no preceding balance and is not independently reconcilable from this extract.
- Adjustment direction is inferred from the sign of the balance delta, not from the quantity column (which is positive).
- Same-day clusters group adjustment records by product, branch and movement date.

## Customer cohorts
- Period 0 is the baseline shown as 100%.
- Percentages in later periods fluctuate and can rise; this is incompatible with strictly cumulative retention.
- Since the formula is unavailable, the measure is not definitively labelled monthly active rate, repeat purchase rate, or cumulative retention.
- Blank cells are treated as unavailable periods, not zero values.
- Inferred cohort sizes are rough estimates from apparent percentage step sizes and must not be treated as source facts.

## Interpretation guardrails
- A negative adjustment indicates a downward ledger correction, not necessarily theft, damage or shrinkage.
- A high adjustment count is a screening lead; compare with total movement volume and operational context.
- No causal claims are made without adjustment reasons, approval records or physical stock-count evidence.
