---
name: ansible-configuration-management
description: Configure servers idempotently with Ansible roles, handlers, vault, and check-mode discipline.
---

# Ansible Configuration Management

Configure servers idempotently with Ansible roles, handlers, vault, and check-mode discipline.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Servers drift from intended state.
- Setup steps live in shell history.
- Secrets need encrypted storage.
- Changes must preview before applying.

## Workflow

1. **Write idempotent tasks.** Running twice changes nothing the second time.
2. **Organise by roles.** One responsibility per role, variables with sane defaults.
3. **Use handlers for restarts.** Services bounce only when config actually changes.
4. **Encrypt secrets with Vault.** Keys managed outside the repository.
5. **Run check mode first.** Diffs reviewed before real application.
6. **Pin collection versions.** Requirements file so runs are reproducible.
7. **Test roles in containers.** Molecule scenarios for converge and idempotence.

## Example

```yaml
- name: Ensure app config present
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app/app.conf
    mode: "0644"
  notify: Restart app
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Shell tasks that always report changed.
- Secrets in plaintext group vars.
- No check-mode preview before production.
- Roles that configure everything at once.
- Unpinned collections breaking runs silently.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
