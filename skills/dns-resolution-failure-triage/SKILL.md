---
name: dns-resolution-failure-triage
description: Diagnose 'connected but no websites' by separating DNS, gateway and raw connectivity faults.
---

# DNS Resolution Failure Triage

If chat apps work but browsers fail, name resolution is a prime suspect. Test by number, then by name.

## When to use

- Browser says server DNS address could not be found
- Some apps work while websites do not load
- Problem started after changing router or VPN
- Only one device cannot open sites

## Workflow

1. **Test raw connectivity.**
   Ping the router gateway, then a public IP, to confirm the path beyond the home works.
2. **Test name lookup.**
   Resolve a well-known hostname with nslookup or dig and note which server answers.
3. **Compare devices.**
   If only one device fails, inspect its manual DNS, VPN and private-DNS settings.
4. **Check router DNS.**
   Confirm the router hands out valid resolvers via DHCP and is not pointing at a dead server.
5. **Try a public resolver.**
   Temporarily set a reputable public DNS on one device and retest the same sites.
6. **Flush caches.**
   Clear the OS and browser DNS cache after any resolver change.
7. **Hunt captive portals.**
   Open a plain HTTP page on hotel or campus networks to trigger the login portal.
8. **Make the fix permanent.**
   Apply the working resolver at router level or remove the broken manual entry.

## Quality checks

- [ ] Hostname resolution succeeds consistently
- [ ] Fix applied where all affected devices inherit it
- [ ] VPN and private DNS settings are intentional
- [ ] Retest covers several sites, not one cached page

## Pitfalls

- Reinstalling the browser for a network-wide DNS fault
- Leaving a random DNS from a tutorial on one device forever
- Confusing a captive portal with an outage
- Changing DNS when the gateway itself is unreachable
