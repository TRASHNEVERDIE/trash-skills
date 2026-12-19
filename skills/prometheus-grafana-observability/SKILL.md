---
name: prometheus-grafana-observability
description: Instrument services with Prometheus metrics, alert rules, and Grafana dashboards tied to SLOs.
---

# Prometheus and Grafana Observability

Instrument services with Prometheus metrics, alert rules, and Grafana dashboards tied to SLOs.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Outages are discovered by users.
- Dashboards show everything except health.
- Alerts fire without action.
- Cardinality explodes metric storage.

## Workflow

1. **Instrument the golden signals.** Latency, traffic, errors, saturation per service.
2. **Label with discipline.** Bounded values only, never user IDs or request IDs.
3. **Alert on symptoms.** Burn-rate alerts tied to SLOs, causes live in dashboards.
4. **Build dashboards per service.** RED panels first, drill-downs below.
5. **Record rules for expensive queries.** Precompute what dashboards ask repeatedly.
6. **Test alert rules with promtool.** Unit tests for expressions and thresholds.
7. **Review alert noise monthly.** Delete or tune alerts nobody acts on.

## Example

```yaml
groups:
  - name: api
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 10m
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- User IDs as metric labels.
- Alerts on causes instead of symptoms.
- Dashboards with forty panels and no owner.
- No SLO, so thresholds are arbitrary.
- Metrics with no runbook links.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
