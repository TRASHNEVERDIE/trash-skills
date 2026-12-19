---
name: docker-compose-local-dev-setup
description: Set up Docker Compose local development that mirrors production services without production secrets.
---

# Docker Compose Local Dev Setup

Set up Docker Compose local development that mirrors production services without production secrets.

## When to use

- New developers cannot run the stack locally.
- Compose file works on one machine only.

## Workflow

1. Define app, db, cache, and queue with healthchecks and depends_on condition: service_healthy.
2. Use named volumes for data, bind mounts only for source with hot reload where it works.
3. Provide .env.example with placeholder values; real local secrets stay in untracked .env.
4. Pin image tags, set restart policy off for dev, and expose only needed ports on localhost.
5. Add a make/taskfile with up, down, reset-db, seed, and test commands documented in README.
6. Test from clean clone: one command up, seed data loads, tests pass.

## Example

```text
depends_on: { db: { condition: service_healthy } }
```

## Quality checks

- [ ] Healthcheck-gated startup.
- [ ] .env.example with placeholders only.
- [ ] Clean-clone test passes.
- [ ] Reset/seed commands documented.

## Pitfalls

- depends_on without healthcheck race.
- Production credentials in compose file.
- Anonymous volumes losing data silently.
- Ports exposed on 0.0.0.0 unnecessarily.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
