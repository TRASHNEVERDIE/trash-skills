---
name: nestjs-modular-apis
description: Build NestJS APIs with modules, dependency injection, guards, pipes, and tested providers.
---

# NestJS Modular APIs

Build NestJS APIs with modules, dependency injection, guards, pipes, and tested providers.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A Node API needs enforced structure.
- Auth and validation repeat per route.
- Teams want Angular-style architecture.
- Cross-cutting concerns need one home.

## Workflow

1. **Bound modules by domain.** Each feature owns controllers, providers, and exports.
2. **Validate with pipes.** DTO classes plus class-validator at the boundary.
3. **Guard globally, open explicitly.** Auth by default, public routes marked.
4. **Intercept responses.** One envelope and error shape for every endpoint.
5. **Inject config typed.** ConfigService with schema validation at boot.
6. **Test providers in isolation.** Mock repositories, e2e-test the HTTP layer.
7. **Document with OpenAPI decorators.** Generated docs stay in sync with DTOs.

## Example

```typescript
@Controller("items")
export class ItemsController {
  constructor(private items: ItemsService) {}
  @Get() list(@Query() q: ListItemsDto) { return this.items.list(q); }
}
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- One AppModule importing everything flat.
- Business logic inside controllers.
- Validation only in the frontend DTO.
- Circular module dependencies patched with forwardRef everywhere.
- Guards applied per-route and forgotten once.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
