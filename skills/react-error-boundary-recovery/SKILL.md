---
name: react-error-boundary-recovery
description: Contain render errors with error boundaries, fallback UIs, and retry/reset strategies per region.
---

# React Error Boundary Recovery

Contain render errors with error boundaries, fallback UIs, and retry/reset strategies per region.

## When to use

- One widget crash blanks entire app
- Users see white screen with no recovery path
- You need error reporting with component stack

## Workflow

1. Wrap risky/independent regions (third-party embeds, charts, route content) in boundaries, not every component
2. Fallback UI offers Retry (resetKeys / reset boundary state) and, for route level, Go home
3. Log error + componentStack + route + release version to monitoring; scrub personal data
4. Reset boundary when key inputs change (e.g. resetKeys=[userId]) so navigating away recovers
5. Remember boundaries catch render/lifecycle errors only — handle event-handler and async errors separately with try/catch and state
6. Test by throwing in a test component in staging; verify fallback and reporting

### Example: Boundary usage

```
<ErrorBoundary fallback={<RetryCard/>} resetKeys={[id]} onError={report}>
  <Chart id={id}/></ErrorBoundary>
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Widget crash leaves rest of app usable
- [ ] Retry actually recovers after transient failure
- [ ] Errors reported with enough context to reproduce

## Pitfalls

- Single root boundary with generic 'something went wrong' and no retry
- Swallowing errors silently with empty fallback
- Expecting boundary to catch fetch/async errors automatically

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
