---
name: docker-image-security-scan-triage
description: Triage container image vulnerability scans by exploitability, base image updates, and fix SLAs.
---

# Docker Image Security Scan Triage

Triage container image vulnerability scans by exploitability, base image updates, and fix SLAs.

## When to use

- Scanner reports hundreds of CVEs and team ignores them.
- Setting up image scanning in CI.

## Workflow

1. Scan in CI and registry; fail build only on fixable critical/high in app layers initially to avoid noise paralysis.
2. Group findings by package; one base-image bump often fixes dozens at once.
3. Check reachability: vulnerable library present but unused vs internet-facing code path.
4. Rebuild regularly even without code changes so base patches flow in; tag images with build date and git SHA.
5. Maintain exception list with expiry dates and owner for accepted risks.
6. Track mean time to fix criticals and report trend, not raw count.

## Example

```text
trivy image --severity CRITICAL,HIGH --ignore-unfixed myapp:1.2.3
```

## Quality checks

- [ ] Fixable criticals gate the build.
- [ ] Base image rebuilt on schedule.
- [ ] Exceptions expire and have owners.
- [ ] Trend reported to team.

## Pitfalls

- Failing on every low CVE until team disables scanner.
- Ignoring base image updates for months.
- Scanning only after deploy.
- No owner for accepted risks.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
