---
name: nginx-reverse-proxy-tuning
description: Configure Nginx as a reverse proxy with TLS, caching, rate limiting, and upstream health.
---

# Nginx Reverse Proxy Tuning

Configure Nginx as a reverse proxy with TLS, caching, rate limiting, and upstream health.

## When to use

- The task involves nginx reverse proxy tuning and needs a concrete, production-minded approach rather than a tutorial summary.
- Existing code or a design draft needs review against proven practice in this area.
- A new implementation is starting and the key decisions should be made deliberately up front.
- Something in this area is slow, flaky, or hard to change and needs a structured fix.

## Before you start

- Read the surrounding code and note current versions, constraints, and conventions; match them unless they cause the problem.
- Define the smallest verifiable outcome: one endpoint, one query, one pipeline, or one screen working end to end.
- Note how you will prove it works: a test, a benchmark, a plan output, or a dashboard you can check.

## Workflow

1. Terminate TLS with modern protocols and redirect HTTP to HTTPS at the edge.
2. Set proxy timeouts deliberately per location; defaults hide slow upstreams until users complain.
3. Pass correct forwarded headers so applications see real client IPs and scheme.
4. Cache static and cacheable API responses with explicit cache-control respect and purge strategy.
5. Rate limit by IP and by endpoint sensitivity, returning clear 429 responses.
6. Enable gzip or brotli for text assets and verify content types are covered.
7. Log upstream response time separately from total time to spot backend slowness.
8. Reload configuration gracefully and test with nginx -t before every change.

## Quality checks

- [ ] The happy path and the main failure paths are both exercised by tests or a repeatable manual check.
- [ ] Errors are explicit, logged with context, and never leak secrets or internal details to users.
- [ ] Performance was measured where it matters, with numbers recorded before and after the change.
- [ ] Configuration differs per environment without code changes, and defaults are safe.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] Rollback or disable path exists and was thought through before release.

## Pitfalls

- Proxying without timeouts so hung upstreams exhaust worker connections.
- Client IPs all showing as the proxy address in application logs.
- Caching personalized responses and serving them to other users.
- Rate limits so broad they block legitimate shared-IP users.

## Deliverable

Ship the working change plus a short summary: what was done, how it was verified, and any follow-up risks worth scheduling.
