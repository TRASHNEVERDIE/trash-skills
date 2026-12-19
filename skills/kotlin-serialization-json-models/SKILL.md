---
name: kotlin-serialization-json-models
description: Define Kotlin JSON models with kotlinx.serialization, tolerant parsing, and explicit handling of unknown or missing fields.
---

# Kotlin Serialization Json Models

Server payloads change without asking. Serialization models should tolerate additions, name fields explicitly, and fail loudly on real corruption.

## When to use

- Parsing REST API responses in Android or KMP apps
- Persisting structured settings or cache entries as JSON
- Migrating from Gson or Moshi to kotlinx.serialization

## Key concepts

- @Serializable data classes and @SerialName
- Json configuration: ignoreUnknownKeys, coerceInputValues, explicitNulls
- Polymorphic serialization with sealed classes and class discriminators
- Custom serializers for dates, enums, and legacy formats

## Workflow

1. Mirror the API contract in data classes, using SerialName where JSON names differ from Kotlin style
2. Configure Json to ignore unknown keys so additive server changes do not crash old apps
3. Give new fields defaults so older payloads and caches still parse
4. Model enums defensively with a fallback for unrecognised values
5. Use sealed polymorphic types for discriminated unions instead of nullable field soup
6. Write parsing tests with real sample payloads, including missing and extra fields
7. Log parse failures with the payload shape, never with user secrets

## Quality checks

- Old app versions survive additive server changes
- Unknown enum values degrade gracefully instead of crashing
- Round-trip encode-decode tests pass for every model
- No reflection-based parsing remains in release builds

## Pitfalls

- Depending on Kotlin property names matching JSON by accident
- Making every field nullable to avoid thinking about the contract
- Crashing on unknown keys after a harmless server deploy
- Serializing domain objects with behaviour instead of plain DTOs
