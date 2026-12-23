---
name: generate-api-tests
description: Use when adding HTTP-level integration or end-to-end tests for a backend service — picks the workflows, edge cases and failure modes the existing suite misses, and drives the running stack over HTTP only. Not for browser tests or unit tests.
---

# Generate API Tests

Write tests that drive the running service over HTTP and assert on observable behavior.

## Workflow

### Step 1: Learn what exists

Read the API document, the current integration tests and how the repo starts its stack. Follow the existing runner, client, fixtures and file location. List what is already covered and do not duplicate it. Do not edit suites the project treats as fixed.

### Step 2: Choose what to add

Pick the cases that fit the request, starting with the ones that would hurt most in production:

1. **Lifecycle** — create, use, change, end; ended things stay ended
2. **Isolation** — one user's credential or resource never works for another; several resources per user stay independent
3. **Boundaries** — just before and just after an expiry, limit or page edge
4. **Retries and idempotency** — the same request twice, and a retry after a lost response
5. **Concurrency** — conflicting requests sent together leave one legal outcome
6. **Dependency failure** — documented behavior with the cache or database down, and after recovery
7. **Strict input** — wrong types, missing fields, malformed JSON

### Step 3: Write the tests

- One behavior per test, named for the behavior in domain language
- Each test creates its own data and depends on no order
- Read the base URL from configuration
- Assert relationships between timestamps, not exact values
- Shorten TTLs through configuration instead of sleeping for real lifetimes, and leave margin around the boundary
- Mark tests that stop dependencies, so they can run separately and never in parallel with others

### Step 4: Prove they work

Run the new tests, then the whole suite. For each important test, confirm it can fail: break the behavior or the expectation briefly, watch it go red, and restore it.

Report the behaviors covered, the results, and any service bug found. Do not weaken an assertion to hide a bug.

## Common Mistakes

- Reaching into the database or internals to assert, when the API can show the result
- Treating a flaky race test as noise. It may be a real race
