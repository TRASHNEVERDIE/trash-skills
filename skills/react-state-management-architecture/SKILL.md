---
name: react-state-management-architecture
description: Decide where React state belongs: local, URL, server cache, or global store, and keep it normalized.
---

# React State Management Architecture

Decide where React state belongs: local, URL, server cache, or global store, and keep it normalized.

## When to use

- The task involves react state management architecture and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Classify each piece of state first: UI-local, shareable in the URL, server data, or truly global client state.
2. Keep form and toggle state local with useState; lift only when siblings genuinely need to share it.
3. Put filters, tabs, and pagination in search params so views are linkable and back-button friendly.
4. Treat server data as a cache with a query library, including stale times, retries, and invalidation rules.
5. Reserve a global store for session, theme, and cross-cutting UI, with small selectors to limit re-renders.
6. Normalize entity collections by id when the same record appears in several lists or detail views.
7. Derive values during render instead of storing copies that drift out of sync.
8. Audit re-renders with the profiler before adding memoization; fix state placement first.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Copying server data into a global store and hand-syncing it forever.
- One mega-context that re-renders the whole app on any change.
- Storing derived values in state and updating them in effects.
- Prop drilling through five layers instead of composing children or using context narrowly.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
