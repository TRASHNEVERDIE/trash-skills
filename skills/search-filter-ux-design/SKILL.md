---
name: search-filter-ux-design
description: Design search and filter interfaces with facets, sorting, and clear result feedback.
---

# Search Filter Ux Design

Design search and filter interfaces with facets, sorting, and clear result feedback.

## When to use
- Users cannot narrow large catalogs or content libraries.
- Filters hide results without explanation.
- Mobile filter panels are cramped or confusing.

## Inputs to gather first
- Catalog size and filterable attributes.
- Common user queries and synonyms.
- Sort options that reflect real priorities.

## Workflow
1. Show result counts as filters change.
2. Keep applied filters visible and removable one by one.
3. Order facets by how users actually narrow choices.
4. Handle zero results with suggestions, not blame.
5. Make sort options meaningful: price, newest, relevance.
6. Design mobile filters as a full panel with clear apply.

## Quality checks
- [ ] Users always know which filters are active.
- [ ] Counts update before applying on mobile.
- [ ] Clear-all is easy to find.
- [ ] Search tolerates typos and synonyms where feasible.

## Pitfalls
- Filters that silently empty the results.
- Facet order copied from the database schema.
- Apply buttons that hide the result count.

## Deliverable
Filter panel spec, facet order rationale, and zero-result copy.

## Handoff note
Share the editable source alongside exports, note any assumptions about size,
materials, or platform specs, and flag what still needs a physical proof or
client approval before production money is spent.
