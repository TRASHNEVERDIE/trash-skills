---
name: css-grid-subgrid-patterns
description: Align nested card content across rows using CSS subgrid so titles, bodies, and footers line up.
---

# Css Grid Subgrid Patterns

Align nested card content across rows using CSS subgrid so titles, bodies, and footers line up.

## When to use

- A grid of cards has uneven title/body lengths and footers should align
- Form labels and inputs in separate rows must share column tracks
- You are replacing fragile fixed heights or JavaScript height equalizers

## Workflow

1. Define explicit tracks on the parent, e.g. `grid-template-rows: auto 1fr auto` repeated via `grid-auto-rows`, and gap once on parent
2. Make each card `display:grid; grid-row: span 3; grid-template-rows: subgrid;` so its children inherit parent tracks
3. Place title, body, footer as direct children; avoid wrapper divs breaking subgrid inheritance unless wrapper also uses subgrid
4. Check alignment when one card title wraps to two lines — all footers in the row should move together
5. Provide `@supports not (grid-template-rows: subgrid)` fallback with flex column and `margin-top:auto` on footer
6. Verify in browsers without subgrid that content never overlaps

### Example: Subgrid card

```
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:1rem;}
.card{display:grid;grid-row:span 3;grid-template-rows:subgrid;}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Footers align across a row despite different content lengths
- [ ] No fixed pixel heights used to force alignment
- [ ] Fallback keeps footer at bottom via auto margin

## Pitfalls

- Expecting subgrid to inherit gaps differently — gap is inherited but can be overridden, causing misalignment
- Spanning wrong number of rows so card stretches over next row's tracks
- Nesting subgrid more than one level without redeclaring span

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
