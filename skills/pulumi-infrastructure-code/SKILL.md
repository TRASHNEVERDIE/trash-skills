---
name: pulumi-infrastructure-code
description: Define cloud infrastructure in real languages with Pulumi stacks, components, and policy checks.
---

# Pulumi Infrastructure as Code

Define cloud infrastructure in real languages with Pulumi stacks, components, and policy checks.
Work from real constraints, keep secrets in environment variables, and verify behaviour
with tests and measurements rather than assumptions.

## When to use

- Infrastructure logic needs loops and types.
- Teams prefer TypeScript or Python over DSLs.
- Environments differ by configuration.
- Policy must gate dangerous changes.

## Workflow

1. **Component resources for patterns.** Reusable, tested abstractions over raw resources.
2. **Separate stacks per environment.** Config values differ, code stays identical.
3. **Keep secrets in stack config.** Encrypted, never plaintext in the repo.
4. **Preview every change.** Pulumi preview reviewed like a code diff.
5. **Add policy packs.** Deny public buckets and unencrypted storage automatically.
6. **Import existing resources carefully.** State adoption planned, not improvised.
7. **Test components with mocks.** Unit tests assert resource properties offline.

## Example

```typescript
const bucket = new aws.s3.Bucket("assets", {
  acl: "private",
  serverSideEncryptionConfiguration: { rule: { applyServerSideEncryptionByDefault: { sseAlgorithm: "AES256" } } },
});
export const bucketName = bucket.id;
```

## Quality checks

- [ ] Behaviour covered by automated tests at the right level (unit, integration, or end-to-end).
- [ ] Configuration and secrets come from environment variables, never from committed code.
- [ ] Error paths are handled and observable: logs, metrics, or user-facing messages exist.
- [ ] Performance checked with realistic data volume, not only empty development fixtures.
- [ ] Documentation or comments explain the non-obvious decisions for the next maintainer.
- [ ] A rollback or disable path exists before this reaches production users.

## Pitfalls

- Secrets committed in plaintext config.
- One stack shared by prod and experiments.
- Applying without reviewing the preview.
- Copy-pasted resources instead of components.
- State files edited by hand.

## Deliverable

Working code plus tests, a short note on key decisions and trade-offs,
and the exact commands to run, test, and deploy it. State what was verified,
what was assumed, and what still needs a production check.
