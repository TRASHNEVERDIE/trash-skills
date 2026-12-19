---
name: pwa-install-prompt-ux
description: Implement installable PWA criteria and a respectful custom install prompt with dismissal handling.
---

# Pwa Install Prompt Ux

Implement installable PWA criteria and a respectful custom install prompt with dismissal handling.

## When to use

- Users should install app to home screen
- Browser default prompt appears at bad moment or never
- iOS Safari needs manual instructions

## Workflow

1. Meet installability: manifest with name, icons 192/512 (maskable), start_url, display standalone, HTTPS, service worker with fetch handler
2. Capture beforeinstallprompt, preventDefault, show custom button only after user engagement (e.g. second visit / completed action)
3. Remember dismissal with timestamp; do not re-prompt for at least 30 days or until major feature
4. Detect iOS Safari (no beforeinstallprompt): show instructions sheet Share → Add to Home Screen
5. Track appinstalled event and hide prompt; detect standalone display-mode to hide install UI in installed app
6. Test manifest in DevTools Application panel; fix icon purpose/sizes warnings

### Example: Deferred prompt

```
let deferred; addEventListener('beforeinstallprompt',e=>{e.preventDefault();deferred=e;showInstallBtn();});
installBtn.onclick=async()=>{deferred.prompt();await deferred.userChoice;};
```

Adapt names, values, and thresholds to your project; keep placeholders out of production secrets and configuration.

## Quality checks

- [ ] Install prompt appears contextually, not on first paint
- [ ] Dismissed users not nagged repeatedly
- [ ] iOS users get clear manual steps

## Pitfalls

- Prompting immediately on landing hurting conversion
- Missing maskable icon causing ugly cropped icon
- Showing install UI inside already-installed app

## Notes

- Verify behavior in the browsers and devices your audience actually uses, not only the latest desktop release.
- Prefer the simplest approach that passes the quality checks above; add complexity only when measurements justify it.
