---
name: nginx-tls-certificate-renewal
description: Automate TLS certificate issuance and renewal for Nginx with monitoring before expiry.
---

# Nginx Tls Certificate Renewal

Automate TLS certificate issuance and renewal for Nginx with monitoring before expiry.

## When to use

- Certificate expired or renewal is manual and fragile.
- Setting up HTTPS for a new domain.

## Workflow

1. Use ACME (certbot/lego) with webroot or DNS challenge; DNS required for wildcards.
2. Automate renewal via systemd timer/cron and reload Nginx only after successful renew (deploy hook).
3. Monitor days-to-expiry with alert at 21 and 7 days; renewal failure must page before expiry.
4. Enable TLS1.2+ only, strong ciphers via Mozilla intermediate profile, and HSTS after confirming HTTPS everywhere.
5. Test renewal dry-run and confirm chain completeness with openssl s_client.
6. Document manual fallback steps if ACME provider is down near expiry.

## Example

```text
certbot renew --dry-run  # then check timer: systemctl list-timers
```

## Quality checks

- [ ] Auto-renewal with reload hook.
- [ ] Expiry alerting at 21/7 days.
- [ ] Dry-run renewal tested.
- [ ] Modern TLS profile applied.

## Pitfalls

- Manual renewal remembered by one person.
- HSTS enabled before HTTPS works on subdomains.
- Expired intermediate chain.
- No alert until browser errors.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
