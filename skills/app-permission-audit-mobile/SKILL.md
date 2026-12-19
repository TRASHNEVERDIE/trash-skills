---
name: app-permission-audit-mobile
description: Audit camera, microphone, location and photo permissions against what each app actually needs.
---

# Mobile App Permission Audit

Permissions accumulate silently. A quarterly audit by permission type finds overreach faster than app-by-app checks.

## When to use

- Flashlight app wants contacts and location
- Location is always on for shopping apps
- Old apps still hold microphone access
- You are handing the phone to a child or colleague

## Workflow

1. **Audit by permission.**
   Open privacy settings per sensor: location, camera, mic, photos, contacts.
2. **Ask the need question.**
   For each grant, name the feature that breaks without it; no answer means revoke.
3. **Downgrade location.**
   Switch always to while-in-use, and precise to approximate where navigation is not needed.
4. **Limit photo access.**
   Grant selected photos instead of the whole library for social and editing apps.
5. **Revoke dormant apps.**
   Unused apps lose permissions first; delete those unused for months.
6. **Check background refresh.**
   Pair permission cuts with background limits for battery and privacy wins.
7. **Review special access.**
   Accessibility, device admin, VPN and notification-reading deserve separate scrutiny.
8. **Schedule the next audit.**
   Quarterly, and after installing anything that asks for broad access.

## Quality checks

- [ ] Every sensitive grant maps to a named feature
- [ ] Location is while-in-use and approximate by default
- [ ] Photo access is limited where possible
- [ ] Special-access list contains only known apps

## Pitfalls

- Granting all permissions to dismiss prompts faster
- Auditing by app and missing permission clusters
- Forgetting accessibility and admin access
- Breaking navigation by over-restricting maps
