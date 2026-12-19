---
name: design-system-audit-inventory
description: Audit a design system inventory to find duplicate, orphaned, and inconsistent components across products.
---

# Design System Audit Inventory

Audit a design system inventory to find duplicate, orphaned, and inconsistent components across products.

## When to use

- Multiple products or teams share (or claim to share) a system
- Component count grows while consistency shrinks
- Planning a system consolidation or rebuild

## Workflow

1. **Crawl the surfaces** — screenshot and catalog components in production, not just the library file — reality over intention.
2. **Classify by function** — group by job (buttons, inputs, cards) and count variants per function across products.
3. **Score each component** — usage frequency, accessibility status, token adoption, owner, and last-updated date.
4. **Find the duplicates** — same function, different visuals or APIs; quantify migration cost per duplicate.
5. **Flag orphans and zombies** — unused library components and production components with no library source.
6. **Prioritize consolidation** — high-usage + high-inconsistency first; estimate effort with engineering.
7. **Publish the inventory** — searchable catalog with status (adopt, merge, deprecate) and owners, reviewed quarterly.

## Quality checks

- [ ] Inventory reflects production, not just library files
- [ ] Duplicates quantified with migration cost
- [ ] Every component has an owner and status
- [ ] Accessibility and token adoption scored
- [ ] Consolidation priorities agreed with engineering

## Pitfalls

- Auditing only the Figma library
- Counting components without usage data
- Deprecating without a migration path
- One-time audit with no review cadence

## Deliverable

An inventory catalog with status, owners, duplicate analysis, and a consolidation roadmap.


## Notes

- Version artifacts with dates so teams know which guidance is current.
- Keep raw evidence linked from every claim so a skeptic can audit the reasoning.
- Prefer the smallest test that could change your mind over a comprehensive study.
