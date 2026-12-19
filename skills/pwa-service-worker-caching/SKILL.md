---
name: pwa-service-worker-caching
description: Design service worker caching strategies per resource type with versioning and safe updates.
---

# Pwa Service Worker Caching

Design service worker caching strategies per resource type with versioning and safe updates.

## When to use

- PWA must load offline and update reliably
- Users stuck on stale version after deploy
- API, static, and image caching needs differ

## Workflow

1. Classify routes: precache app shell (HTML/CSS/JS hashed assets), runtime cache images stale-while-revalidate, API network-first with cache fallback, never cache auth POSTs
2. Version caches (app-v3) and delete old caches on activate; use Workbox to avoid hand-rolled bugs
3. Handle update flow: new SW waits, prompt user 'Update available', postMessage SKIP_WAITING, reload on controllerchange once
4. Set navigation fallback to offline.html / shell for SPA routes when offline
5. Test offline in DevTools, deploy new version, verify update prompt and no mixed-version assets
6. Add cache expiration/maxEntries for runtime caches to bound storage

### Example: Workbox routes

```
registerRoute(({request})=>request.destination==='image',new StaleWhileRevalidate({cacheName:'images'}));
registerRoute(({url})=>url.pathname.startsWith('/api/'),new NetworkFirst({cacheName:'api'}));
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] App loads offline after first visit
- [ ] Update prompts and applies cleanly, no stale mix
- [ ] Storage bounded by expiration policies

## Pitfalls

- Cache-first for HTML causing permanently stale app
- Caching API responses containing personal data on shared device
- skipWaiting immediately causing version skew mid-session

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
