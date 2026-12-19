---
name: vpn-basics-guide
description: Explain and set up a VPN for privacy on untrusted networks without overstating what it protects.
---

# VPN Basics Guide

A VPN encrypts traffic between a device and the VPN server and hides the device's IP address from
websites. It does not make someone anonymous, stop malware, or fix weak passwords. This skill helps
choose and verify one honestly.

## When to use

- Using cafe, hotel, school, or other shared Wi-Fi
- Working remotely and an employer requires a VPN
- A user asks whether a VPN will stop tracking, viruses, or bans
- Comparing free vs paid VPN claims
- A VPN is connected but sites still see the wrong location

## Workflow

1. **Clarify the goal.**
   Privacy on public Wi-Fi, remote-work access, or location for a service you are allowed to use. The goal decides the provider and settings.
2. **Check the threat model.**
   List what the VPN should hide (local network snooping, ISP visibility) and what it cannot (account logins, cookies, malware, the VPN provider itself).
3. **Choose a reputable provider.**
   Prefer audited no-logs policies, modern protocols (WireGuard/OpenVPN), clear pricing, and apps from official stores. Avoid unknown free VPNs that sell data.
4. **Install from the official source.**
   Download only from the provider site or official app store; verify the publisher name before signing in.
5. **Configure safety settings.**
   Enable kill switch, auto-connect on untrusted Wi-Fi, and DNS leak protection. Disable split tunneling unless there is a clear reason.
6. **Connect and verify.**
   Check the public IP and DNS location changed, test on the actual Wi-Fi, and confirm key apps still work.
7. **Teach the limits.**
   Explain that logged-in accounts still identify the user and downloads can still be malicious.
8. **Maintain it.**
   Update the app, renew before expiry, and remove VPN profiles that are no longer used.

## Quality checks

- [ ] Kill switch tested by disconnecting mid-session
- [ ] IP/DNS check shows the VPN exit, not the home ISP
- [ ] Auto-connect works after reboot
- [ ] User can state two things a VPN does not do
- [ ] No unknown free VPN or sideloaded profile remains

## Pitfalls

- Believing 'no logs' marketing without an audit or policy
- Using a VPN to evade a service ban or regional law
- Leaving split tunneling on so banking bypasses the tunnel
- Forgetting the VPN provider can see traffic metadata
- Paying for lifetime deals from companies with no track record
