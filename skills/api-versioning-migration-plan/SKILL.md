---
name: api-versioning-migration-plan
description: Plan API versioning and client migration with deprecation headers, telemetry, and sunset dates.
---

# Api Versioning Migration Plan

Plan API versioning and client migration with deprecation headers, telemetry, and sunset dates.

## When to use

- Breaking changes are needed without breaking existing clients.
- Retiring an old API version.

## Workflow

1. Prefer additive changes first: new optional fields and endpoints avoid version bumps entirely.
2. When breaking, version in URL or header consistently; pick one scheme and document it.
3. Instrument usage per version and per client so migration outreach targets real callers.
4. Send Deprecation and Sunset headers plus changelog; give a migration guide with before/after examples.
5. Run both versions with shared core logic and contract tests to prevent behavior drift.
6. Set a firm sunset date, brownout tests (brief scheduled 410s) before final removal, then delete old code.

## Example

```text
Deprecation: true  Sunset: Wed, 01 Jul 2026 00:00:00 GMT
```

## Quality checks

- [ ] Usage telemetry per version exists.
- [ ] Deprecation headers sent.
- [ ] Migration guide published.
- [ ] Sunset date enforced with brownouts.

## Pitfalls

- Silent breaking change in same version.
- Supporting every version forever.
- Versioning per-endpoint inconsistently.
- No telemetry, guessing who still calls v1.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
