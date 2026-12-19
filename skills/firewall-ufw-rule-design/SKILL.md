---
name: firewall-ufw-rule-design
description: Design UFW firewall rules with default deny, least-privilege ports, and safe remote changes.
---

# Firewall Ufw Rule Design

Design UFW firewall rules with default deny, least-privilege ports, and safe remote changes.

## When to use

- Opening ports for a new service on Ubuntu/Debian.
- Audit shows unexpected open ports.

## Workflow

1. Set default deny incoming, allow outgoing; then allow SSH first before enabling to avoid lockout.
2. Allow only required ports, scoped by source IP for admin/database ports whenever possible.
3. Never expose database/cache ports publicly; bind them to localhost or private network instead.
4. Add comments to rules (ufw allow ... comment) so future audits know why each port is open.
5. Review ufw status numbered quarterly and remove stale rules.
6. Test from external host: allowed ports reachable, others filtered.

## Example

```text
ufw default deny incoming; ufw allow OpenSSH; ufw enable
```

## Quality checks

- [ ] SSH allowed before enable.
- [ ] Admin ports source-scoped.
- [ ] DB ports not public.
- [ ] Rules commented and reviewed.

## Pitfalls

- Enabling UFW before allowing SSH remotely.
- Opening 3306/5432 to 0.0.0.0/0.
- Allow-all rule left from debugging.
- Docker bypassing UFW via iptables surprises.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
