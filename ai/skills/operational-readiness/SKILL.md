---
name: operational-readiness
description: Use when reviewing whether a backend service is ready to run in production or be put on call — covers logging, metrics, health checks, shutdown, runbook, SLOs and alerting. Asks "can it be operated?", not "is it secure?".
---

# Operational Readiness Review

Review the service as if you go on call for it tomorrow and did not write it. Can you tell what is happening, notice failure, and act?

The review is read-only by default. Write or change the runbook only if the user asks.

## Review areas

### 1. Logging
- Structured logs, one line per request: method, route, status, latency
- A request ID accepted from upstream or generated, returned to the caller, and present on every log line
- State changes at info; dependency failures at error with enough context to diagnose
- No credentials or personal data. Verify it: run a full workflow and search the output for the secrets you used

### 2. Metrics
- Rate, errors and a latency histogram per endpoint
- Cache hit ratio, if there is a cache. Without it nobody can tune TTLs
- Dependency health: pool saturation, connection errors, query latency

### 3. Health and lifecycle
- Liveness and readiness have separate, documented meanings
- Readiness fails only for dependencies the service cannot work without. An optional cache should not take the service out of rotation
- Shutdown drains in-flight requests; startup tolerates a slow dependency
- Timeouts exist on every outbound call

### 4. Runbook
For each known failure: the symptom, the expected behavior, what to check, what to do, and how to confirm recovery. Cover at least:
- Each dependency down, and recovering
- Cold cache or stampede, and when a cache flush is safe
- A bad configuration deploy, its signature in logs or metrics, and the rollback
- Where logs and dashboards live

### 5. SLOs and alerts
- An availability and a latency objective for the endpoints callers block on
- What the error budget means at real traffic: at 3,000 requests per second, 0.1% is about 180 failures a minute
- Alerts on burn rate, not raw error counts

## Verdict

**Ready**, **Ready with gaps**, or **Not ready**. For each gap state what is missing, why it matters for this service, and the smallest step that closes it. Cite `file:line` or observed output, and mark anything you could not check.

Write the review to `plan/operational-readiness.md`. In chat, give the verdict, the top gaps and the path.

## Common Mistakes

- Accepting documentation as proof. Run the service and look at the real logs and health responses.
- Listing generic best practices that do not matter for this service.
