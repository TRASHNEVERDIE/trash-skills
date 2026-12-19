---
name: react-server-components-patterns
description: Use React Server Components well: data fetching on the server, small client islands, and streaming.
---

# React Server Components Patterns

Use React Server Components well: data fetching on the server, small client islands, and streaming.

## When to use

- The task involves react server components patterns and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Default every component to a server component and add use client only where interactivity truly requires it.
2. Fetch data in the server component that renders it, close to the markup, instead of prop-drilling from pages.
3. Pass only serializable props across the server-client boundary; pass ids and let clients fetch their own state.
4. Wrap slow sections in Suspense with meaningful fallbacks so the shell streams before data resolves.
5. Keep secrets and database clients in server-only modules and mark them so accidental client imports fail.
6. Use server actions for mutations with validation on the server, then revalidate the affected paths or tags.
7. Measure the client bundle after changes; a stray import can pull a server library into the browser.
8. Handle loading, empty, and error states per section rather than one spinner for the whole page.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Marking a top-level layout as client and shipping the entire tree to the browser.
- Fetching the same data in parent and child without request memoization or cache.
- Passing functions or class instances as props to client components.
- Waterfalls from awaiting independent fetches sequentially instead of in parallel.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
