---
name: termux-phone-coding
description: Code and run automation on Android with Termux, safely and within battery limits.
---

# Termux Phone Coding

Termux turns an Android phone into a small Linux terminal for Python, Node, Git, and
SSH. Great for learning and light automation when no PC is available.

## When to use

- Practising Python or JavaScript on your phone
- Running a personal script or small bot you own
- Using Git to sync projects between phone and PC
- SSH-ing into your own server or home PC

## Workflow

1. **Install from a trusted source.**
   Use F-Droid or GitHub releases; the old Play Store build is outdated.
2. **Update packages first.**
   Run `pkg update && pkg upgrade`, then install only what you need.
3. **Set up storage access.**
   Run `termux-setup-storage` once; keep projects in home, exports in shared storage.
4. **Install your stack.**
   For example `pkg install python git nodejs`; verify versions afterwards.
5. **Use a phone-friendly editor.**
   Edit in a code editor app or `nano`; avoid huge files on small screens.
6. **Manage long-running jobs.**
   Use `tmux` so sessions survive; expect Android to kill background work.
7. **Mind battery and data.**
   Schedule heavy jobs while charging on Wi-Fi; add sleep intervals to loops.
8. **Back up your home folder.**
   Push projects to Git regularly; uninstalling Termux deletes its files.

## Quality checks

- [ ] Scripts restart cleanly after Termux is closed and reopened
- [ ] Projects are in Git or backed up outside the app
- [ ] No script runs an infinite tight loop draining battery
- [ ] Secrets live in environment files excluded from Git

## Pitfalls

- Running untrusted one-liner install scripts from chat groups
- Storing the only copy of a project inside Termux
- Assuming background processes run forever on Android
- Granting storage access to scripts you have not read
- Tip: keep a small `notes.txt` of commands that worked on your phone,
  so reinstalling or switching devices takes minutes, not hours.
