---
name: hono-edge-apis
description: Build portable Hono APIs that run on edge runtimes, workers, and Node from one codebase.
---

# Hono Edge APIs

Build portable Hono APIs that run on edge runtimes, workers, and Node from one codebase.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- An API must run close to users.
- One codebase targets several runtimes.
- Middleware should be composable and typed.
- Cold starts must stay tiny.

## Workflow

1. **Keep handlers runtime-agnostic.** Web Request/Response only, adapters at the edge.
2. **Type the context.** Variables and Bindings generics for env and auth data.
3. **Compose middleware.** Auth, CORS, and logging as small reusable units.
4. **Read secrets from bindings.** Never globals, so each deploy injects its own.
5. **Validate with a schema middleware.** Zod or valibot before handler logic.
6. **Cache at the edge carefully.** Cache headers plus explicit invalidation rules.
7. **Test via app.request.** In-process calls without deploying.

## Example

```typescript
const app = new Hono<{ Bindings: Env }>();
app.use("/items/*", authMiddleware);
app.get("/items", (c) => c.json({ items: [] }));
export default app;
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Node-only APIs sneaking into handlers.
- Secrets read from process.env on edge runtimes.
- Caching private responses at shared edges.
- Giant middleware doing auth, logging, and transforms.
- No local test path before deploying.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
