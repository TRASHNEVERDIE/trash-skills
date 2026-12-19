---
name: apk-security-analysis
description: Inspect an Android APK you own or received for safety signals before installing it.
---

# APK Security Analysis

This is a defensive skill: it helps you decide whether an APK is safe to
install on your own device, and helps developers audit their own apps.
It does not cover modifying, repackaging, or bypassing protections in
other people's apps.

## When to use

- Someone sends you an APK outside an official app store and you want to
  check it before installing.
- You built an app and want to verify what your release build contains.
- An installed app behaves strangely and you want to review its permissions.
- You are comparing two versions of your own app for unexpected changes.

## Safety first

- Do not install an untrusted APK on your main phone to "see what happens".
- Prefer a spare device or an emulator with no personal accounts signed in.
- Keep the file as-is; analysis reads it, it does not need to run it.
- If the source is unknown and the app asks for sensitive access, the
  safest answer is usually to delete it and use the official store version.

## Workflow

### 1. Verify the source

- Where did the file come from? A link in a random message is a red flag.
- Does the developer publish the same app in an official store?
- Compare the package name with the official listing. Lookalike names and
  extra suffixes are common in fakes.

### 2. Check basic identity

- File size far smaller or larger than the official version deserves a
  question, though size alone proves nothing.
- Signing certificate: updates to an installed app must share the same
  signer. A different signer for the "same" app is a strong warning sign.
- Version number and build date should make sense for the claimed release.

### 3. Review requested permissions

Open the manifest summary with an APK inspection tool and ask, for each
permission, "does this app's job need this?"

High-attention permissions include:

- Reading SMS or call logs (often abused to steal one-time codes).
- Accessibility service access (can observe and control the screen).
- Installing other packages or acting as a device administrator.
- Reading contacts, precise location in the background, or the microphone
  for an app with no obvious reason.
- Drawing over other apps (used by some fake login screens).

A flashlight asking for contacts and SMS is telling you something.

### 4. Look at components and network clues

- Exported activities, services, and receivers widen the attack surface;
  in your own app, export only what must be reachable from outside.
- Hardcoded server addresses in your own build should match your real
  infrastructure; unknown domains deserve investigation.
- Cleartext traffic allowed in a release build is a weakness to fix in
  your own app, since it exposes data on untrusted networks.

### 5. Scan with reputable tools

- Upload the file hash, or the file itself if you are comfortable sharing
  it, to a well-known multi-engine scanning service and read the verdicts.
- Treat a single obscure detection as a hint, and many detections as a
  clear no. Treat zero detections as "no known signature", not as proof
  of safety for a brand-new file.

### 6. Decide and document

- Install, install only in isolation, or reject. Write down why.
- For your own app, turn findings into fixes: trim permissions, remove
  debug flags from release builds, and confirm no test keys shipped.

## Quality checks

- [ ] I know where the file came from and who claims to publish it.
- [ ] Package name and signer match the official version, if one exists.
- [ ] Every sensitive permission has a believable reason.
- [ ] I checked a reputable scanner and read more than the headline score.
- [ ] I did not test-install on a device with my real accounts.

## Common pitfalls

- Trusting the app icon and name; both are trivial to copy.
- Assuming "no scanner flagged it" means safe.
- Ignoring accessibility or device-admin requests because the app
  "needs it to work" without asking why.
- Installing an update APK whose signer differs from the installed app.
- Sharing a private or unreleased APK of your own to public scanners
  without thinking about who can then download it.
