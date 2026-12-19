---
name: docker-basics
description: Containerise applications with small, secure Dockerfiles and Docker Compose for local development.
---

# Docker Basics

## When to use

- Packaging an app so it runs the same on every machine.
- Writing or slimming down a Dockerfile.
- Running app, database, and cache together with Docker Compose.
- Debugging containers that exit, cannot connect, or lose data.
- Preparing images for a registry or production host.

## Workflow

1. Check Docker is installed (`docker --version`, `docker compose version`) and confirm the app runs outside a container first.
2. Pick a small, pinned base image (`node:22-alpine`, `python:3.12-slim`) — never `latest` in anything you deploy.
3. Write a `.dockerignore` excluding `node_modules`, `.git`, build output, and local env files.
4. Order Dockerfile layers from least to most frequently changing: copy dependency manifests, install, then copy source.
5. Use multi-stage builds: compile in a builder stage, copy only runtime artefacts into the final image.
6. Run as a non-root user, expose only the needed port, and add a `HEALTHCHECK` for long-running services.
7. Pass configuration and secrets as environment variables at runtime (`--env-file`, Compose `environment`), never baked into the image.
8. Define local stacks in `compose.yaml`: services, named volumes for database data, and health-based `depends_on` conditions.
9. Tag images meaningfully (`app:1.4.0`, plus git SHA) and scan them (`docker scout` or Trivy) before pushing.
10. Test the full flow from a clean state: `docker compose down -v`, rebuild, start, and hit the health endpoint.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:22-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1
CMD ["node", "server.js"]
```

```yaml
services:
  app:
    build: .
    ports: ["3000:3000"]
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes: ["db-data:/var/lib/postgresql/data"]
volumes:
  db-data:
```

## Quality checks

- [ ] Image builds from a clean checkout with no local files leaking in.
- [ ] Final image runs as non-root and contains no build tools or secrets.
- [ ] Base images are pinned to a version, not `latest`.
- [ ] Database data survives `docker compose down` via a named volume.
- [ ] Healthcheck passes and the app handles `SIGTERM` gracefully.
- [ ] Image size is reasonable for the runtime (check `docker images`).

## Pitfalls

- Copying the whole project before installing dependencies, busting the cache on every change.
- Baking `.env` files or credentials into image layers, where anyone pulling the image can read them.
- Running as root in production containers.
- Storing database files in the container layer and losing them on recreate.
- Using `latest` tags, so builds change silently between machines.
- Publishing database or admin ports to the host unnecessarily.
