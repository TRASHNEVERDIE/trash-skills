---
name: sveltekit-fullstack-apps
description: Build full-stack SvelteKit apps with load functions, form actions, and progressive enhancement.
---

# Sveltekit Fullstack Apps

Build full-stack SvelteKit apps with load functions, form actions, and progressive enhancement.

## When to use

- The task involves sveltekit fullstack apps and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Fetch page data in load functions on the server and type it through the generated PageData types.
2. Use form actions for mutations so forms work without JavaScript and enhance when it is available.
3. Validate action input on the server and return fail with field errors the form can display inline.
4. Keep secrets in server-only modules under $lib/server so they can never reach the client bundle.
5. Use hooks for session loading and attach the user to locals for every route to consume.
6. Choose prerendering for static pages, SSR for personalized ones, and document the choice per route.
7. Invalidate precisely after mutations instead of refetching the whole page data tree.
8. Test actions and load functions as plain functions with mocked locals and request objects.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Fetching in onMount what a load function should provide, causing spinners and layout shift.
- Trusting client-side validation and skipping server checks in actions.
- Importing server code into a component and leaking credentials into the bundle.
- Returning whole database rows from load instead of the fields the page needs.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
