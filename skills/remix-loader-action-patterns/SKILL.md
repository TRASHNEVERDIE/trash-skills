---
name: remix-loader-action-patterns
description: Structure Remix/React Router data flow with loaders, actions, optimistic UI, and progressive enhancement.
---

# Remix Loader Action Patterns

Structure Remix/React Router data flow with loaders, actions, optimistic UI, and progressive enhancement.

## When to use

- Forms break without JavaScript or need fetch boilerplate
- Data loading waterfalls in nested routes
- Mutations need pending/optimistic states

## Workflow

1. Load data in route loader (server) parallelizing independent fetches with Promise.all; return json/defer for slow parts
2. Mutate via action from <Form method=post>; validate server-side, return field errors with status 400
3. Use useFetcher for non-navigation mutations (like, toggle) and fetcher.formData for optimistic UI
4. Progressive enhancement: plain Form works without JS; enhance with pending state via useNavigation
5. Throw Response for 404/redirect in loader; handle with ErrorBoundary per route
6. Revalidation is automatic after action — avoid manual refetch state sync

### Example: Loader + action

```
export async function loader(){return json({items:await db.items()});}
export async function action({request}){const f=await request.formData();/* validate, save */return redirect('/items');}
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Form submits and validates without JS
- [ ] Nested loaders run in parallel, no waterfall
- [ ] Optimistic UI reconciles with server result

## Pitfalls

- Fetching in useEffect instead of loader
- Client-only validation trusting browser
- Storing server data in useState duplicating loader data

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
