---
name: typescript-monorepo-setup
description: Set up a TypeScript monorepo with workspaces, shared config, and fast incremental builds.
---

# Typescript Monorepo Setup

Set up a TypeScript monorepo with workspaces, shared config, and fast incremental builds.

## When to use

- The task involves typescript monorepo setup and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Choose one package manager with workspaces and commit a single lockfile for the whole repo.
2. Extract shared tsconfig bases for app, library, and node targets; packages extend rather than copy them.
3. Use project references so tsc --build type-checks only what changed and respects package boundaries.
4. Publish internal packages as source or built output consistently; mixing both causes stale-type confusion.
5. Add path aliases only where the bundler, test runner, and editor all resolve them identically.
6. Run lint, type-check, and tests per affected package in CI instead of rebuilding everything every time.
7. Version shared libraries deliberately and note breaking changes for the apps that consume them.
8. Keep a dependency graph rule: apps may depend on libraries, libraries never depend on apps.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Circular dependencies between packages that only surface at build time.
- Different TypeScript versions per package producing incompatible type errors.
- Path aliases that work in the editor but break in the production bundler.
- One giant shared utils package that every change forces to rebuild.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
