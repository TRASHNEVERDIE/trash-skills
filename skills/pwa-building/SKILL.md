---
name: pwa-building
description: Turn a web app into an installable, offline-capable Progressive Web App.
---

# PWA Building

## When to use

- Making a web app installable on phones and desktops.
- Adding offline support for key screens or content.
- Caching static assets and API responses with a service worker.
- Adding an app manifest, icons, and splash screens.
- Debugging why the install prompt or offline mode does not work.

## Workflow

1. Serve the app over HTTPS (or localhost for development); service workers require a secure context.
2. Add a web app manifest with `name`, `short_name`, `start_url`, `display: standalone`, theme colours, and icons at 192px and 512px (including a maskable icon).
3. Link the manifest in the HTML head and add a `theme-color` meta tag matching the manifest.
4. Register a service worker from the page, scoped to the app root, and version your caches (`app-v3`) so updates can clean old ones.
5. Precache the app shell (HTML, CSS, JS, icons) on install; serve navigations cache-first with an offline fallback page.
6. Choose runtime strategies per resource: cache-first for static assets, network-first for HTML/API data, stale-while-revalidate for images.
7. Never cache authenticated or personalised API responses in a shared cache; keep them network-only or in a private, expiring store.
8. Handle updates: when a new service worker waits, prompt the user to refresh instead of silently serving stale code forever.
9. Test offline in DevTools (Application tab, offline toggle), then on a real phone: install, airplane mode, relaunch.
10. Audit with Lighthouse's PWA checks and fix installability blockers before shipping.

```js
// sw.js — versioned precache + runtime strategies
const VERSION = "app-v3";
const SHELL = ["/", "/index.html", "/styles.css", "/app.js", "/offline.html"];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(VERSION).then((cache) => cache.addAll(SHELL)),
  );
  self.skipWaiting();
});

self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(keys.filter((k) => k !== VERSION).map((k) => caches.delete(k))),
    ),
  );
});

self.addEventListener("fetch", (event) => {
  if (event.request.mode === "navigate") {
    event.respondWith(
      fetch(event.request).catch(() => caches.match("/offline.html")),
    );
  }
});
```

## Quality checks

- [ ] Lighthouse reports the app as installable with no blockers.
- [ ] App launches offline and shows a useful shell or offline page.
- [ ] Updating the service worker does not trap users on an old version.
- [ ] Icons render correctly, including maskable safe-zone padding.
- [ ] No private API data is stored in shared caches.
- [ ] Install, launch, and update flows tested on a real device.

## Pitfalls

- Caching everything cache-first, so users never see new content or fixes.
- Forgetting to bump the cache version when the shell changes.
- Missing or wrong-sized icons blocking installability.
- Caching authenticated responses that later leak to another user on the device.
- Registering the service worker with too narrow a scope.
- Testing only in desktop DevTools and missing mobile browser quirks.
