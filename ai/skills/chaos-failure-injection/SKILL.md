---
name: chaos-failure-injection
description: Use when verifying how a backend service behaves as its dependencies fail — injects database and cache outages, kills, freezes, stale cache data, clock skew and lost responses into a local stack, and checks correctness and availability. Use after changing failure-handling, caching or retry code.
---

# Chaos / Failure Injection

Acceptance suites usually test a healthy stack. This skill breaks the dependencies on purpose and checks that the service never gives a wrong answer and recovers without help.

**Run only against a local or disposable stack.** The scenarios kill processes and flush data. If the target could be shared, stop and ask.

## Step 1: Write the failure contract

Before injecting anything, write down from the spec, docs and code:

- **Invariants** — answers that must never happen in any state (a revoked credential accepted, a payment applied twice, an acknowledged write lost)
- **Degraded behavior** — what each endpoint should do when each dependency is down: keep working, fail closed with `503`, or serve stale data
- **Source of truth** — which store wins when two disagree

If the project never decided one of these, report it as a finding.

## Step 2: Run the scenarios that apply

| Scenario | Inject | Check |
|---|---|---|
| Dependency stopped | `docker compose stop <dep>` under traffic | Documented degraded behavior; the service process stays alive |
| Dependency killed | `docker compose kill <dep>`, then start | Acknowledged writes survive; the service reconnects without a restart |
| Dependency frozen | `docker compose pause <dep>` | Requests time out within a bound; no false success; full recovery on unpause |
| Service killed mid-request | `docker compose kill <service>` | No partial writes visible after restart |
| Writes during a cache outage | Stop the cache, change or delete data, start the cache | Old entries do not come back. Test a graceful restart too: Redis can reload a snapshot that predates the change |
| Stale or poisoned cache | Write an old value back into the cache by hand | The invariant holds, or the staleness window is bounded and documented |
| Cold-cache stampede | Flush the cache, then burst reads on one key and on many | Brief miss spike; bounded database load; no error storm |
| Lost response | Complete a write, discard the response, retry | Documented idempotency or retry behavior |
| Concurrent retry race | Fire the conflicting requests together, many times | Exactly one legal outcome each time; no torn state |
| Clock skew | Shift one instance's clock, or inject a clock | Expiry stays consistent across instances |
| Random churn | Stop and start a dependency repeatedly under traffic | Transient `503`s are acceptable; an invariant violation never is |

After each scenario, restore the stack and re-check every invariant. Many bugs appear only after recovery.

## Step 3: Report

For each scenario give the invariant, the fault, the observed statuses and state, and a verdict: **held**, **violated**, or **inconclusive** with the reason. List the scenarios you skipped.

For a violation, reproduce it minimally, fix the root cause if the user asked for fixes, and add a regression test.

## Common Mistakes

- Checking only HTTP responses. Confirm the service process survived: in Node, an `error` event with no listener on a connection pool kills the process when the database drops its connections.
- Calling a harness bug a service failure. Reproduce by hand before reporting.
- Testing only clean stops. Stop, kill and pause exercise different code paths.
- Leaving the stack paused, skewed or half-stopped afterwards.
