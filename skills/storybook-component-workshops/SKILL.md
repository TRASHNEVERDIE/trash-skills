---
name: storybook-component-workshops
description: Develop UI components in Storybook with stories as documentation, interaction tests, and visual checks.
---

# Storybook Component Workshops

Develop UI components in Storybook with stories as documentation, interaction tests, and visual checks.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Components need isolated development.
- Design review needs every state visible.
- Props and variants are undocumented.
- Visual regressions slip into releases.

## Workflow

1. **Add a story per state.** Default, loading, empty, error, and long-content cases.
2. **Use args and controls.** Reviewers explore variants without code changes.
3. **Write play functions.** Interaction tests that click and assert in the story.
4. **Mock data at the edge.** MSW handlers per story for API-driven components.
5. **Snapshot visually in CI.** Chromatic or screenshot diffs on story changes.
6. **Document with MDX where needed.** Usage guidance beside live examples.
7. **Keep stories beside components.** Same folder, updated in the same commit.

## Example

```tsx
export const Empty: Story = { args: { items: [] } };
export const Loading: Story = { args: { loading: true } };
export const ErrorState: Story = { args: { error: "Failed to load" } };
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Only the happy-path story exists.
- Stories with real production data or secrets.
- Visual diffs approved without looking.
- Storybook drifting from shipped components.
- Addons piled up until startup crawls.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
