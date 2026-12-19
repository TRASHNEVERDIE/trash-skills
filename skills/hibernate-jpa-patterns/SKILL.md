---
name: hibernate-jpa-patterns
description: Use Hibernate/JPA with fetch plans, batching, and transaction boundaries that survive production load.
---

# Hibernate and JPA Patterns

Use Hibernate/JPA with fetch plans, batching, and transaction boundaries that survive production load.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Java services hit N+1 queries.
- LazyInitializationException appears in views.
- Batch updates are painfully slow.
- Entity graphs grow uncontrollably.

## Workflow

1. **Fetch with intent.** Join fetch or entity graphs per use case, never default eager everywhere.
2. **Keep transactions at service layer.** Entities never leak lazy proxies to controllers.
3. **Batch writes.** Batch size set, flush and clear in loops over large imports.
4. **Use DTO projections for reads.** Constructor expressions for list and report queries.
5. **Guard optimistic locking.** Version columns where concurrent edits collide.
6. **Watch the SQL log in tests.** Query-count assertions on critical endpoints.
7. **Map associations carefully.** Owning side, orphan removal, and cascade choices explicit.

## Example

```java
@Query("select i from Item i join fetch i.tags where i.owner.id = :ownerId")
List<Item> findWithTags(@Param("ownerId") Long ownerId);
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- FetchType.EAGER on every association.
- Open-session-in-view hiding lazy loads.
- Entities returned directly as API JSON.
- Flush-per-row batch imports.
- Equals and hashCode on mutable fields.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
