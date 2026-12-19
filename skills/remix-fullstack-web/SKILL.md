---
name: remix-fullstack-web
description: Build Remix apps with loaders, actions, nested routes, and progressive enhancement.
---

# Remix Full-Stack Web Apps

Build Remix apps with loaders, actions, nested routes, and progressive enhancement.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Forms should work without JavaScript.
- Data loading waterfalls hurt pages.
- Nested layouts share data.
- Mutations need clean revalidation.

## Workflow

1. **Load in parallel.** Sibling loaders fetch together, parents do not block children.
2. **Mutate with actions.** Form posts, server validation, redirect after success.
3. **Enhance progressively.** Plain forms first, fetcher for in-place updates.
4. **Handle errors per route.** ErrorBoundary at the layout level that can recover.
5. **Keep secrets server-only.** .server modules for keys and database access.
6. **Cache with headers.** Loaders set Cache-Control where data allows.
7. **Test loaders and actions directly.** They are plain functions with Request inputs.

## Example

```typescript
export async function action({ request }: ActionFunctionArgs) {
  const form = await request.formData();
  await createItem(String(form.get("title")));
  return redirect("/items");
}
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Fetching in components instead of loaders.
- Client-only validation for mutations.
- Waterfalls from nested await chains.
- Secrets imported into client bundles.
- Skipping pending and error UI states.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
