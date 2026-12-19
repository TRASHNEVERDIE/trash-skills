---
name: nginx-reverse-proxy-config
description: Configure Nginx as reverse proxy with correct headers, timeouts, buffering, and upstream health handling.
---

# Nginx Reverse Proxy Config

Configure Nginx as reverse proxy with correct headers, timeouts, buffering, and upstream health handling.

## When to use

- App behind Nginx has wrong client IPs, timeouts, or upload failures.
- Putting a new service behind Nginx.

## Workflow

1. Set proxy_set_header Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto so app sees real client and scheme.
2. Tune proxy_connect/read timeouts to app p99 plus margin; default 60s may kill long exports.
3. Set client_max_body_size to match upload feature and return clean 413 handling.
4. Decide buffering: on for slow clients, off for streaming/SSE endpoints (proxy_buffering off, long timeout).
5. Use upstream block with keepalive connections to reduce TCP churn.
6. Test with curl through proxy: headers echoed, large upload, websocket upgrade if needed.

## Example

```text
proxy_set_header X-Forwarded-Proto $scheme; proxy_read_timeout 120s;
```

## Quality checks

- [ ] Forwarded headers correct.
- [ ] Timeouts match endpoint needs.
- [ ] Body size intentional.
- [ ] Streaming endpoints unbuffered.

## Pitfalls

- Trusting X-Forwarded-For from internet without stripping.
- Default timeouts on long-running endpoints.
- Missing websocket Upgrade headers.
- Buffering breaking SSE.
## Notes

- Prefer measuring in production-like conditions over guessing; record the numbers that justified each change.
- Keep the change reversible where possible and note the rollback step before starting.
- Use placeholder credentials (for example `REPLACE_ME`) in examples and config samples; never paste real secrets.
- Communicate timing and expected impact to affected teams before disruptive steps.
- After finishing, update the runbook or dashboard so the next person starts from evidence, not memory.
