---
name: price-elasticity-estimation
description: Estimate price elasticity from historical price and demand data while controlling for seasonality, promotions, and stock-outs.
---

# Price Elasticity Estimation

Estimate price elasticity from historical price and demand data while controlling for seasonality, promotions, and stock-outs.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A price increase is considered
- Discount depth needs evidence
- Demand swings are blamed on price

## Workflow
1. **Assemble history.** Actual transaction prices net of discounts, quantity, date, channel, product.
   - Note the inputs and assumptions used here before moving on.
2. **Remove censored demand.** Flag stock-outs and capacity limits where quantity reflects supply.
   - Save the evidence for this step where a reviewer can find it.
3. **Control confounders.** Seasonality, weekday, promotions, ads, substitute prices where available.
   - If this step fails, stop and fix it rather than working around it.
4. **Choose functional form.** Log-log gives direct elasticity; test rises vs cuts separately.
   - Compare the output against the previous step for unexplained jumps.
5. **Check identification.** Price must vary independently; promo-only changes cannot separate effects.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Validate out of sample.** Hold out recent periods; compare predicted vs actual at new prices.
   - Flag anything surprising here instead of smoothing it over.
7. **Decide with uncertainty.** Simulate revenue and margin across prices; pilot on a subset first.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Stock-outs excluded or modelled.
- [ ] Elasticity has confidence interval.
- [ ] Promo vs price separation stated or limitation noted.
- [ ] Pilot or holdout validates prediction.

## Pitfalls
- Promotions driving both price and quantity.
- Using list price instead of price paid.
- Extrapolating beyond observed prices.
- Optimizing revenue ignoring unit margin.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
