---
name: open-source-maintainer-workflow
description: Maintain an open-source project: triage, releases, contributor experience, and sustainable pace.
---

# Open Source Maintainer Workflow

Maintain an open-source project: triage, releases, contributor experience, and sustainable pace.

## When to use

- The task involves open source maintainer workflow and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Write contribution guidelines covering setup, testing, and how decisions get made.
2. Triage issues with labels for type, priority, and good-first-issue to route help well.
3. Automate formatting, tests, and release notes so maintainer time goes to judgment calls.
4. Use semantic versioning and a changelog users can scan for breaking changes.
5. Respond to security reports through a private channel with a documented disclosure policy.
6. Thank contributors publicly and review promptly; slow reviews kill momentum more than rejections.
7. Set boundaries on scope and support hours to avoid maintainer burnout.
8. Plan succession: document release credentials process and add co-maintainers before you need them.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Merging untested contributions to be nice and shipping regressions.
- No security policy, so vulnerabilities get posted publicly.
- Silent abandonment leaving users without a migration path.
- Doing every review alone until burnout stops the project.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
