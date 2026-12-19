---
name: livestream-backup-encoder-failover
description: Set up a backup encoder path so a hardware or software failure does not end the stream.
---

# Livestream Backup Encoder Failover

## When to use

Use for scheduled shows, launches, and any stream with sponsors or a
waiting audience. Failover is planned before the show, not
improvised during a crash.

## Workflow

1. Identify single points of failure: streaming PC, encoder
   software, capture card, network link, and power; rank them by
   likelihood.
2. Prepare a second encoder, even a laptop with a basic scene, pre-
   configured with the same stream key destination or a backup
   ingest.
3. Use a platform or restream service that supports backup ingest
   or automatic failover where available, and test the switch with
   a private stream.
4. Keep a holding scene with music and a 'back shortly' message
   ready on both encoders so viewers see intent, not a frozen
   frame.
5. Write a one-page failover runbook: who switches, in what order,
   and what the host says while it happens.
6. Rehearse the switch once per quarter; untested failover usually
   fails on a stale key or wrong audio device.
7. After any incident, log cause, downtime, and viewer impact, then
   fix the root cause before the next scheduled show.

## Quality checks

- Backup encoder is configured, updated, and tested privately.
- Holding scene exists on both paths.
- Runbook names an owner for the switch.
- Stream keys and ingest URLs are verified current.

## Pitfalls

- A backup that shares the same PC and network is not a backup.
- Discovering expired keys during an outage doubles downtime.
- Switching without telling viewers looks like the show ended.
- Never rehearsing means the first real failover is also a first
  rehearsal.
