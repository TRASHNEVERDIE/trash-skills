---
name: api-rate-limiting-strategy
description: Design API rate limits by tier, endpoint cost, and abuse signals with clear 429 responses.
---

# Api Rate Limiting Strategy

Design API rate limits by tier, endpoint cost, and abuse signals with clear 429 responses.

## When to use

- Abuse or noisy clients degrade the API for everyone.
- Launching public API tiers.

## Workflow

1. Classify endpoints by cost: cheap reads, expensive search/export, and auth attempts get separate buckets.
2. Pick algorithm: token bucket for burst tolerance, sliding window for strict quotas; implement in Redis or gateway.
3. Key limits by API key/account first, IP second; shared NAT makes IP-only limits unfair.
4. Return 429 with Retry-After and X-RateLimit headers; document limits in developer docs.
5. Add gradual enforcement: warn, throttle, then block, with allowlist process for partners.
6. Monitor limit-hit rate per client; sudden hits may be a client bug, not abuse.

## Example

```text
HTTP/1.1 429 Too Many Requests  Retry-After: 30
```

## Quality checks

- [ ] Cost-based buckets defined.
- [ ] 429 includes Retry-After.
- [ ] Per-account keying primary.
- [ ] Docs match enforced limits.

## Pitfalls

- One global limit for all endpoints.
- Silent dropping instead of 429.
- IP-only limits behind shared NAT.
- Limits so low normal retries trip them.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
