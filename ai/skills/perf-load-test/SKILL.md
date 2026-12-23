---
name: perf-load-test
description: Use when load-testing a backend service or checking a latency or throughput budget — measures percentiles, errors and database load on the hot path, with warm and cold caches. Use after changing caching, indexing, pooling or a hot endpoint.
---

# Perf / Load Test

Measure whether the hot path meets its budget, and show why it does or does not.

**Run only against a local or disposable stack**, unless the user names another target and confirms it may take load.

## Step 1: Set the budget first

Take the traffic shape and targets from the spec, SLOs or the user: hot endpoint, read/write ratio, requests per second, p50 and p99. If none exist, propose numbers and label them as proposals. Do not choose the budget after seeing the results.

## Step 2: Prepare

1. Confirm the service works. Performance of a broken service means nothing.
2. Create realistic data: many distinct keys, not one hot record.
3. Use a load tool with connection reuse (`k6`, `oha`, `wrk`, `autocannon`). Prefer one the repo already has.
4. Record the hardware, stack, pool sizes, tool, concurrency and duration.

## Step 3: Measure

| Run | Shows |
|---|---|
| Warm steady state, at rising concurrency | p50, p90, p99, max, throughput, where latency bends |
| Burst at peak concurrency | Errors, queueing, pool exhaustion |
| Realistic read/write mix | Whether writes hurt the hot path |
| Cold cache, under load | Depth of the dip, time to recover, stampede |
| Cache stopped, if the service supports it | Real capacity of the database path |
| Contention on one record, if writes take locks | Lock waits and timeouts |

Measure database load before and during each run from a query counter, such as the change in `pg_stat_database.xact_commit` or `pg_stat_statements.calls`. A count of open connections is not a query rate. If database load rises in step with request rate, the cache is not absorbing the hot path.

## Step 4: Find the bottleneck

If throughput stops rising while latency stays flat, suspect the load generator. A client that opens a connection per request often saturates first. Check client CPU, add a second client or switch tools, and until then report the throughput as a **lower bound**.

If the service is the limit, check the cache hit ratio, pool waits, event-loop or thread saturation, missing indexes and lock waits before changing anything.

## Step 5: Report

- Budget against result, per run, with status-code counts
- Database load, idle against loaded
- The bottleneck and the evidence for it
- What the numbers do not prove (laptop hardware, single instance, paths not loaded)

## Common Mistakes

- Reporting averages. Use percentiles.
- Loosening the budget so the run passes.
- Presenting a laptop result as production capacity.
