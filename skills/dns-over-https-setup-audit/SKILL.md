---
name: dns-over-https-setup-audit
description: Enable and verify DNS over HTTPS in browsers and operating systems without breaking local services.
---

# Dns Over Https Setup Audit

Encrypted DNS improves privacy on untrusted networks, but it can bypass local filtering, split DNS, and captive portals.

## When to use

- Setting up a laptop for travel on hotel and cafe WiFi
- Checking whether a browser is really using encrypted DNS
- Local printer or NAS names stop resolving after a DNS change

## Workflow

1. Decide the goal first: privacy from the local network, filtering, or both.
2. Enable DoH in the browser and note the provider chosen.
3. Verify with a DNS leak test page that queries go to the intended provider.
4. Test local names such as a NAS or printer; add local exceptions if they break.
5. Check captive portal sign-in on a test network, since DoH can block the login page.
6. On managed work devices, confirm policy allows changing DNS at all.
7. Document the setting so it can be reverted when troubleshooting later.

## Quality checks

- Leak test shows the chosen provider, not the ISP resolver.
- Local devices still reachable by name or by reserved IP.
- Captive portal flow tested before travel.

## Pitfalls

- Assuming DoH hides browsing from the destination site or employer.
- Enabling DoH on top of a VPN and leaking queries outside the tunnel.
- Forgetting the change months later when local names fail.

## Worked example

Example: after enabling DoH, a home NAS name failed; adding a local DNS exception restored it while public queries stayed encrypted.

## Stop and escalate

- Stop if data loss, swelling batteries, burning smells, or account lockout is possible; back up or seek qualified repair first.
- Escalate with your notes: symptoms, timestamps, tests already run, and exact error messages.
- Change one variable at a time so the fix, when it comes, is identifiable and repeatable.
