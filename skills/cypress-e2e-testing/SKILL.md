---
name: cypress-e2e-testing
description: Write reliable Cypress suites with network stubbing, custom commands, and flake discipline.
---

# Cypress End-to-End Testing

Write reliable Cypress suites with network stubbing, custom commands, and flake discipline.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Critical user journeys need browser proof.
- Tests flake on timing and animation.
- Auth setup repeats in every spec.
- Network data is uncontrolled.

## Workflow

1. **Stub or seed deliberately.** Intercept APIs or seed a test database, never both randomly.
2. **Log in via API.** Cy.session caches auth instead of typing credentials per test.
3. **Select by data-cy attributes.** Stable hooks decoupled from styling and copy.
4. **Assert on retry-able queries.** Let Cypress retry instead of fixed waits.
5. **Isolate specs.** Each test creates its own data and cleans up after itself.
6. **Record video on failure only.** Artifacts kept for CI debugging, not every run.
7. **Quarantine flakes visibly.** Tracked, owned, and fixed, not silently retried.

## Example

```javascript
cy.intercept("GET", "/api/items", { fixture: "items.json" });
cy.visit("/items");
cy.get("[data-cy=item]").should("have.length", 3);
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- cy.wait with fixed milliseconds everywhere.
- Tests depending on execution order.
- Real production data in assertions.
- Selectors tied to CSS classes.
- Retrying flakes instead of fixing causes.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
