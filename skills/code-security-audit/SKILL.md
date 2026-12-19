---
name: code-security-audit
description: Audit your own code for common vulnerabilities and fix them before release.
---

# Code Security Audit

This is a defensive skill for reviewing code you own or maintain.
The goal is finding and fixing weaknesses in your own project, not
probing other people's systems.

## When to use

- Before releasing a web app, API, bot, or script that handles user data.
- After adding login, payments, file uploads, or third-party integrations.
- When inheriting a codebase and needing a first risk picture.
- Periodically, alongside dependency updates.

## Workflow

### 1. Map the surface

- List entry points: pages, API routes, webhooks, CLI arguments, file
  imports, message handlers.
- List what data you store: credentials, personal data, tokens, files.
- List trust boundaries: what comes from users, from other services,
  and from your own configuration.

### 2. Check authentication and authorization

- Passwords are hashed with a modern password hashing function, never
  stored or logged in plain text.
- Every protected action checks both who the user is and whether they
  may touch that specific record, not only whether they are logged in.
- Session tokens are random, expire, and are invalidated on logout and
  password change.
- Password reset links are single-use, time-limited, and not guessable.

### 3. Check input handling

- Database queries use parameterized statements or an ORM's safe binding,
  never string concatenation with user input.
- Output shown in web pages is escaped for its context so user content
  cannot become markup or script.
- File uploads validate type and size, get random stored names, and are
  served from a location that cannot execute them as code.
- URLs fetched from user input are restricted, so your server cannot be
  turned into a proxy toward internal addresses.

### 4. Check secrets and configuration

- API keys, tokens, and passwords live in environment variables or a
  secret manager, never committed to the repository.
- Search history too: a secret committed once must be rotated, not just
  deleted in a later commit.
- Debug mode, stack traces, and verbose errors are off in production.
- Default or example credentials are removed before deployment.

### 5. Check dependencies

- Run your ecosystem's audit tool and update packages with known flaws.
- Remove libraries you no longer use; each one is code you vouch for.
- Pin versions and review lockfile changes like code changes.

### 6. Check data protection

- Traffic uses HTTPS, and cookies that carry sessions are marked secure,
  HTTP-only, and with a sensible same-site policy.
- Sensitive fields are not written to logs, analytics, or error reports.
- Backups exist, are encrypted where appropriate, and a restore has
  actually been tested.
- Rate limiting and lockout or delay protect login and reset endpoints.

### 7. Fix, verify, and record

- Fix in order of impact: exposed data and account takeover first.
- Add a test or a manual check proving each fix works.
- Write down what you checked and what remains, so the next audit
  starts from knowledge instead of from zero.

## Quality checks

- [ ] I can list every entry point and every kind of stored data.
- [ ] Authorization is checked per record, not only per login.
- [ ] No secrets exist in code, history, or logs; exposed ones rotated.
- [ ] Dependencies are audited and unused ones removed.
- [ ] Production settings hide internals from error responses.
- [ ] Each fix has a verification step, not just good intentions.

## Common pitfalls

- Auditing only the login page while admin or API routes go unchecked.
- Hiding a button in the interface and calling that authorization.
- Trusting file extensions instead of validating upload content.
- Rotating a leaked key in code but leaving the old one active.
- Adding security headers and libraries without fixing the core logic.
- Treating a scanner's clean report as proof the design is sound.
