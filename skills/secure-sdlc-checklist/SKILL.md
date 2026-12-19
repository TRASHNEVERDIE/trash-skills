---
name: secure-sdlc-checklist
description: Embed security checks into software delivery from design to release.
---

# Secure Sdlc Checklist

Embed security checks into software delivery from design to release.

This is defensive guidance: it focuses on prevention, detection, recovery, and safer habits, and it does not cover attacking systems or other people. Adapt the details to your jurisdiction, tools, and risk level, and get qualified legal or professional advice where the stakes are high.

## When to use

- A team ships features fast and bolts security on at the end.
- You need a repeatable checklist rather than improvising under pressure.
- The people involved have mixed technical confidence and need plain language.
- You want evidence that the work was done, not just good intentions.

## Workflow

1. **Threat-model new features that handle auth, payments, or personal data.**
2. **Use vetted libraries and scan dependencies for known vulnerabilities.**
3. **Enforce code review with a security lens for sensitive changes.**
4. **Run static analysis and secret scanning in CI with triage ownership.**
5. **Test authorization boundaries, not just happy paths.**
6. **Protect build pipelines and signing keys as production assets.**
7. **Prepare a vulnerability disclosure contact and patch process.**
8. **Review logs and alerts before launch, not after first incident.**

Work through the steps in order the first time; afterwards, revisit the early inventory and review steps on a regular cadence so the protection does not quietly decay.

## Quality checks

- [ ] Dependency scan gates releases on critical flaws.
- [ ] Secrets never reach the repository.
- [ ] Authorization tests cover cross-user access.
- [ ] Disclosure process is published.
- [ ] A second person has spot-checked the result.
- [ ] Dates, owners, and next review are recorded.

## Pitfalls

- Scanning without anyone owning findings.
- Penetration test once a year as the whole program.
- Copying example code with insecure defaults.
- Letting deadlines waive checks silently.
- Treating a one-time setup as permanent; accounts, devices, and threats change.
- Skipping documentation, which makes the next person start from zero.
