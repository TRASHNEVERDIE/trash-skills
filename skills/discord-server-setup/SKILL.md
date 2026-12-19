---
name: discord-server-setup
description: Set up a Discord server with a clear channel structure, roles, permissions, and onboarding that new members understand in minutes.
---

# Discord Server Setup

A good server answers three questions instantly: what is this place, where do I talk, and what are the rules.

## When to use

- You are launching a community, creator, or project Discord server.
- Channels have multiplied and members cannot find anything.
- Spam bots or raids are hitting open channels.
- Roles and permissions are tangled and mods fear touching them.
- New members join, say nothing, and leave within a day.

## Workflow

1. **Write the server purpose first.**
   One sentence in the server description and welcome channel: who it is for and what happens here.
2. **Design categories before channels.**
   Start with Welcome, Community, Topic channels, Support, and Staff; keep total channels under about 20 at launch.
3. **Build a 3-step onboarding.**
   Rules channel with reaction/button acceptance, a roles picker (interests, pronouns, notifications), then an introductions channel.
4. **Set role hierarchy deliberately.**
   Owner, Admin, Moderator, trusted/helper, member, muted; give each role only the permissions it needs.
5. **Lock down @everyone.**
   Remove @everyone mention, external emoji spam vectors, and channel-creation from base roles; grant extras per channel where needed.
6. **Turn on safety settings.**
   Verification level medium or higher, explicit-media filter, and AutoMod rules for spam links, slurs, and raid patterns.
7. **Create staff-only spaces.**
   Mod chat, mod log channel, and an announcements channel only staff can post in; test with a non-staff alt account.
8. **Add bots sparingly.**
   One moderation/logging bot and one utility bot maximum at first; document what each bot does and who can configure it.
9. **Seed activity before inviting widely.**
   Pre-post welcome, FAQ, a few discussion prompts, and scheduled events so the server does not look empty.
10. **Audit monthly.**
   Delete or archive dead channels, review role permissions, and check AutoMod hits for false positives.

## Quality checks

- [ ] A new member can find rules, pick roles, and post an intro within 3 minutes.
- [ ] @everyone cannot ping everyone or post in announcement channels.
- [ ] Staff channels are invisible to regular members (verified with an alt).
- [ ] AutoMod catches a test spam link and logs it for mods.
- [ ] Channel list fits one screen scroll for a new member.
- [ ] Each bot has a documented purpose and a named owner.

## Pitfalls

- **50 channels on day one.** Empty channels signal a dead server; add channels when a topic overflows, not before.
- **Admin permissions for everyone helpful.** Give the minimum role that does the job; broad admin rights turn one hacked account into a raid.
- **No rules gate.** Open posting on join invites spam bots; a rules-accept step stops most automated abuse.
- **Pinging @everyone for routine posts.** Reserve mass pings for rare, important news or members mute the server permanently.
- **Bots with unclear permissions.** Review each bot's requested permissions; a music bot does not need ban rights.
- **Never testing as a member.** Staff see a different server; always verify the new-member view with an alt.
