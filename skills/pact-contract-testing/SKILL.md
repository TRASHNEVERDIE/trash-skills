---
name: pact-contract-testing
description: Prevent integration breakage with consumer-driven Pact contracts verified in provider CI.
---

# Pact Contract Testing

Prevent integration breakage with consumer-driven Pact contracts verified in provider CI.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Services break each other on deploy.
- Full integration environments are slow.
- API changes lack consumer visibility.
- Mocks drift from real provider behaviour.

## Workflow

1. **Write consumer tests first.** Each consumer states exactly what it needs.
2. **Publish contracts to a broker.** Versioned by consumer and provider commits.
3. **Verify in provider CI.** Replay interactions against the real service.
4. **Use can-i-deploy checks.** Block releases that break known consumers.
5. **Match flexibly.** Type matchers for ids and dates, exact values only where meaningful.
6. **Keep contracts small.** Fields the consumer uses, nothing more.
7. **Version with pacticipant tags.** Environments tracked so prod safety is queryable.

## Example

```javascript
await provider.addInteraction({
  uponReceiving: "a request for items",
  withRequest: { method: "GET", path: "/items" },
  willRespondWith: { status: 200, body: eachLike({ id: integer(1) }) },
});
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Contracts covering fields nobody consumes.
- Verifying only on consumer machines.
- Exact-matching generated ids and timestamps.
- Skipping can-i-deploy before release.
- Treating contracts as a substitute for all integration tests.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
