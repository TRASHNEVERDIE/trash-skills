---
name: llm-app-building
description: Build reliable LLM-powered features with structured outputs, guardrails, and evaluation.
---

# LLM App Building

## When to use

- Adding chat, summarisation, extraction, or generation to a product.
- Designing prompts and structured (JSON) outputs.
- Handling cost, latency, rate limits, and provider errors.
- Preventing prompt injection and unsafe or off-topic output.
- Evaluating quality before and after prompt or model changes.

## Workflow

1. Define the task narrowly: input, expected output shape, and what failure looks like. Prefer extraction/classification over open-ended generation where possible.
2. Keep API keys on the server in environment variables; the browser or mobile app calls your backend, never the provider directly.
3. Write a system prompt with role, constraints, and output format; put untrusted user content in clearly delimited user messages.
4. Request structured output (JSON schema / tool calling) and validate it with a schema parser before using any field.
5. Set sensible generation parameters: low temperature for extraction, higher only for creative tasks; cap output tokens.
6. Handle provider errors with timeouts, retries with backoff on 429/5xx, and a graceful fallback message or cached result.
7. Stream responses for chat UX, but still validate the completed output before acting on it (saving, sending, executing).
8. Guard against prompt injection: never let model output trigger privileged actions without separate authorisation checks in code.
9. Log prompts, outputs, latency, and token usage (redacting personal data) so failures can be debugged and costs tracked.
10. Build a small evaluation set of representative inputs with expected outputs; run it on every prompt or model change.

```python
import json
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

SYSTEM = """You extract order details from customer messages.
Reply with JSON only: {"product": string|null, "quantity": number|null}.
If a field is not mentioned, use null. Never invent values."""

def extract_order(message: str) -> dict:
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        temperature=0,
        max_tokens=200,
        response_format={"type": "json_object"},
        messages=[
            {"role": "system", "content": SYSTEM},
            {"role": "user", "content": message},
        ],
        timeout=30,
    )
    data = json.loads(response.choices[0].message.content)
    # Validate shape before trusting it
    assert set(data) <= {"product", "quantity"}
    return data
```

## Quality checks

- [ ] API keys exist only in server environment variables.
- [ ] Outputs are schema-validated before use; invalid output is handled.
- [ ] Timeouts, retries, and rate-limit handling are in place.
- [ ] Token usage and cost per request are logged and reviewed.
- [ ] An eval set exists and passes after prompt/model changes.
- [ ] Model output cannot directly trigger privileged actions.

## Pitfalls

- Shipping the provider API key in frontend or mobile code.
- Parsing free-text output with regex instead of structured outputs.
- Trusting model output as fact without validation or citations.
- No timeout or retry logic, so provider hiccups become user-facing errors.
- Letting user input override system instructions (prompt injection).
- Changing prompts in production with no eval set to catch regressions.
