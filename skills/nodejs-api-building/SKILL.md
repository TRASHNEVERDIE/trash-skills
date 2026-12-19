---
name: nodejs-api-building
description: Design and build reliable Node.js HTTP APIs with validation, auth, logging, and tests.
---

# Node.js API Building

## When to use

- Building a new backend API in Node.js from scratch.
- Structuring routes, services, and data access so the code stays testable.
- Adding authentication, validation, rate limiting, or error handling.
- Debugging slow endpoints, memory growth, or unhandled rejections.
- Preparing an API for deployment with health checks and graceful shutdown.

## Workflow

1. Confirm the Node version (`node -v`) and pin it in `engines` and `.nvmrc`; use the built-in test runner or your project's framework.
2. Lay out folders by responsibility: `routes/`, `services/`, `db/`, `middleware/`, `config/`. Routes stay thin; business logic lives in services.
3. Load configuration from environment variables in one module and fail fast at startup if a required variable is missing.
4. Validate every request body, query, and param with a schema (Zod, Joi, or similar) before it reaches business logic.
5. Return consistent responses: resource JSON on success, `{ error: { code, message } }` with the right HTTP status on failure.
6. Add authentication middleware that verifies tokens and attaches the user to the request; authorise per resource, not just per route.
7. Use parameterised queries or an ORM for all database access; never interpolate user input into SQL or shell commands.
8. Add structured logging (pino or winston) with request ids, and never log passwords, tokens, or full request bodies with secrets.
9. Handle errors centrally: one error middleware, `async` handlers wrapped or framework-supported, and process handlers for unhandled rejections.
10. Test with supertest or `fetch` against a test instance: happy path, validation failure, unauthenticated, and not-found cases.

```js
// config.js — fail fast, secrets from the environment
const required = ["DATABASE_URL", "JWT_SECRET"];
for (const key of required) {
  if (!process.env[key]) throw new Error(`Missing env var: ${key}`);
}
export const config = {
  port: Number(process.env.PORT ?? 3000),
  databaseUrl: process.env.DATABASE_URL,
  jwtSecret: process.env.JWT_SECRET,
};

// server.js — graceful shutdown
const server = app.listen(config.port);
process.on("SIGTERM", () => {
  server.close(() => process.exit(0));
  setTimeout(() => process.exit(1), 10_000).unref();
});
```

## Quality checks

- [ ] App refuses to start when a required environment variable is missing.
- [ ] Every endpoint validates input and returns consistent error shapes.
- [ ] Authenticated routes reject missing or expired tokens with 401.
- [ ] Logs contain request ids and no secrets or passwords.
- [ ] `GET /health` returns 200 only when dependencies are reachable.
- [ ] Tests cover success, validation, auth, and not-found paths.

## Pitfalls

- Hardcoding secrets or connection strings in source instead of environment variables.
- Blocking the event loop with synchronous CPU work or `fs.readFileSync` per request.
- Returning stack traces or raw database errors to clients.
- Forgetting pagination on list endpoints, then timing out as data grows.
- No request timeout or body-size limit, inviting slow-loris style abuse.
- Swallowing errors in empty `catch` blocks, making failures invisible.
