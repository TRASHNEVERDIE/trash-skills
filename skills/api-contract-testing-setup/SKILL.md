---
name: api-contract-testing-setup
description: Set up API contract tests between consumers and providers to catch breaking changes in CI.
---

# Api Contract Testing Setup

Set up API contract tests between consumers and providers to catch breaking changes in CI.

## When to use

- Frontend/mobile breaks when backend changes responses.
- Multiple teams share one API.

## Workflow

1. Capture consumer expectations as contracts: required fields, types, status codes, error shapes.
2. Run provider verification in backend CI against published contracts before merge.
3. Version contracts and test backward compatibility for deployed mobile versions still in use.
4. Use realistic examples but assert structure/types, not exact volatile values like timestamps.
5. Fail build on contract break with clear diff showing which consumer breaks.
6. Keep contract suite fast; full e2e remains separate smoke layer.

## Example

```text
consumer expects {id:number,email:string} -> provider verify in CI
```

## Quality checks

- [ ] Provider CI verifies contracts.
- [ ] Old client versions covered.
- [ ] Break diff names affected consumer.
- [ ] Suite runs in minutes.

## Pitfalls

- Contract tests copying implementation exactly.
- Only testing happy path shapes.
- Contracts not run on provider changes.
- Mocking so much nothing real is verified.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
