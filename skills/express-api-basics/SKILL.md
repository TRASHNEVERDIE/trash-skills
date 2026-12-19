---
name: express-api-basics
description: Build Express APIs with routing, middleware, validation, and centralised error handling.
---

# Express API Basics

## When to use

- Creating a small-to-medium REST API with Express.
- Organising routers, middleware, and controllers in an existing app.
- Adding JSON parsing, CORS, security headers, or rate limiting.
- Debugging middleware order, 404s, or errors that hang requests.
- Writing integration tests for Express endpoints.

## Workflow

1. Initialise the project, install `express`, and separate `app.js` (creates the app) from `server.js` (listens) so tests can import the app.
2. Register global middleware in order: security headers (`helmet`), CORS with an explicit origin list, `express.json({ limit: "100kb" })`, then logging.
3. Split routes into routers per resource (`routes/users.js`) and mount them with `app.use("/api/users", usersRouter)`.
4. Keep handlers thin: parse and validate input, call a service function, send the response. No database code in route files.
5. Validate bodies and params with a schema middleware; respond 400 with field errors instead of letting bad data through.
6. Write auth as middleware that verifies the token, sets `req.user`, and calls `next()` — or responds 401.
7. Forward async errors with `next(err)` (or use Express 5, which forwards rejected promises) into one error-handling middleware.
8. Add a catch-all 404 handler after all routes, then the error handler last with its four-argument signature.
9. Read the port and secrets from environment variables; never commit a `.env` file with real values.
10. Test with supertest: status codes, response shape, auth rejection, and validation errors for each route.

```js
import express from "express";
import helmet from "helmet";

const app = express();
app.use(helmet());
app.use(express.json({ limit: "100kb" }));

app.get("/api/users/:id", async (req, res, next) => {
  try {
    const user = await findUser(req.params.id);
    if (!user) return res.status(404).json({ error: "User not found" });
    res.json(user);
  } catch (err) {
    next(err);
  }
});

app.use((req, res) => res.status(404).json({ error: "Not found" }));

// Error handler must be last and take four arguments
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status ?? 500).json({ error: "Internal server error" });
});

export default app;
```

## Quality checks

- [ ] Middleware order is deliberate; error handler is registered last.
- [ ] CORS allows only the origins you intend, not `*` with credentials.
- [ ] Request bodies have a size limit and are validated before use.
- [ ] Unknown routes return JSON 404, not an HTML error page.
- [ ] No handler leaves a request hanging on an error path.
- [ ] Secrets come from environment variables; `.env` is git-ignored.

## Pitfalls

- Defining the error handler with three arguments so Express treats it as normal middleware.
- Forgetting `express.json()`, leaving `req.body` undefined.
- Sending two responses for one request by missing `return` before `res.json`.
- Wide-open CORS combined with cookies, exposing authenticated endpoints.
- Putting business logic and SQL directly in route handlers.
- Trusting `req.params` or body fields without validation or type checks.
