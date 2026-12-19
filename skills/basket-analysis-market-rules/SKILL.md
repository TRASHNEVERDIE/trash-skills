---
name: basket-analysis-market-rules
description: Mine basket association rules with support, confidence, and lift, then sanity-check them before merchandising decisions.
---

# Basket Analysis Market Rules

Mine basket association rules with support, confidence, and lift, then sanity-check them before merchandising decisions.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- A retailer wants bundle ideas
- Cross-sell needs evidence
- Promotions may cannibalize full-price sales

## Workflow
1. **Define a basket.** One transaction, day per customer, or order; exclude returns and staff purchases.
   - Note the inputs and assumptions used here before moving on.
2. **Clean item identities.** Consistent SKU or category level; remove universal items like bags.
   - Save the evidence for this step where a reviewer can find it.
3. **Set minimum support.** Enough baskets to matter commercially before computing confidence and lift.
   - If this step fails, stop and fix it rather than working around it.
4. **Read lift, not just confidence.** Popular consequents inflate confidence; lift above 1 shows real association.
   - Compare the output against the previous step for unexplained jumps.
5. **Filter trivial rules.** Remove restatements of product structure or existing bundles.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Check margin and stock.** Pairing must be profitable, stocked, not already over-discounted.
   - Flag anything surprising here instead of smoothing it over.
7. **Test before rollout.** Trial placement or bundle in subset; measure attach rate and total margin.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Support counts shown beside every rule.
- [ ] Lift and base rate accompany confidence.
- [ ] Rules survive holdout period or stores.
- [ ] Margin impact estimated, not just attach.

## Pitfalls
- Reporting confidence alone for best-sellers.
- SKU-level mining with near-empty combinations.
- Seasonality creating spurious pairings.
- Bundling items bought anyway at full price.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
