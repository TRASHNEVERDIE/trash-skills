---
name: oauth2-oidc-integration
description: Integrate OAuth 2.0 and OpenID Connect with authorization code flow, PKCE, and token validation discipline.
---

# OAuth 2.0 and OIDC Integration

Integrate OAuth 2.0 and OpenID Connect with authorization code flow, PKCE, and token validation discipline.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Users sign in with an identity provider.
- APIs must validate access tokens.
- Mobile apps need secure flows.
- Refresh tokens require rotation.

## Workflow

1. **Use authorization code with PKCE everywhere.** Implicit flow is retired.
2. **Validate ID tokens fully.** Issuer, audience, expiry, nonce, and signature via JWKS.
3. **Keep tokens out of localStorage.** HttpOnly cookies or platform secure storage.
4. **Rotate refresh tokens.** Reuse detection revokes the whole family.
5. **Request minimal scopes.** Consent screens users can actually understand.
6. **Handle clock skew and key rotation.** JWKS cached with refresh on unknown kid.
7. **Test failure paths.** Expired, revoked, and wrong-audience tokens all rejected.

## Example

```javascript
const { code_verifier, code_challenge } = generatePkce();
const url = `${issuer}/authorize?response_type=code&client_id=${clientId}`
  + `&code_challenge=${code_challenge}&code_challenge_method=S256`;
// Exchange code + verifier server-side; secrets stay in env vars.
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Implicit flow for single-page apps.
- Access tokens stored in localStorage.
- Skipping audience or issuer validation.
- Refresh tokens that never rotate.
- Client secrets embedded in mobile apps.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
