---
name: firebase-basics
description: Build apps with Firebase Auth, Firestore, Storage, and security rules that protect user data.
---

# Firebase Basics

## When to use

- Adding authentication, a realtime database, or file storage to an app.
- Modelling Firestore collections and writing queries with listeners.
- Writing or auditing Firestore and Storage security rules.
- Deploying a web app to Firebase Hosting or adding Cloud Functions.
- Debugging permission-denied errors or unexpected billing usage.

## Workflow

1. Create separate Firebase projects for development and production; keep config values in environment variables per environment.
2. Enable only the services you need (Auth providers, Firestore, Storage) and set a budget alert before launch.
3. Model Firestore data around queries: denormalise read-heavy fields, keep documents small, and avoid unbounded arrays.
4. Write security rules from day one: default deny, then allow owners to read/write only their own documents via `request.auth.uid`.
5. Validate writes in rules (field types, sizes, required fields) because client-side validation can be bypassed.
6. Query with composite indexes where prompted; paginate with `startAfter` cursors instead of loading whole collections.
7. Use realtime listeners (`onSnapshot`) only where live updates matter, and unsubscribe when components unmount.
8. Put privileged logic (payments, admin actions, secrets) in Cloud Functions with the Admin SDK, never in the client.
9. Test rules with the Firebase Emulator Suite and `@firebase/rules-unit-testing` before deploying them.
10. Deploy with the Firebase CLI (`firebase deploy`) from CI, keeping `firestore.rules` and `firestore.indexes.json` in git.

```js
// firestore.rules — owner-only access with basic validation
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/notes/{noteId} {
      allow read, delete: if request.auth != null
        && request.auth.uid == userId;
      allow create, update: if request.auth != null
        && request.auth.uid == userId
        && request.resource.data.title is string
        && request.resource.data.title.size() <= 200;
    }
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

## Quality checks

- [ ] Rules default to deny and are covered by emulator tests.
- [ ] No client code contains admin credentials or service-account keys.
- [ ] Queries are paginated; listeners are unsubscribed on unmount.
- [ ] Budget alerts are set and usage is reviewed after launch.
- [ ] Dev and production projects are separate.
- [ ] Indexes are defined in `firestore.indexes.json` and deployed.

## Pitfalls

- Leaving Firestore in test mode (`allow read, write: if true`) in production.
- Trusting client-side validation or hidden UI to protect data.
- Reading entire collections to filter in the client, inflating bills.
- Storing secrets in client config or Cloud Functions code instead of secret manager / env vars.
- Deeply nested subcollections that make queries and rules hard to reason about.
- Forgetting that the web API key identifies the project — security comes from rules, not hiding the key.
