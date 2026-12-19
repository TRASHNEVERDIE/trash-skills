---
name: rest-api-versioning-strategy
description: Version REST APIs with backward-compatible changes, deprecation policy, and contract tests.
---

# Rest API Versioning Strategy

Version REST APIs with backward-compatible changes, deprecation policy, and contract tests.

## When to use

- The task involves rest api versioning strategy and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Prefer additive changes: new optional fields and endpoints rarely need a new version.
2. Reserve version bumps for breaking changes such as removed fields, renamed meanings, or new required input.
3. Pick one versioning scheme, URL or header, and apply it consistently across every resource.
4. Publish a deprecation policy with timelines, sunset headers, and migration guides per version.
5. Log usage by version and client so removal decisions rest on data, not guesses.
6. Run contract tests for every supported version in CI so old clients keep working.
7. Keep internal domain models version-free; translate at the API boundary per version.
8. Communicate changes in a changelog clients actually read, with examples of before and after.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Breaking clients with silent field renames in a minor release.
- Supporting five versions forever because usage was never measured.
- Versioning each endpoint independently until nobody knows the matrix.
- Deprecating without notice or migration path.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
