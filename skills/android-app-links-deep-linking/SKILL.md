---
name: android-app-links-deep-linking
description: Verify Android App Links so HTTPS URLs open the right app screen, with a web fallback when the app is absent.
---

# Android App Links Deep Linking

Verified App Links remove the disambiguation dialog and make shared links feel native. Verification depends on a correct assetlinks.json on your domain.

## When to use

- Sharing product, profile, or article URLs that should open in the app
- Email and SMS links that land on specific in-app content
- Migrating from custom URL schemes to HTTPS links

## Key concepts

- Intent filters with android:autoVerify and VIEW, DEFAULT, BROWSABLE categories
- Digital Asset Links file at /.well-known/assetlinks.json
- SHA-256 signing certificate fingerprints for release and debug keys
- adb shell pm get-app-links for verification status

## Workflow

1. Inventory every URL pattern the app should claim and keep it narrower than your whole domain
2. Add intent filters with scheme https, your host, and specific path prefixes
3. Publish assetlinks.json listing the package name and release signing fingerprint
4. Include the Play App Signing fingerprint, not only your upload key
5. Verify with pm get-app-links and fix states other than verified before release
6. Parse link parameters defensively and route unknown paths to a safe home screen
7. Keep the web page fully functional for users without the app

## Quality checks

- Tapping a link in Messages or Chrome opens the app with no chooser dialog
- Uninstalling the app makes the same link open the website cleanly
- Links with missing or tampered parameters do not crash or expose private data
- Both debug and release builds verify against their respective fingerprints

## Pitfalls

- Claiming the entire domain so password-reset or marketing pages get hijacked into the app
- Forgetting the Play signing fingerprint, so verification fails only in production
- Serving assetlinks.json with redirects or the wrong content type
- Trusting deep-link parameters for authorization instead of checking the signed-in user
