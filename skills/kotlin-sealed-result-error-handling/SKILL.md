---
name: kotlin-sealed-result-error-handling
description: Represent Kotlin success and failure with sealed result types instead of exceptions crossing layer boundaries.
---

# Kotlin Sealed Result Error Handling

Exceptions are for the unexpected; expected failures deserve types. Sealed results force callers to handle every case at compile time.

## When to use

- API and database layers returning typed failures to the UI
- Replacing nullable returns and boolean success flags
- Modelling form validation with multiple specific errors

## Key concepts

- Sealed class or interface with Success and Error subtypes
- Exhaustive when expressions over result types
- Mapping exceptions to domain errors at the data layer
- runCatching with care around cancellation

## Workflow

1. Enumerate the failure modes callers actually handle differently
2. Define a sealed result with data on success and a typed error on failure
3. Catch exceptions at the boundary and map them to domain errors with context
4. Never catch CancellationException as a regular failure
5. Handle results with exhaustive when so new error types break compilation until addressed
6. Keep error messages for users separate from diagnostic detail for logs
7. Unit-test each error path, not only the happy path

## Quality checks

- Every call site handles all error cases, enforced by the compiler
- No raw exception types leak into UI code
- Logs retain the original cause while users see friendly messages
- Cancellation still cancels instead of becoming an error state

## Pitfalls

- Creating a generic Error(String) that loses all structure
- Wrapping every function in results until code becomes unreadable
- Using runCatching around coroutine code and swallowing cancellation
- Returning null for failure and forcing callers to guess why
