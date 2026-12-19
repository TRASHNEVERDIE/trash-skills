---
name: openapi-contract-first-design
description: Design APIs contract-first with OpenAPI schemas, generated clients, mock servers, and breaking-change checks.
---

# OpenAPI Contract-First Design

Design APIs contract-first with OpenAPI schemas, generated clients, mock servers, and breaking-change checks.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Frontend and backend build in parallel.
- Clients are generated for several languages.
- Breaking changes slip into releases.
- Docs drift from implementation.

## Workflow

1. **Write the contract before code.** Paths, schemas, errors, and examples reviewed together.
2. **Reuse components.** Shared schemas and responses referenced, never copied.
3. **Generate clients and server stubs.** One source of truth for every language.
4. **Mock from the contract.** Frontend develops against realistic responses early.
5. **Check breaking changes in CI.** Diff tooling fails removed fields and tightened types.
6. **Version with intent.** Additive changes free, breaking changes bump the major.
7. **Validate requests against the spec.** Contract tests keep implementation honest.

## Example

```yaml
paths:
  /items:
    get:
      operationId: listItems
      responses:
        "200": { $ref: "#/components/responses/ItemList" }
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Docs written after implementation from memory.
- Copied schemas drifting apart.
- Breaking changes shipped as minor versions.
- Examples that do not match schemas.
- Generated clients edited by hand.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
