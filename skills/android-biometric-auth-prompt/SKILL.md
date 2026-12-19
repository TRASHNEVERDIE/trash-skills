---
name: android-biometric-auth-prompt
description: Gate sensitive Android actions with BiometricPrompt, strong authenticators, and a safe PIN or password fallback.
---

# Android Biometric Auth Prompt

Biometrics unlock convenience, not identity proof for your server. Bind the prompt to a cryptographic key when the protected data matters.

## When to use

- Unlocking a banking, notes, or password-vault app after first login
- Confirming payments, deletions, or settings changes
- Re-authenticating after a timeout or app backgrounding

## Key concepts

- BiometricPrompt with BIOMETRIC_STRONG or DEVICE_CREDENTIAL authenticators
- BiometricManager.canAuthenticate capability checks
- CryptoObject wrapping a Keystore cipher for key-bound unlock
- Negative button and error codes such as ERROR_LOCKOUT

## Workflow

1. Check canAuthenticate and handle no-hardware, none-enrolled, and unavailable states distinctly
2. Offer enrolment guidance when no fingerprint or face is registered, without blocking the app
3. Set a clear title, subtitle, and negative button; never hide the fallback path
4. For vault data, generate a Keystore key requiring user authentication and decrypt only inside the success callback
5. Handle lockout and cancellation by falling back to PIN or password after a cooldown
6. Re-lock on backgrounding or timeout according to the sensitivity of the screen
7. Never send biometric data anywhere; the system only returns success or failure

## Quality checks

- Cancelling, failing, and lockout paths all reach a usable fallback
- Enrolling a new fingerprint invalidates keys that were bound to the old set
- The prompt does not appear over sensitive content already visible behind it
- TalkBack users can complete or cancel the prompt

## Pitfalls

- Treating a biometric success as server authentication without a signed challenge
- Allowing weak face unlock for high-value actions that need BIOMETRIC_STRONG
- Looping the prompt immediately after cancellation, frustrating the user
- Storing the app PIN in plain SharedPreferences as the fallback
