# Specialist Checklists

Each specialist reads only its own section. These are prompts for investigation, not a pass/fail list: skip what does not apply and follow anything suspicious that is not listed.

## Contents

1. Auth & Access Control
2. Injection & Input Validation
3. Secrets & Dependencies
4. Architecture & Threat Modeling

## 1. Auth & Access Control

**Start by** listing every entry point and the check that protects it. The gaps in that table are the findings.

- Authentication: unprotected routes, debug or test bypasses, default accounts, weak password hashing (anything other than argon2, scrypt, bcrypt or PBKDF2), no rate limit or lockout, account enumeration, weak reset and recovery flows, MFA that can be skipped
- Tokens and sessions: JWT signature, algorithm, issuer, audience and expiry actually verified; `alg: none` or algorithm confusion; predictable tokens; no rotation after login; no revocation; cookies missing HttpOnly, Secure or SameSite
- Object-level authorization: IDs taken from the request without an ownership check (IDOR)
- Function-level authorization: admin actions guarded only in the UI; checks on GET but not on write methods
- Tenant isolation: tenant ID taken from client input; queries, caches, file paths or vector indexes not filtered by tenant
- Privilege escalation: mass assignment of role or owner fields; confused-deputy calls where a service uses its own rights on behalf of a user
- OAuth and OIDC: redirect URI validation, `state` and `nonce`, PKCE for public clients
- CSRF on cookie-authenticated state changes; CORS that reflects any origin with credentials
- Service-to-service: unauthenticated internal APIs, shared static keys, unverified webhook signatures
- Cloud IAM: wildcard actions or resources, over-broad trust policies, long-lived access keys
- AI and agents: tools that run with more rights than the requesting user; no approval step for destructive tool calls

## 2. Injection & Input Validation

**Start by** listing sources of untrusted data (requests, headers, files, queues, third-party APIs, database rows written by users, LLM output), then trace each to a dangerous sink.

- SQL and NoSQL: string-built queries, raw ORM fragments, operator injection from JSON bodies, unsanitized sort or column names
- Command and code: `shell=True`, `os.system`, `exec`, `eval`, dynamic imports, argument injection
- Deserialization: `pickle`, `joblib`, `torch.load` on untrusted files, unsafe `yaml.load`, polymorphic JSON types
- Files: path traversal, archive extraction outside the target directory, upload type and size limits, uploads served as executable content
- SSRF: user-controlled URLs, redirects followed, cloud metadata endpoints reachable
- Browser: XSS through raw HTML rendering (`innerHTML`, `dangerouslySetInnerHTML`, disabled template escaping), open redirects
- Parsers: XXE, template injection, header and log injection, catastrophic regex backtracking
- Validation: server-side schema, length and range limits, allowlists rather than blocklists, numeric overflow and negative amounts
- Logic: race conditions on balances, quotas or one-time tokens
- AI and agents: prompt injection from users or retrieved documents; model output passed to a shell, query, renderer or tool without validation; system prompt or other users' data recoverable through the model

## 3. Secrets & Dependencies

**Start by** searching the tree and then the history. Report secrets redacted.

- Secrets in source, config, notebooks (including cell outputs), fixtures, Dockerfiles, Terraform variables and state, CI files, client-side bundles
- History: `git log -p -S'<marker>'` for markers such as `AKIA`, `BEGIN PRIVATE KEY`, `password=`, `api_key`, `token`; `git log --all --name-only` for committed `.env`, key and state files
- `.gitignore` and `.dockerignore` coverage of secret files
- Secrets or personal data written to logs, error responses, URLs or telemetry
- Secret handling: a vault or secret manager, rotation, separate values per environment
- Dependencies: manifests without a lockfile, unpinned or floating versions, abandoned or typosquatted packages, install scripts, mixed public and private registries (dependency confusion)
- Known vulnerabilities: use `pip-audit`, `npm audit`, `osv-scanner` or similar only if already installed, and only against lockfiles or manifests without installing anything. These send package names to an external service, so check that is acceptable for a private project. If you cannot run one, say so; do not state CVE numbers from memory as confirmed
- Reachability: note whether the vulnerable function is actually used
- Containers: unpinned or end-of-life base images, running as root, secrets baked into layers
- CI/CD: third-party actions pinned to tags rather than commit SHAs, `pull_request_target` running untrusted code, over-scoped job tokens, scripts piped from the network to a shell
- Model and data artifacts loaded from unverified sources

## 4. Architecture & Threat Modeling

**Start by** drawing the data flows: actors, processes, stores, external services and the trust boundaries they cross. Then apply STRIDE at each crossing.

| Threat | Question |
|---|---|
| Spoofing | Can a caller claim to be someone else? |
| Tampering | Can data or code be changed in transit or at rest? |
| Repudiation | Is there a trustworthy record of who did what? |
| Information disclosure | Who can read this who should not? |
| Denial of service | What does one caller have to send to exhaust it? |
| Elevation of privilege | What does compromising this component give access to? |

- Exposure: public buckets, databases or admin ports; `0.0.0.0/0` ingress; missing network segmentation; unrestricted egress
- Encryption: TLS on every hop with certificate verification on; encryption at rest; key ownership and rotation; home-grown cryptography
- Data: classification, minimization, retention and deletion; production data in lower environments; residency obligations
- Failure behavior: controls that fail open; missing timeouts, quotas and cost limits
- Audit and detection: security events logged, tamper resistance, alerting
- Blast radius: shared credentials or accounts across environments or tenants
- Recovery: backups protected from the same compromise, restore tested
- AI systems: training data poisoning, model theft, data leaking through retrieval, unbounded agent autonomy, no human approval for high-impact actions
- Design against implementation: where docs or diagrams promise a control, check that the code or IaC provides it
