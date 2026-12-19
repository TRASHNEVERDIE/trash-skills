---
name: kubernetes-pod-crashloop-debugging
description: Debug Kubernetes CrashLoopBackOff pods via logs, events, probes, and resource limits.
---

# Kubernetes Pod Crashloop Debugging

Debug Kubernetes CrashLoopBackOff pods via logs, events, probes, and resource limits.

## When to use

- Pods restart repeatedly after deploy or config change.
- Service unavailable despite deployment 'succeeding'.

## Workflow

1. kubectl describe pod: read events, last state, exit code (137=OOMKill, 1=app error, 143=SIGTERM).
2. kubectl logs --previous to see crash output from prior container instance.
3. Check probes: liveness too aggressive or readiness failing on dependency not yet up.
4. Verify config: env vars, secrets mounted, image tag exists, command/args correct.
5. Check resource limits vs usage; OOMKill means raise memory or fix leak, not just restart.
6. Fix root cause, then watch rollout status and restart count stabilize before closing incident.

## Example

```text
kubectl logs <pod> --previous; kubectl describe pod <pod>
```

## Quality checks

- [ ] Exit code interpreted correctly.
- [ ] Previous logs inspected.
- [ ] Probe timing reviewed.
- [ ] Restart count stable after fix.

## Pitfalls

- Deleting pod repeatedly hoping it recovers.
- Liveness probe killing slow-starting app.
- Raising limits without checking leak.
- Ignoring events section.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
