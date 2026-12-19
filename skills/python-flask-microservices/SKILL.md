---
name: python-flask-microservices
description: Structure small Flask services with app factories, blueprints, config from environment, and health checks.
---

# Python Flask Microservices

Structure small Flask services with app factories, blueprints, config from environment, and health checks.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- One small service should stay deployable alone.
- A monolith is being split by domain.
- Config differs between laptop and production.
- Tests need isolated app instances.

## Workflow

1. **Use an app factory.** Create_app(config) so tests build fresh instances.
2. **Group by blueprint.** One domain per blueprint with its own routes and errors.
3. **Read config from env.** Fail fast when a required variable is missing.
4. **Return consistent errors.** One error handler producing a stable JSON shape.
5. **Add health and readiness.** Liveness cheap, readiness checks real dependencies.
6. **Log structured JSON.** Request ID, route, status, and duration on every request.
7. **Run behind a real server.** Gunicorn or waitress, never the dev server in production.

## Example

```python
def create_app():
    app = Flask(__name__)
    app.config["DATABASE_URL"] = os.environ["DATABASE_URL"]
    app.register_blueprint(items_bp, url_prefix="/items")
    return app
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Global app objects that tests cannot isolate.
- Debug mode enabled in production.
- Secrets hardcoded as config defaults.
- One giant routes module for every domain.
- No timeout on outbound HTTP calls.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
