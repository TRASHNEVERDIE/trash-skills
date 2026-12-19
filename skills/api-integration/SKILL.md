---
name: api-integration
description: Integrate a third-party API safely with server-side keys, careful error handling, and respect for rate limits.
---

# API Integration

## When to use

Use this skill when an application needs data or actions from an
external service: payments, maps, messaging, weather, shipping,
AI models, or similar providers.

It covers evaluation, authentication, implementation, and ongoing
operation. It does not replace reading the provider's own
documentation, which is always the authority.

## Before writing code

### 1. Read the documentation properly

- Confirm the API actually supports the needed operation.
- Note authentication method, base URLs, and versioning policy.
- Check pricing, quotas, and rate limits against expected volume.
- Read terms of use: data retention, display requirements, and
  prohibited uses.
- Look for a sandbox or test mode and use it first.

### 2. Plan the integration shape

- Which calls happen on user action, and which in the background?
- What data is stored locally, and for how long?
- What happens in the product when the provider is slow or down?
- Is a webhook needed for asynchronous events, such as payment
  confirmation?

Decide these before coding; retrofitting failure behavior is where
integrations usually go wrong.

## Security essentials

- API keys and secrets live on the server, in environment variables
  or a secrets manager. Never in frontend code, mobile app bundles,
  public repositories, or chat messages.
- If a key has ever been exposed publicly, treat it as compromised:
  revoke it and issue a new one.
- Use the least-privileged key available. A read-only key should not
  be able to move money or delete data.
- Verify webhook signatures before trusting webhook payloads.
- Validate and sanitize everything returned by the API before
  displaying or storing it. External data is untrusted input.
- Never log secrets, full authorization headers, or sensitive user
  data.

Where a provider offers public keys designed for browsers, use only
those in the browser, with any domain restrictions enabled.

## Implementation workflow

1. Create a small client module wrapping the provider. The rest of
   the app calls your functions, not raw URLs scattered everywhere.
2. Set explicit timeouts on every request. No request should hang
   forever.
3. Handle status codes deliberately: success, client error, auth
   failure, rate limit, and server error each need a path.
4. Retry only safe, idempotent operations, with backoff and a cap.
   Never blindly retry payments or order creation.
5. Use idempotency keys where the provider supports them for
   operations that must not duplicate.
6. Cache responses that change rarely, respecting provider rules.
7. Log requests at a level that aids debugging without leaking data:
   endpoint, status, duration, and a correlation ID.

## Rate limits and quotas

- Know the limit before launch, not after hitting it.
- Back off when the provider signals throttling, honoring any
  retry-after guidance.
- Batch requests where the API supports it instead of many small
  calls.
- Monitor usage and alert before quota exhaustion becomes an outage.
- Design user flows that degrade gracefully at limits rather than
  failing silently.

## Testing

- Test against the sandbox with realistic data.
- Simulate failures: timeouts, malformed responses, expired keys,
  and rate-limit responses.
- Test webhook handling with replayed and invalid-signature events.
- Verify behavior when the provider returns partial or empty data.
- Keep contract tests light but present, so provider changes are
  noticed early.

## Quality checks

- Is any secret reachable from the browser or repository? If yes,
  stop and fix before proceeding.
- Does every call have a timeout and an error path?
- Can a duplicate submission create a duplicate charge or order?
- Are webhooks signature-verified and idempotent?
- Is usage monitored against quota and cost?
- Is there a documented plan if the provider shuts down or changes
  pricing?

## Common pitfalls

- Putting a secret key in frontend JavaScript because it worked in
  testing.
- Assuming the API is always up and always fast.
- Retrying non-idempotent operations after timeouts.
- Ignoring pagination and silently truncating results.
- Hard-coding provider IDs that differ between test and production.
- Skipping webhook verification because the URL is obscure.
- Building core features on undocumented endpoints that may vanish.

## Operations

Rotate keys on a schedule and when team members leave. Track
provider changelog and deprecation notices. Keep the wrapper module
small and well tested so swapping providers, if ever needed, is a
contained change rather than a rewrite.
