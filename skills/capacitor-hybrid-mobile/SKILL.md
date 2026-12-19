---
name: capacitor-hybrid-mobile
description: Wrap web apps for iOS and Android with Capacitor plugins, native bridges, and store-ready builds.
---

# Capacitor Hybrid Mobile Apps

Wrap web apps for iOS and Android with Capacitor plugins, native bridges, and store-ready builds.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- An existing web app needs store presence.
- Native features are few and specific.
- Web and native teams share one codebase.
- Updates should ship without store review where allowed.

## Workflow

1. **Audit native needs first.** Camera, push, files mapped to maintained plugins.
2. **Design plugin fallbacks.** Web implementations so browser builds keep working.
3. **Handle safe areas and keyboards.** CSS env insets and viewport settings tested.
4. **Secure storage via native plugin.** Tokens never in localStorage on device.
5. **Test WebView performance.** Long lists virtualised, images sized for mobile.
6. **Version web and native together.** Bridge compatibility checked per release.
7. **Prepare store assets early.** Icons, splash, privacy labels, review notes.

## Example

```typescript
import { Camera, CameraResultType } from "@capacitor/camera";
const photo = await Camera.getPhoto({ resultType: CameraResultType.Uri });
img.src = photo.webPath ?? "";
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Tokens stored in WebView localStorage.
- Desktop layouts squeezed onto phones.
- Plugins added without maintenance checks.
- No fallback when a plugin is unavailable.
- Store review surprises from missing privacy declarations.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
