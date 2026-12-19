---
name: sentiment-aspect-mining-reviews
description: Mine reviews by aspect and sentiment so product teams see which features drive praise and complaints.
---

# Sentiment Aspect Mining Reviews

Mine reviews by aspect and sentiment so product teams see which features drive praise and complaints.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Star ratings hide why customers are unhappy
- Review volume is unread
- Roadmap needs evidence

## Workflow
1. **Define aspects.** Feature taxonomy from product structure: battery, delivery, support, price, etc.
   - Note the inputs and assumptions used here before moving on.
2. **Extract aspect-sentiment pairs.** Each mention scored separately; one review can praise delivery, pan quality.
   - Save the evidence for this step where a reviewer can find it.
3. **Validate extraction.** Hand-label sample; measure aspect detection and sentiment accuracy per aspect.
   - If this step fails, stop and fix it rather than working around it.
4. **Aggregate with volume.** Aspect sentiment shown with mention counts; tiny aspects not over-interpreted.
   - Compare the output against the previous step for unexplained jumps.
5. **Track over time/releases.** Aspect trends aligned to product changes and campaigns.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Pull representative quotes.** Examples per aspect-sentiment cell for team reading, with dates.
   - Flag anything surprising here instead of smoothing it over.
7. **Close the loop.** Assign owners to worst aspects; re-measure after fixes ship.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Hand-labelled validation per aspect.
- [ ] Mention counts beside sentiment scores.
- [ ] Trends aligned to releases.
- [ ] Worst aspects have owners.

## Pitfalls
- Overall sentiment hiding aspect problems.
- Sarcasm and negation unhandled.
- Cherry-picked quotes without counts.
- Fake/incentivized reviews unfiltered.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
