---
name: angular-enterprise-apps
description: Build maintainable Angular applications with standalone components, signals, and lazy-loaded features.
---

# Angular Enterprise Apps

Build maintainable Angular applications with standalone components, signals, and lazy-loaded features.

## When to use

- The task involves angular enterprise apps and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Organize by feature folder with lazy routes so initial bundles stay small as the app grows.
2. Use standalone components and explicit imports instead of one giant shared module.
3. Adopt signals for local reactive state and keep RxJS for streams such as HTTP and router events.
4. Put HTTP access in injectable services returning typed observables; components subscribe via async pipe or signals.
5. Enforce a smart versus presentational split: containers fetch, presentational components receive inputs.
6. Add route guards and resolvers for auth and preloading, with redirect behavior covered by tests.
7. Configure strict TypeScript and Angular compiler options from day one; retrofitting strictness is painful.
8. Budget bundle sizes in the build config so regressions fail CI instead of shipping silently.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Subscribing manually everywhere and leaking subscriptions on navigation.
- Business logic inside components that cannot be unit tested without TestBed gymnastics.
- Shared modules importing everything, defeating lazy loading.
- Any-typed API responses that erase the value of TypeScript.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
