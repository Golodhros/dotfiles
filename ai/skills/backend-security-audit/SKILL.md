---
name: backend-security-audit
description: Use when auditing a backend service or API for security issues — performs an OWASP-based, read-only audit of the repository's default branch, covering auth, tokens, injection, secrets, dependency failure and shipped advisories, and writes a severity-ranked report to plan/security-audits/. For browser code use frontend-security-audit.
---

# Backend Security Audit

Audit the service code in the current repository on its default branch. Confirm that each issue is reachable, then write one severity-ranked report and a concise chat reply.

## Scope and boundaries

- Audit the default branch, not a pull request. Do not post GitHub comments.
- Read-only: no production access, code changes, commits or pushes. The report is the only write.
- Never put secrets, tokens or personal data in the report or chat. Cite the file, line and identifier name only.
- Report only findings traced to a `file:line` you opened. A search hit is not a finding.
- Zero findings is a valid result. State the coverage.

## Establish the checkout and coverage

Confirm the default branch, record the revision, and do not overwrite local changes. Identify the entry points (HTTP handlers, queue consumers, scheduled jobs), the persistence and cache layers, and the containers and scripts that ship. Exclude tests and fixtures.

## Find candidates and trace their inputs

### Authentication, sessions and tokens
- **Generation**: tokens come from a cryptographically secure generator with enough entropy, never from counters, timestamps or a general-purpose random function
- **Storage**: passwords use a slow password hash. For high-entropy tokens, check whether a database leak exposes live credentials
- **Comparison**: secrets compared in application code use a constant-time function
- **Lifetime**: expiry, rotation and revocation are enforced on the server, and any grace window is bounded

### Authorization
- Every operation checks that the caller owns or may act on the resource, not only that the credential is valid
- A credential for one user, tenant or session does not work for another
- Mass assignment: request bodies cannot set fields such as role or owner

### Input and injection
- String-built SQL, NoSQL operators from request data, shell commands, path traversal, unsafe deserialization
- Server-side request forgery: outbound URLs built from user input
- Validation of type, range and body size before use

### Failure behavior
- A database or cache outage fails closed for security decisions
- Stale cache entries cannot restore revoked access
- Errors do not leak stack traces, queries or whether an account exists

### Secrets, logging and containers
- Hardcoded secrets in source, Dockerfiles, compose files, CI configuration or scripts
- Credentials or personal data in logs, including failure paths
- Rate limiting on login and other expensive or guessable endpoints
- Containers that run as root, unpinned images, a mounted Docker socket, secrets in image layers

Use the OWASP cheat sheets for remediation: [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), [Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html), [Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html), [Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).

## Audit dependencies

Run the scanner for the ecosystem, such as `npm audit`, `pnpm audit`, `pip-audit`, `govulncheck ./...`, `cargo audit`, `bundle audit` or `composer audit`. Record the exact command and its real output. Do not use fix options.

Count only advisories whose affected code ships and is reachable. List the rest as not applicable, with reasons. If you cannot establish reachability, record the gap.

## Assign severity

| Severity | Typical confirmed issues |
|---|---|
| CRITICAL | Auth bypass, predictable tokens, exposed live secrets, remote code execution, exploitable injection |
| HIGH | Cross-user or cross-tenant access, missing ownership check, credentials in logs, SSRF to internal services |
| MEDIUM | Missing rate limit on a sensitive endpoint, excessive error detail, insufficient validation with limited impact |
| LOW | Unpinned images, deprecated functions, minor information disclosure |

Adjust for real reachability and impact. For every finding, say whether the input is user-controlled or a static developer value.

## Compare and report

Read the latest backend report in `plan/security-audits/` and mark findings `new`, `unchanged` or `resolved`. Mark one resolved only on current evidence. If there is no earlier report, say so.

Save to `plan/security-audits/backend-security-audit-<YYYY-MM-DD>.md`:

1. Summary with counts per severity
2. Findings by severity: location, input source, status, risk, remediation, OWASP reference
3. Resolved since the previous report
4. Dependency advisories: command, result, applicable and not applicable
5. Coverage and gaps: revision, entry points, searches, areas not inspected

In chat, give the counts, the top findings with `file:line`, and the report path.
