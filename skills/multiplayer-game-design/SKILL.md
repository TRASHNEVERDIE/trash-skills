---
name: multiplayer-game-design
description: Design multiplayer games with clear roles, fair matchmaking, anti-griefing, and network-aware mechanics.
---

# Multiplayer Game Design

Multiplayer design is social design plus netcode constraints. Decide session size, cooperation or competition, and how strangers behave when losing, before building features.

## When to use

- Planning co-op, versus, or party multiplayer modes and session flow.
- Choosing client-server, peer-to-peer, or relay architecture at design level.
- Designing matchmaking, roles, communication, and comeback mechanics.
- Preventing griefing and toxic communication.

## Workflow

1. **Define the social contract** — Player count, session length, co-op vs competitive, drop-in/out, and what losing feels like.
   - Design for strangers, not only friends on voice chat.

2. **Pick network model early** — Authoritative server for competitive integrity; listen server or P2P only where stakes are low.
   - Latency budget shapes which mechanics are viable.

3. **Design latency-tolerant mechanics** — Favour projectiles, telegraphs, and generous hit validation over frame-perfect reactions online.
   - Test at 100-200ms simulated ping, not only LAN.

4. **Create role interdependence** — Roles or tools that need each other, shared objectives, and visible contribution feedback.
   - Solo-carry design makes teammates feel useless.

5. **Plan matchmaking and ranks** — Skill rating, queue time trade-offs, party balancing, and placement matches; show queue status honestly.
   - A fair match in 2 minutes beats a stomp in 10 seconds.

6. **Build communication safely** — Ping systems and preset phrases first; voice/text with mute, block, report, and profanity filtering.
   - Never force voice chat for core coordination.

7. **Handle leaving and griefing** — Reconnect windows, backfill or AI fill, leaver penalties that escalate, and anti-team-kill rules.
   - One leaver should not ruin nine other sessions.

8. **Test with real conditions** — Playtests across regions, NAT types, packet loss, and mixed skill; log disconnect reasons.
   - Closed beta with strangers reveals behaviour friends hide.

## Quality checks

- [ ] Matches start quickly, end decisively, and feel fair to losers.
- [ ] Core mechanics remain fun at realistic ping and packet loss.
- [ ] Players can coordinate without voice chat.
- [ ] Leaving, griefing, and cheating have detection and consequences.
- [ ] New players are matched and onboarded without being farmed.

## Pitfalls

- **Designing for LAN**: Mechanics tuned at 0ms collapse online; simulate latency from day one.
- **Trusting clients**: Client-authoritative competitive games invite cheating; validate on server.
- **Snowball without comeback**: Early leads that guarantee victory make players quit early.
- **Forced voice**: Excludes many players and invites harassment; provide ping alternatives.
- **No moderation plan**: Report/block/mute are launch features, not post-launch wishes.
