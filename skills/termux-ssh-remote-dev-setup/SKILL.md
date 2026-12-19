---
name: termux-ssh-remote-dev-setup
description: Set up SSH access to and from Termux for remote development, file transfer, and port forwarding on your own devices.
---

# Termux Ssh Remote Dev Setup

Termux can run an SSH server on your phone and act as an SSH client to your machines. Key-based auth and network awareness keep it safe.

## When to use

- Editing code on a phone from a laptop keyboard over SSH
- Transferring files between phone and computer with scp or rsync
- Reaching a home server or VPS from Termux

## Key concepts

- openssh package, sshd on port 8022 in Termux
- ssh-keygen ed25519 keys and authorized_keys
- ssh config aliases and port forwarding with -L and -R
- termux-wake-lock for long sessions

## Workflow

1. Install openssh and generate an ed25519 key pair on each device
2. Copy public keys to authorized_keys; disable password authentication
3. Run sshd in Termux and note it listens on port 8022, not 22
4. Add host aliases in ~/.ssh/config so connections are one word
5. Use rsync over SSH for incremental file sync with --dry-run first
6. Acquire a wake lock for long transfers and release it after
7. Only expose SSH on trusted networks or through a VPN, never port-forward it to the open internet casually

## Quality checks

- Key-based login works both directions without passwords
- File transfers resume or verify with checksums
- Sessions survive brief network drops or reconnect cleanly
- No password authentication is accepted by the Termux server

## Pitfalls

- Reusing one private key across every device
- Port-forwarding the phone's SSH server to the public internet
- Forgetting Android battery optimisation kills sshd in the background
- Storing private keys in shared storage other apps can read
