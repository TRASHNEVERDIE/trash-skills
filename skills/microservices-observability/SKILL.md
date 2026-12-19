---
name: microservices-observability
description: Add observability to microservices: structured logs, metrics, traces, and useful alerts.
---

# Microservices Observability

Add observability to microservices: structured logs, metrics, traces, and useful alerts.

## When to use

- The task involves microservices observability and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Emit structured logs with service, trace id, and key business ids on every line.
2. Propagate trace context across HTTP and messaging so one request is one trace end to end.
3. Instrument the four golden signals per service: latency, traffic, errors, saturation.
4. Define SLOs from user experience and alert on burn rate, not on every noisy threshold.
5. Keep label cardinality bounded; never put user ids or request ids in metric labels.
6. Sample traces intelligently: keep errors and slow requests, sample the healthy majority.
7. Build one dashboard per service answering is it up, is it slow, and what changed recently.
8. Run game days where dashboards must diagnose an injected fault within minutes.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Alerts nobody acts on training the team to ignore pages.
- High-cardinality metrics exploding monitoring costs.
- Logs without correlation ids making cross-service debugging guesswork.
- Tracing only the happy path and missing the failing requests.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
