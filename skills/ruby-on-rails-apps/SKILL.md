---
name: ruby-on-rails-apps
description: Build Rails apps with convention-driven models, background jobs, and safe migrations.
---

# Ruby on Rails Applications

Build Rails apps with convention-driven models, background jobs, and safe migrations.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- A CRUD product needs speed of development.
- Background work must leave the request cycle.
- Migrations run against a live database.
- Views need consistent authorization.

## Workflow

1. **Model the domain.** Validations plus database constraints, callbacks kept minimal.
2. **Keep controllers thin.** Move multi-step operations into service objects.
3. **Authorize every action.** Policy objects checked in controller and view.
4. **Make migrations reversible.** Add columns nullable, backfill in batches, then constrain.
5. **Push slow work to jobs.** Mailers, imports, and reports via Active Job with retries.
6. **Cache fragments carefully.** Key on record version so stale content expires itself.
7. **Test the seams.** Request specs for auth and status, model specs for invariants.

## Example

```ruby
class PublishPost
  def call(post)
    post.update!(status: :published, published_at: Time.current)
    NotifyFollowersJob.perform_later(post.id)
  end
end
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Callbacks hiding side effects across the codebase.
- N+1 queries in list views without includes.
- Irreversible migrations deployed in one step.
- Mass-assigning params without strong parameters.
- Synchronous email or HTTP inside requests.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
