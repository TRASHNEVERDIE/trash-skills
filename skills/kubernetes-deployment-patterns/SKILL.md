---
name: kubernetes-deployment-patterns
description: Deploy to Kubernetes with resource limits, probes, rollouts, and safe configuration management.
---

# Kubernetes Deployment Patterns

Deploy to Kubernetes with resource limits, probes, rollouts, and safe configuration management.

## When to use

- The task involves kubernetes deployment patterns and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Set CPU and memory requests and limits from measured usage, not guesses.
2. Write readiness probes that reflect real ability to serve and liveness probes that only catch deadlocks.
3. Use rolling updates with maxUnavailable tuned so capacity never dips below demand.
4. Store config in ConfigMaps and secrets in a secret manager, mounted as files where possible.
5. Add pod disruption budgets so voluntary disruptions cannot take down every replica.
6. Pin image tags by digest in production manifests for reproducible rollbacks.
7. Apply network policies default-deny, then allow only the traffic each service needs.
8. Test rollbacks regularly; an untested rollback is a second incident waiting.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Missing resource limits letting one pod starve the node.
- Liveness probes that restart pods during slow downstream outages, cascading failure.
- Latest tags making rollbacks and audits impossible.
- Secrets committed in plain manifests.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
