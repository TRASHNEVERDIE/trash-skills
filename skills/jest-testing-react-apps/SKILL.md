---
name: jest-testing-react-apps
description: Test React apps with Jest and Testing Library by querying what users see and do.
---

# Jest Testing for React Apps

Test React apps with Jest and Testing Library by querying what users see and do.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Component tests break on every refactor.
- Queries rely on class names.
- Async UI causes act warnings.
- Forms need realistic interaction tests.

## Workflow

1. **Query by role and label.** GetByRole mirrors assistive technology access.
2. **Interact with user-event.** Typing, tabbing, and clicking like a person.
3. **Await async UI.** FindBy queries instead of arbitrary sleeps.
4. **Mock network at the boundary.** MSW handlers shared with Storybook stories.
5. **Assert user-visible outcomes.** Text, focus, and navigation, not state internals.
6. **Keep tests independent.** Fresh render and cleared mocks per test.
7. **Run in CI with coverage.** Thresholds on components with logic.

## Example

```tsx
await user.type(screen.getByLabelText(/title/i), "Hello");
await user.click(screen.getByRole("button", { name: /save/i }));
expect(await screen.findByText("Saved")).toBeInTheDocument();
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Selecting by CSS class or test id first.
- Sleeping instead of awaiting conditions.
- Testing implementation details and state.
- One mega-test covering a whole page flow.
- Mocks leaking between test files.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
