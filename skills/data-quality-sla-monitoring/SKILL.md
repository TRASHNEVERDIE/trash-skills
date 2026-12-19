---
name: data-quality-sla-monitoring
description: Set data-quality checks and SLAs for freshness, completeness, validity, and uniqueness with alerting that people trust.
---

# Data Quality Sla Monitoring

Set data-quality checks and SLAs for freshness, completeness, validity, and uniqueness with alerting that people trust.

Use this playbook as a checklist: adapt thresholds and tools to your context, but keep the validation steps.

## When to use
- Dashboards break silently
- Stale data drives decisions
- Quality complaints arrive from consumers, not monitoring

## Workflow
1. **Inventory critical datasets.** Rank by decision impact; monitor those deeply, others lightly.
   - Note the inputs and assumptions used here before moving on.
2. **Define checks per dataset.** Freshness, row-count range, null rates, uniqueness, referential integrity, value domains.
   - Save the evidence for this step where a reviewer can find it.
3. **Set thresholds from history.** Baseline normal variation by weekday/season; alert on deviation, not fixed guesses.
   - If this step fails, stop and fix it rather than working around it.
4. **Assign severity and owner.** Page-worthy vs ticket-worthy; every alert has an owner and runbook link.
   - Compare the output against the previous step for unexplained jumps.
5. **Quarantine bad data.** Fail or flag loads breaching hard checks instead of publishing corrupt tables.
   - Keep names, dates, and versions consistent with earlier steps.
6. **Report SLA attainment.** Freshness and quality scores per dataset visible to consumers on dashboards.
   - Flag anything surprising here instead of smoothing it over.
7. **Tune alert noise.** Review false alarms monthly; delete or recalibrate checks nobody acts on.
   - This output becomes the input to the next step; check its format.

## Quality checks
- [ ] Critical datasets have freshness and validity checks.
- [ ] Alerts name owner and runbook.
- [ ] Bad loads quarantined, not published.
- [ ] False-alarm rate reviewed.

## Pitfalls
- Alerting on everything until ignored.
- Thresholds copied from another dataset.
- Checks without owners.
- Monitoring pipelines but not data content.

## Notes

- Keep examples generic and remove personal or customer data before sharing outputs.
- If a check fails, fix the cause at that step rather than compensating downstream.
