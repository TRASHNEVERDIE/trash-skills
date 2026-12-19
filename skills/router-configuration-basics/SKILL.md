---
name: router-configuration-basics
description: Configure a home router for strong Wi-Fi security, coverage, and easy maintenance.
---

# Router Configuration Basics

The router guards every device in the home. A fifteen-minute configuration pass prevents the most
common home-network problems.

## When to use

- New router or new internet connection
- Wi-Fi dead zones or frequent drops
- Unknown devices appear on the network
- Default network name and password still in use
- Setting up guest access for visitors

## Workflow

1. **Change admin credentials.**
   Replace the default router admin password and store it in a password manager.
2. **Update firmware.**
   Install the latest firmware from the manufacturer and enable automatic updates if available.
3. **Set strong Wi-Fi security.**
   Use WPA3, or WPA2-AES if older devices require it; choose a long passphrase and a network name that reveals nothing personal.
4. **Disable risky features.**
   Turn off WPS, remote management from the internet, and UPnP unless a specific device truly needs it.
5. **Create a guest network.**
   Visitors and smart-home gadgets go on guest/IoT SSIDs, isolated from computers and storage.
6. **Place for coverage.**
   Central, elevated, away from metal and microwaves; add a wired access point or mesh node rather than cranking power.
7. **Reserve addresses for key devices.**
   Use DHCP reservations for printers, cameras, and servers so they are easy to find.
8. **Back up the configuration.**
   Export settings after setup so a reset does not mean starting from zero.

## Quality checks

- [ ] Admin password changed and firmware current
- [ ] WPA3/WPA2-AES with a long passphrase
- [ ] WPS and internet remote management off
- [ ] Guest network works and cannot reach main devices
- [ ] Config backup saved and coverage tested in problem rooms

## Pitfalls

- Leaving the ISP default Wi-Fi password on the sticker
- Hiding the SSID and thinking that adds security
- One shared password for family, guests, and cameras
- Placing the router in a metal cabinet in the corner
- Port-forwarding devices without understanding the exposure
