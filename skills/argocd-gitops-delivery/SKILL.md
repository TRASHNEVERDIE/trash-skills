---
name: argocd-gitops-delivery
description: Deliver Kubernetes apps with Argo CD, app-of-apps structure, sync waves, and drift detection.
---

# Argo CD GitOps Delivery

Deliver Kubernetes apps with Argo CD, app-of-apps structure, sync waves, and drift detection.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Cluster state drifts from Git.
- Deploys are manual kubectl sessions.
- Multiple environments need promotion flow.
- Rollbacks must be one revert away.

## Workflow

1. **Git is the source of truth.** Cluster changes only via merged commits.
2. **Structure app-of-apps.** Root app manages environment apps declaratively.
3. **Use sync waves for ordering.** Namespaces and CRDs before workloads.
4. **Enable self-heal carefully.** Drift corrected automatically where safe.
5. **Promote by image tag commits.** Same manifests, values differ per environment.
6. **Gate production syncs.** Manual approval or sync windows for prod apps.
7. **Alert on degraded health.** Argo status wired into on-call channels.

## Example

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: web-prod, namespace: argocd }
spec:
  syncPolicy: { automated: { prune: true, selfHeal: true } }
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- kubectl edits fighting self-heal forever.
- Secrets committed to the GitOps repo.
- Prune enabled without understanding deletions.
- One app manifest for every environment.
- No health checks, so broken syncs look green.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
