---
name: podcast-rss-feed-migration-checklist
description: Migrate a podcast RSS feed to a new host without losing subscribers, reviews, or episode history.
---

# Podcast Rss Feed Migration Checklist

Migrate a podcast RSS feed to a new host without losing subscribers, reviews, or episode history.

Feed migration is a redirect operation with many small failure points: GUIDs, artwork, categories, and directory listings must survive the move intact.

## When to use
- Switching podcast hosts or going independent.
- Subscribers must not need to re-subscribe manually.
- Reviews and chart history should carry over.

## Workflow
1. **Export and archive the old feed XML.**
   A saved copy is your reference and rollback insurance.
2. **Preserve episode GUIDs exactly.**
   Changed GUIDs make apps re-download the whole catalog as new.
3. **Set a permanent 301 redirect on the old feed.**
   Directories follow redirects; temporary ones eventually break subscriptions.
4. **Match artwork, categories, and explicit flags.**
   Directory listings update from feed data; mismatches cause rejection.
5. **Verify enclosure URLs serve audio directly.**
   Redirect chains and HTML pages break some podcast apps.
6. **Update feed URL in directories that allow it.**
   Apple Podcasts and others accept new feed submissions tied to the show.
7. **Test subscribe fresh in several apps.**
   Confirm latest episode, back catalog, and artwork all appear.
8. **Keep the old host redirect alive for months.**
   Straggler apps and subscribers migrate slowly; do not cancel early.

## Quality checks
- Existing subscribers receive new episodes without action.
- No duplicate episode downloads from changed GUIDs.
- Directory listings show correct artwork and categories.
- Back catalog audio plays from the new host.

## Pitfalls
- Cancelling the old host before redirects propagate.
- Regenerating GUIDs and flooding subscribers with old episodes.
- Forgetting explicit flags or category mismatches.
- Testing only in one app before announcing the move.
