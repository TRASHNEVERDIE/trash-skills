---
name: htmx-progressive-enhancement
description: Add interactivity with htmx attributes and server-rendered fragments while keeping pages working without JavaScript.
---

# Htmx Progressive Enhancement

Add interactivity with htmx attributes and server-rendered fragments while keeping pages working without JavaScript.

## When to use

- CRUD/admin UI needs partial updates without SPA complexity
- Team prefers server templates over client framework
- Forms should enhance, not depend on JS

## Workflow

1. Start with working links/forms (href/action) then add hx-get/hx-post, hx-target, hx-swap to enhance
2. Return HTML fragments from server for htmx requests; detect HX-Request header to choose fragment vs full page
3. Use hx-indicator for loading state, hx-confirm for destructive actions, hx-push-url where history matters
4. Handle errors: swap error fragment into target with appropriate status handling (htmx responseHandling config)
5. Keep ids stable for targets; use hx-select to extract fragment from full response when needed
6. Test with JS disabled: core flows still complete via full page loads

### Example: Enhanced form

```
<form action='/items' method='post' hx-post='/items' hx-target='#list' hx-swap='beforeend'>...</form>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Core flows work with JS disabled
- [ ] Partial updates swap only target region
- [ ] Loading and error states visible to user

## Pitfalls

- Returning JSON and building DOM client-side, defeating htmx model
- Nested hx targets causing duplicate event binding
- Forgetting CSRF token header/field on htmx POSTs

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
