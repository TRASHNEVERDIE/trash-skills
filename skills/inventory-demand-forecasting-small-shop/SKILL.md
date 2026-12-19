---
name: inventory-demand-forecasting-small-shop
description: Forecast SKU demand for a small shop using sales history, lead times, and safety stock that fits cash constraints.
---

# Inventory Demand Forecasting Small Shop

Forecast SKU demand for a small shop using sales history, lead times, and safety stock that fits cash constraints.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Stock-outs and overstock alternate
- Ordering is by gut feel
- Cash is tied in slow movers

## Workflow
1. **Clean sales history.** Units per day/week per SKU; flag stock-out days understating demand.
   - Note the inputs and assumptions used here before moving on.
2. **Classify SKUs.** ABC by velocity and margin so effort goes where it matters.
   - Save the evidence for this step where a reviewer can find it.
3. **Pick simple baseline.** Moving average or exponential smoothing plus weekly/monthly seasonal indices.
   - If this step fails, stop and fix it rather than working around it.
4. **Account for lead time.** Forecast over realistic supplier lead time plus review period.
   - Compare the output against the previous step for unexplained jumps.
5. **Set safety stock.** Demand variability in lead time by service level; leaner for expensive slow items.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Convert to orders.** Pack sizes, minimums, shelf life, cash cap; round sensibly.
   - Flag anything surprising here instead of smoothing it over.
7. **Review error.** Track bias and absolute error by class monthly; adjust buffers.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Stock-out days flagged, not zero demand.
- [ ] Reorder points cover lead-time demand plus buffer.
- [ ] Orders respect cash, packs, shelf life.
- [ ] Error tracked by SKU class.

## Pitfalls
- Same method for slow and fast movers.
- Ignoring lead-time variability.
- Ordering without shelf-life checks.
- Chasing daily spikes with emergency orders.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
