---
name: contract-test
description: Use when verifying that a running HTTP service honors its written API contract (OpenAPI or equivalent) — checks paths, methods, status codes, fields and error bodies against the live service. Use after the API surface changes or before a release.
---

# Contract Test

Check that the running service speaks exactly the contract in its API document. This is narrower than an acceptance suite: it covers the shape of the API, not business semantics.

## Workflow

### Step 1: Find the contract and start the service

1. Locate the contract (`openapi.yaml`, `openapi.json`, or the document the user names). If there is none, stop and say so; do not infer a contract from the code under test.
2. Start the service the way the repo documents and wait for its health endpoint. Target a local or disposable environment, because the checks create and delete data.
3. Use the project's own contract tests if they exist. Otherwise send the requests below.

### Step 2: Check every operation

For each path and method in the document:

| Check | Expect |
|---|---|
| Valid request | Documented success status; every required field present with the right type |
| Missing required field, wrong type, out-of-range value, unknown field | Documented client-error status and error body |
| Malformed JSON, or a body that is not an object | Client error, never a 500 |
| Missing, invalid, or another resource's credentials | Documented auth status, with no detail that helps an attacker |
| Repeated call to an operation documented as idempotent | Same documented result |
| Empty-body responses (`204`) | No body |

Also compare content types and documented headers. Where the contract is silent on unknown fields or extra response fields, report the behavior as an ambiguity, not a mismatch.

### Step 3: Report

1. Verdict per operation: match or mismatch, with `expected X per the contract, got Y`
2. Operations not checked, and why
3. Overall verdict: honored or broken

## Common Mistakes

- Editing the contract or its tests to match the service. Fix the service, unless the user decides the contract is wrong.
- Settling an ambiguous spec silently. Pick the safer reading and record the choice where the project keeps decisions.
- Blaming the service for a client bug. Test clients often mishandle `204` with an empty body.
