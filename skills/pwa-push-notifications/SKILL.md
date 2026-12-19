---
name: pwa-push-notifications
description: Implement Web Push with VAPID, permission UX, notification handling, and subscription lifecycle.
---

# Pwa Push Notifications

Implement Web Push with VAPID, permission UX, notification handling, and subscription lifecycle.

## When to use

- Re-engagement via push for orders/messages
- Permission prompt denial rate is high
- Subscriptions go stale/expire

## Workflow

1. Explain value in custom pre-prompt; call Notification.requestPermission only from user gesture after consent
2. Subscribe via pushManager.subscribe with VAPID public key (applicationServerKey); send subscription to server tied to user/device
3. Server sends with web-push library using private VAPID key from secret storage — never in client code
4. Service worker push handler shows notification with title/body/icon/data url; notificationclick focuses/opens correct route
5. Handle 404/410 from push service by deleting subscription; re-subscribe on app load if permission granted but subscription missing
6. Provide in-app notification preferences and easy unsubscribe; respect quiet hours server-side

### Example: Subscribe

```
const sub=await reg.pushManager.subscribe({userVisibleOnly:true,
 applicationServerKey:urlBase64ToUint8Array(VAPID_PUBLIC_KEY)}); await api.saveSubscription(sub);
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Permission requested only after explicit opt-in click
- [ ] Click opens correct deep link, focuses existing tab
- [ ] Expired subscriptions cleaned up server-side

## Pitfalls

- Requesting permission on page load (auto-denied, hard to recover)
- Storing VAPID private key in repo/client
- No unsubscribe path causing spam complaints

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
