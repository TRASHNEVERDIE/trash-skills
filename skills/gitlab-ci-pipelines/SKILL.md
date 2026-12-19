---
name: gitlab-ci-pipelines
description: Design GitLab CI pipelines with stages, rules, artifacts, and protected environments.
---

# GitLab CI Pipelines

Design GitLab CI pipelines with stages, rules, artifacts, and protected environments.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Pipelines run when they should not.
- Artifacts pass between stages unclearly.
- Deploys need manual approval gates.
- Runners are shared and untrusted.

## Workflow

1. **Gate jobs with rules.** Branch, tag, and merge-request conditions explicit.
2. **Pass artifacts deliberately.** Paths and expiry set, dependencies declared.
3. **Protect environments.** Production deploys manual, approvals required.
4. **Cache by lockfile hash.** Per-branch caches avoided where poisoning matters.
5. **Use includes for shared templates.** Versioned CI components across projects.
6. **Mask and protect variables.** Secrets only on protected branches.
7. **Fail fast with needs.** DAG pipelines instead of waiting whole stages.

## Example

```yaml
deploy_prod:
  stage: deploy
  environment: production
  when: manual
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Secrets available to unprotected branches.
- Artifacts kept forever by default.
- Every job running on every push.
- Manual gates with no approval rules.
- Shared runners trusted with production keys.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
