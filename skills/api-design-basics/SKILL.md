---
name: api-design-basics
description: Design clean REST APIs with sensible resources, status codes, and versioning.
---

# API Design Basics

An API is a contract other code depends on. Predictable URLs, honest status codes, and
clear error messages save everyone debugging time.

## When to use

- Building a backend for your app, bot, or website
- Exposing your own data to a frontend you control
- Reviewing whether an API is easy to consume
- Planning authentication and rate limits

## Workflow

1. **Model resources, not actions.**
   Nouns in URLs like `/products` and `/orders/123`; verbs come from HTTP methods.
2. **Use methods correctly.**
   GET reads, POST creates, PUT/PATCH updates, DELETE removes; GET must not change
   data.
3. **Return proper status codes.**
   200, 201, 400, 401, 403, 404, 429, and 500 each mean something specific; use them
   honestly.
4. **Shape responses consistently.**
   Same envelope for success and errors; include a readable error message and code.
5. **Validate on the server.**
   Never trust client input; check types, ranges, and ownership of each record.
6. **Paginate lists.**
   Use limit/offset or cursors; never return unbounded result sets.
7. **Version from day one.**
   Prefix `/v1/` so breaking changes can ship later without breaking old clients.
8. **Authenticate and rate-limit.**
   Tokens over HTTPS only, per-user limits, clear 429 responses with retry hints.
9. **Document with examples.**
   One curl example per endpoint beats paragraphs of prose.

## Quality checks

- [ ] A new developer can call every endpoint from docs alone
- [ ] Errors never leak stack traces or other users' data
- [ ] Repeated POSTs do not create duplicates where idempotency matters
- [ ] List endpoints stay fast with thousands of rows

## Pitfalls

- Returning 200 with an error message inside
- Exposing sequential IDs without ownership checks
- Breaking existing clients with silent field renames
- Logging tokens or passwords in request logs
