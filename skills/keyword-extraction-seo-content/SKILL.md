---
name: keyword-extraction-seo-content
description: Extract and prioritize keywords from search and content data by intent, volume, difficulty, and topical fit.
---

# Keyword Extraction Seo Content

Extract and prioritize keywords from search and content data by intent, volume, difficulty, and topical fit.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Content planning needs target queries
- Pages cannibalize each other
- Keyword lists are unprioritized

## Workflow
1. **Collect multiple sources.** Search console, site search, competitors, customer language.
   - Note the inputs and assumptions used here before moving on.
2. **Clean and cluster.** Normalize variants; cluster by intent/topic, one page per cluster.
   - Save the evidence for this step where a reviewer can find it.
3. **Classify intent.** Informational, navigational, commercial, transactional; match format.
   - If this step fails, stop and fix it rather than working around it.
4. **Score opportunity.** Volume, difficulty, ranking distance, business value; position 11 lifts cheaply.
   - Compare the output against the previous step for unexplained jumps.
5. **Check cannibalization.** Competing own pages; choose canonical before writing more.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Map content plan.** Owner page, create/update/merge, internal-link targets per cluster.
   - Flag anything surprising here instead of smoothing it over.
7. **Measure by cluster.** Impressions, clicks, conversions per cluster over weeks.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] One target page and intent per cluster.
- [ ] Scoring includes business value.
- [ ] Cannibalization resolved first.
- [ ] Measured per cluster over stated window.

## Pitfalls
- High volume without topical authority.
- One page per keyword variant.
- Ignoring existing rankings.
- Judging changes after days.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
