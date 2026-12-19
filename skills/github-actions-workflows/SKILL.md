---
name: github-actions-workflows
description: Build GitHub Actions pipelines with caching, matrix builds, OIDC deploys, and least-privilege tokens.
---

# GitHub Actions Workflows

Build GitHub Actions pipelines with caching, matrix builds, OIDC deploys, and least-privilege tokens.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- CI is slow or flaky.
- Deploys need cloud credentials safely.
- Multiple versions must be tested.
- Workflows duplicate YAML everywhere.

## Workflow

1. **Cache dependencies keyed on lockfiles.** Restore keys ordered specific to general.
2. **Use matrix builds for versions.** Fail-fast off so all results are visible.
3. **Deploy with OIDC.** Short-lived cloud credentials, no stored access keys.
4. **Set permissions per job.** Contents read by default, write only where needed.
5. **Extract reusable workflows.** Shared build and deploy logic versioned once.
6. **Pin third-party actions by SHA.** Tags can move, SHAs cannot.
7. **Add concurrency groups.** Cancel superseded runs on the same branch.

## Example

```yaml
permissions:
  contents: read
  id-token: write
steps:
  - uses: actions/checkout@v4
  - uses: aws-actions/configure-aws-credentials@v4
    with: { role-to-assume: "${{ vars.DEPLOY_ROLE_ARN }}", aws-region: us-east-1 }
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Long-lived cloud keys in repository secrets.
- Write-all token permissions by default.
- Actions pinned to floating branch names.
- No caching, so every run reinstalls the world.
- Secrets echoed into logs for debugging.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
