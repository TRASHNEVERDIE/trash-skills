---
name: terraform-infrastructure-as-code
description: Manage infrastructure with Terraform modules, remote state, and reviewed plans.
---

# Terraform Infrastructure As Code

Manage infrastructure with Terraform modules, remote state, and reviewed plans.

## When to use

- The task involves terraform infrastructure as code and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Store state remotely with locking and versioning; never share state files by hand.
2. Factor repeated resources into modules with typed variables and sensible defaults.
3. Pin provider and module versions so plans do not change under you.
4. Review every plan output in the pull request, especially destroys and replacements.
5. Separate environments by directory or workspace with identical module composition.
6. Import existing resources carefully and verify a no-op plan before making changes.
7. Tag everything with owner, environment, and cost center for accountability.
8. Run policy checks for public buckets, open security groups, and unencrypted storage.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Applying from a laptop with local state that drifts from the team copy.
- Blindly approving plans that replace production databases.
- One mega-state for everything, so blast radius is total.
- Hardcoded values per environment instead of variables.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
