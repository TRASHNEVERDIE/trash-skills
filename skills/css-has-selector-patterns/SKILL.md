---
name: css-has-selector-patterns
description: Use :has() as a parent/relational selector for form states, card highlighting, and quantity queries without JavaScript.
---

# Css Has Selector Patterns

Use :has() as a parent/relational selector for form states, card highlighting, and quantity queries without JavaScript.

## When to use

- Parent styling depends on child state (checked, invalid, focused)
- You need quantity queries: style list differently when it has many items
- JavaScript class toggling for purely visual state can be removed

## Workflow

1. Form state: `form:has(:invalid) .submit { opacity:.5 }` and `label:has(input:checked)` for selectable cards
2. Focus ring on wrapper: `.field:has(:focus-visible) { outline:... }` instead of focus-within hacks where structure differs
3. Quantity: `ul:has(> li:nth-child(6))` switches to two columns when 6+ items
4. Empty state: `.list:not(:has(li)) .empty-message { display:block }`
5. Keep selectors scoped and shallow; broad `body:has(...)` forces expensive style recalculation on every DOM change
6. Provide graceful degradation: base style must work if :has unsupported (now broadly supported, but check target matrix)

### Example: Checked card

```
label:has(input:checked){border-color:var(--accent);background:var(--accent-soft);}
form:has(:invalid) button[type=submit]{opacity:.55;}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Visual state updates with zero JavaScript
- [ ] No noticeable style-recalc cost in performance profile
- [ ] Base layout usable without :has rules

## Pitfalls

- Using :has to encode logic that belongs in JS state (validation decisions, data)
- Deeply nested :has chains hurting readability and performance
- Forgetting specificity: :has takes specificity of its most specific argument

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
