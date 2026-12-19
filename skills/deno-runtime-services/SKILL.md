---
name: deno-runtime-services
description: Build Deno services with explicit permissions, web-standard APIs, and TypeScript without a build step.
---

# Deno Runtime Services

Build Deno services with explicit permissions, web-standard APIs, and TypeScript without a build step.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A small API wants secure defaults.
- TypeScript without tooling overhead.
- Permissions should be least-privilege.
- Web APIs should transfer to the browser.

## Workflow

1. **Grant minimal permissions.** --allow-net to named hosts, --allow-env to named vars.
2. **Use web standards.** Fetch, Request, Response, and URL instead of framework lock-in.
3. **Pin dependencies.** Import maps with exact versions and a lockfile checked in.
4. **Validate env at startup.** Fail with a clear message listing missing variables.
5. **Structure by feature.** Routes, domain, and adapters in separate folders.
6. **Test with deno test.** Built-in runner, assertions, and coverage.
7. **Deploy as one process.** Health endpoint plus graceful signal handling.

## Example

```typescript
const port = Number(Deno.env.get("PORT") ?? "8000");
Deno.serve({ port }, (req) => {
  const url = new URL(req.url);
  return Response.json({ path: url.pathname });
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

- Running with --allow-all in production.
- Unpinned remote imports drifting silently.
- Reading env vars deep inside handlers.
- No lockfile, so builds are not reproducible.
- Ignoring permission errors until deploy day.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
