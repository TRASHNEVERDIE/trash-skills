---
name: rest-api-testing
description: Test REST APIs systematically for status codes, schemas, auth, and edge cases.
---

# REST API Testing

## When to use

- Verifying a new endpoint works before frontend integration.
- Writing automated API tests for CI.
- Debugging unexpected status codes or response shapes.
- Checking auth, validation, and permission behaviour.
- Regression-testing an API after a refactor or dependency upgrade.

## Workflow

1. Read the API contract first: routes, methods, auth, request/response schemas, and error format. Note anything undocumented.
2. Set up an environment with variables for base URL and tokens; keep real tokens in a local env file, never in committed test files.
3. Smoke-test manually with `curl` or an HTTP client: one happy-path request per endpoint, checking status, headers, and body.
4. Test each operation's failure modes: missing fields (400), unauthenticated (401), forbidden (403), not found (404), conflict (409).
5. Verify response schemas in automated tests — field names, types, and nullability — not just status codes.
6. Test pagination, filtering, and sorting with known seed data, including empty results and the last page.
7. Check idempotency where it matters: repeating a `PUT` or a payment `POST` with an idempotency key must not duplicate effects.
8. Probe edge inputs: oversized payloads, wrong content type, unicode, and very long strings should fail cleanly, not with 500s.
9. Automate with your stack's tools (supertest, pytest + httpx, Playwright API tests) against a disposable test database.
10. Run the suite in CI on every change and keep tests independent: each creates its own data and cleans up.

```bash
# Happy path
curl -s -w "\n%{http_code}\n" \
  -H "Authorization: Bearer $TOKEN" \
  "$BASE_URL/api/users/42"

# Validation failure should be 400 with field errors
curl -s -X POST "$BASE_URL/api/users" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "not-an-email"}'
```

```js
import request from "supertest";
import app from "../src/app.js";

test("GET /api/users/:id returns 404 for unknown id", async () => {
  const res = await request(app)
    .get("/api/users/999999")
    .set("Authorization", `Bearer ${process.env.TEST_TOKEN}`);
  expect(res.status).toBe(404);
  expect(res.body.error).toBeDefined();
});
```

## Quality checks

- [ ] Every endpoint has happy-path and at least two failure-path tests.
- [ ] Tests assert response body shape, not only status codes.
- [ ] Auth tests cover missing, expired, and insufficient-permission tokens.
- [ ] Suite runs against an isolated database and passes repeatedly.
- [ ] No real credentials or production URLs in committed files.
- [ ] CI fails when an API contract changes unintentionally.

## Pitfalls

- Testing only the happy path and shipping broken error handling.
- Asserting exact error message strings that change often; assert codes and shape instead.
- Sharing mutable fixtures between tests, causing order-dependent failures.
- Running tests against production data or a shared staging database.
- Hardcoding tokens in test files and committing them.
- Treating any 200 as success without checking the payload is correct.
