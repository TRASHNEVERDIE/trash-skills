---
name: linux-server-basics
description: Set up and operate a Linux server safely with users, SSH, firewall, services, and updates.
---

# Linux Server Basics

## When to use

- Provisioning a fresh VPS or cloud VM for an app or website.
- Hardening SSH, creating users, and configuring a firewall.
- Running an app as a systemd service behind a reverse proxy.
- Debugging disk, memory, log, or permission problems.
- Setting up automatic updates, backups, and basic monitoring.

## Workflow

1. Log in as the provided user, update packages (`sudo apt update && sudo apt upgrade`), and reboot if the kernel changed.
2. Create a personal sudo user, copy your SSH public key to it, and verify you can log in as that user before changing anything else.
3. Harden SSH in `/etc/ssh/sshd_config`: `PasswordAuthentication no`, `PermitRootLogin no`, then `sudo systemctl restart ssh` and test in a second terminal.
4. Enable a firewall allowing only what you serve: `sudo ufw allow OpenSSH`, `sudo ufw allow 80,443/tcp`, `sudo ufw enable`.
5. Install runtime dependencies from the distribution or official repos; pin major versions where the app requires them.
6. Run the app as a dedicated system user via a systemd unit with `Restart=on-failure`, `EnvironmentFile` for secrets, and `WorkingDirectory` set.
7. Put a reverse proxy (nginx or Caddy) in front for TLS, compression, and routing; obtain certificates with Let's Encrypt.
8. Keep secrets in files readable only by the service user (`chmod 600`), never in shell history or world-readable configs.
9. Set up log rotation awareness (`journalctl -u myapp -f`), disk checks (`df -h`, `du -sh`), and memory checks (`free -h`).
10. Enable unattended security updates and schedule backups of data and configs to somewhere off the server; test a restore.

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My App
After=network.target

[Service]
User=myapp
WorkingDirectory=/opt/myapp
EnvironmentFile=/etc/myapp/env
ExecStart=/usr/bin/node server.js
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/opt/myapp/data

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
sudo systemctl status myapp
journalctl -u myapp -n 50 --no-pager
```

## Quality checks

- [ ] Key-only SSH works for a non-root sudo user; password login is disabled.
- [ ] Firewall is active and only intended ports are open (`sudo ufw status`).
- [ ] App restarts automatically on crash and on boot.
- [ ] TLS certificate is valid and auto-renews.
- [ ] Secrets files are `chmod 600` and owned by the service user.
- [ ] Backups exist off-server and a restore has been tested.

## Pitfalls

- Disabling password SSH before confirming key login works, locking yourself out.
- Running the app as root because permissions were easier that way.
- Opening database or admin ports to the whole internet.
- Editing configs without a backup copy to roll back to.
- Ignoring disk usage until logs or uploads fill the volume.
- Skipping updates for months, then facing a huge risky upgrade.
