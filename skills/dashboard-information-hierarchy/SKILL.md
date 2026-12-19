---
name: dashboard-information-hierarchy
description: Design dashboards with clear information hierarchy, scannable KPIs, and drill-down paths matched to decisions.
---

# Dashboard Information Hierarchy

Design dashboards with clear information hierarchy, scannable KPIs, and drill-down paths matched to decisions.

## When to use

- Dashboards overwhelm with equal-weight widgets
- Users export to spreadsheets to find answers
- Executive and operator views are conflated

## Workflow

1. **Start from decisions** — list decisions each audience makes and the 3-5 numbers that drive them; everything else is drill-down.
2. **Hierarchy by layout** — primary KPIs top-left largest, supporting trends below, detail tables last; whitespace groups meaning.
3. **Show context with numbers** — comparisons (vs target, vs prior period), sparklines, and freshness timestamps on every metric.
4. **Design exception surfacing** — alerts and anomalies highlighted with thresholds users control, not everything red.
5. **Plan drill-down paths** — click from KPI to breakdown to records; breadcrumbs preserve context and filters.
6. **Handle empty and stale data** — zero states, delayed pipelines, and partial data labeled honestly.
7. **Test with real tasks** — 'is performance on track?' answered in under 30 seconds by target users.

## Quality checks

- [ ] Dashboard organized around named decisions
- [ ] Primary KPIs visually dominant with context
- [ ] Data freshness and definitions visible
- [ ] Drill-down preserves filters and context
- [ ] Users answer key questions in timed tests

## Pitfalls

- **40 widgets at equal visual weight:**
- **Vanity metrics crowding decision metrics:**
- **Numbers without comparison or definition:**
- **Real-time claims on hourly data:**

## Deliverable

A dashboard hierarchy spec with KPI definitions, layout grid, and drill-down flows.


## Notes

- Check the work with one fresh reviewer who was not involved in producing it.
- Time-box the work and share interim findings early; late perfection helps no decision.
- Write findings in the audience's language, with jargon defined or removed.
