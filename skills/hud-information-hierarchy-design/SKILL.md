---
name: hud-information-hierarchy-design
description: Design game HUDs with clear hierarchy: vital, contextual, and ambient information placed for glanceability.
---

# HUD Information Hierarchy Design

Design game HUDs with clear hierarchy: vital, contextual, and ambient information placed for glanceability.

Apply it to your own game project, prototype early, and validate with playtests on the target platform before committing production content.

## When to use

- HUD elements compete; players miss health or objectives.
- Everything is on screen all the time.
- HUD unreadable on small screens or for colorblind players.

## Inputs to gather

- Information list ranked by urgency
- Screen sizes and viewing distances
- Diegetic vs. overlay presentation choices

## Workflow

1. **Rank information.** Vital (health), contextual (ammo, objective), ambient (score) tiers with distinct treatment.
2. **Place by glance pattern.** Vitals near crosshair or consistent corner; never scatter related data.
3. **Show contextually.** Fade elements when irrelevant; objective reminders on demand.
4. **Size for distance.** Minimum text/icon sizes tested on smallest target display.
5. **Use shape plus color.** Status icons differ by silhouette, not hue alone.
6. **Respect safe areas.** HUD inside TV safe margins; options to scale HUD size.
7. **Test under stress.** Readability checked during busy combat, not in menus.

## Quality checks

- [ ] Health state readable in peripheral vision.
- [ ] No element overlaps another at any resolution.
- [ ] Colorblind players distinguish all statuses.
- [ ] HUD scale option works without breaking layout.

## Pitfalls

- Every system demanding permanent screen space.
- Tiny text designed on a large monitor.
- Red/green as the only status distinction.
- Objective text covering the play area center.

**Deliverable:** A HUD layout spec with tiers, placement, and scaling rules.
