---
name: fastify-node-apis
description: Build fast Fastify APIs with schema validation, plugins, and encapsulated route contexts.
---

# Fastify Node APIs

Build fast Fastify APIs with schema validation, plugins, and encapsulated route contexts.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Node API throughput matters.
- JSON schema should drive validation and docs.
- Plugins must not leak state between routes.
- Serialization speed is a bottleneck.

## Workflow

1. **Define schemas per route.** Body, query, and response schemas for validation and speed.
2. **Encapsulate with plugins.** Fastify-plugin only where sharing is intended.
3. **Serialize with schemas.** Response schemas strip undeclared fields automatically.
4. **Hook lifecycle deliberately.** Auth in preHandler, logging in onResponse.
5. **Load config from env.** Validated once, injected as a decorated instance.
6. **Test with inject.** No real ports needed for route tests.
7. **Measure with realistic payloads.** Schema compilation costs appear at startup.

## Example

```javascript
fastify.post("/items", {
  schema: { body: itemBody, response: { 201: itemOut } },
}, async (req, reply) => reply.code(201).send(await create(req.body)));
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Skipping response schemas and leaking fields.
- Global state mutated by plugins.
- Async handlers mixing callbacks and promises.
- No body size limit on upload routes.
- Benchmarking without validation enabled.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
