---
name: dockerfile-layer-optimization
description: Optimize Dockerfiles for cache hits, small images, and reproducible builds with multi-stage patterns.
---

# Dockerfile Layer Optimization

Optimize Dockerfiles for cache hits, small images, and reproducible builds with multi-stage patterns.

## When to use

- CI image builds are slow or images are gigabytes.
- Writing a production Dockerfile.

## Workflow

1. Order layers by change frequency: base, system deps, dependency manifests, install, then source code last.
2. Use multi-stage builds: compile in SDK image, copy only artifacts to slim runtime.
3. Pin base image by digest or exact tag; floating latest breaks reproducibility.
4. Add .dockerignore for .git, node_modules, test data; build context size affects every build.
5. Run as non-root user, drop build tools and caches (apt lists, pip cache) in same layer.
6. Measure image size and cold/warm build time before and after; cache mounts for package managers in CI.

## Example

```text
FROM node:20-slim AS build ... FROM node:20-slim AS runtime; COPY --from=build /app/dist ./dist
```

## Quality checks

- [ ] Dependency layer cached separately from source.
- [ ] Runtime image has no build tools.
- [ ] Non-root user set.
- [ ] .dockerignore present.

## Pitfalls

- COPY . . before installing dependencies.
- Running as root in production.
- latest tag everywhere.
- Secrets baked into layers via ARG/ENV.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
