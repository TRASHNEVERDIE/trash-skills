---
name: deployment-basics
description: Host a small app with environment variables, HTTPS, and a rollback plan.
---

# Deployment Basics

Deploying means your app runs for real users: a server, a domain, HTTPS, and logs. Keep
the first deployment boring and reversible.

## When to use

- Putting a bot, API, or website online
- Moving from localhost to a VPS or platform host
- Setting up a custom domain with HTTPS
- Updating a live app without downtime drama

## Workflow

1. **Choose the simplest host.**
   Static hosting for sites, a small VPS or PaaS for backends; match cost to traffic.
2. **Externalise configuration.**
   Environment variables for secrets and settings; never commit them.
3. **Pin dependencies.**
   Lockfiles committed, runtime version specified, builds reproducible.
4. **Automate the deploy steps.**
   One script or CI pipeline: pull, install, migrate, restart, health-check.
5. **Enable HTTPS.**
   Free certificates via Let's Encrypt or the platform; redirect HTTP to HTTPS.
6. **Add health checks and logs.**
   An endpoint that reports OK, logs you can actually read after an incident.
7. **Back up before migrating.**
   Database snapshot before schema changes; know the restore command.
8. **Plan rollback.**
   Keep the previous release ready; practise reverting before you need it.
9. **Monitor lightly.**
   Uptime check and error alerts to your own chat or email.

## Quality checks

- [ ] Fresh deploy from scratch works by following your own README
- [ ] Secrets exist only in the host's environment settings
- [ ] HTTPS valid, no mixed-content warnings
- [ ] Rollback tested, not just theorised

## Pitfalls

- Editing code directly on the production server
- Running as root with password SSH login
- No backups until after the first data loss
- Deploying late at night with no time to fix issues
