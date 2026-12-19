# Enterprise Hybrid Platform Threat Model

- Status: Proposed / pre-implementation
- Date: 2026-12-20
- System: ZEAZDEV Remote Management Platform (ZRMP), proposed evolution of chatrdc
- Security baseline: OWASP ASVS 5.0.0 as a verification reference; this document is not a compliance attestation.

## 1. Scope and assumptions

This threat model covers the proposed management portal, cloud control plane, customer on-premises connector, device enrollment/agent, audit pipeline, and future remote-session data plane.

Current repository evidence:
- `main` is a reusable template baseline, not a deployed application.
- PR #3 proposes a read-only, loopback-oriented local FastAPI agent and stdio MCP connector; it remains unmerged.
- PR #5 proposes local connectivity validation and depends on PR #3.
- No production remote desktop transport, multi-tenant control plane, billing service, or enterprise identity integration is verified on `main`.

The model assumes customer endpoints and networks may be compromised. Cloud and on-premises components are not implicitly trusted merely because they are operated by the same customer. Browser, agent, MCP host, plugin, webhook, and connector inputs are untrusted.

## 2. Security objectives

1. Prevent cross-tenant access to devices, sessions, address books, audit events, and billing records.
2. Ensure only authorized identities can enroll, view, configure, or control a device.
3. Prevent unauthorized remote access, session hijacking, replay, and privilege escalation.
4. Protect device credentials, signing keys, customer secrets, and session material.
5. Preserve integrity and traceability of administrative and remote-session actions.
6. Limit blast radius when a cloud account, tenant connector, operator endpoint, or device is compromised.
7. Support safe offline behavior and deterministic revocation after reconnection.
8. Provide verifiable recovery, patching, and security-update mechanisms.

## 3. Assets and data classification

| Asset | Classification | Required protection |
|---|---|---|
| User identity, MFA factors, sessions | Restricted | Strong authentication, short-lived sessions, revocation, minimal retention |
| Tenant, organization, role and policy data | Confidential | Tenant isolation, authorization on every access |
| Device identity and enrollment credentials | Restricted | One-time enrollment, key binding, rotation, revocation |
| Device inventory and metadata | Confidential | Tenant-scoped access, minimization, retention controls |
| Remote session grants and keys | Restricted | Short TTL, single-purpose, no logging, immediate revocation |
| Screen contents, files, clipboard, input events | Highly sensitive | Explicit consent/policy, encryption, minimization, no default recording |
| Audit events | Confidential / integrity-critical | Append-only, access-controlled, integrity monitoring, retention/export policy |
| Build signing keys and release credentials | Critical | Dedicated secret store/HSM where available, dual control, rotation |
| Billing and entitlement data | Confidential | Provider tokenization, verified webhooks, separation of duties |

## 4. Trust boundaries and data flows

- **TB1 Browser ↔ Portal/API:** browser state and all client-supplied identifiers are untrusted.
- **TB2 API ↔ Identity Provider:** OIDC tokens and identity claims require signature, issuer, audience, expiry, nonce/state and key-rotation validation.
- **TB3 Cloud Control Plane ↔ Tenant Connector:** mutual authentication, explicit tenant binding, protocol versioning, replay defense, and per-connector revocation.
- **TB4 Connector ↔ Device Agent:** local trust must be established; LAN membership is not authorization.
- **TB5 Control Plane ↔ Remote Data Plane:** control-plane authorization creates a narrowly scoped session grant; media/control transport validates that grant independently.
- **TB6 Platform ↔ External Integrations:** webhooks, CRM, payment and notification providers are untrusted until authenticated and schema-validated.
- **TB7 Build Pipeline ↔ Client Artifacts:** source, dependencies, build workers and artifacts form a supply-chain boundary.

## 5. STRIDE threat register

| ID | Threat / STRIDE | Example attack path | Required controls | Priority |
|---|---|---|---|---|
| T01 | Spoofing | Stolen user/device credential impersonates an operator or agent | OIDC validation, MFA, device-bound keys, rotation, revocation, anomaly detection | P0 |
| T02 | Tampering | Client changes tenant_id/device_id in API payload or event | Derive tenant from auth context; resource-level authorization; schema validation; integrity checks | P0 |
| T03 | Repudiation | Admin denies changing policy or starting a session | Append-only audit, actor/resource/result/time, correlation ID, trusted time, restricted deletion | P0 |
| T04 | Information disclosure | IDOR or query bug exposes another tenant's devices or audit data | Tenant-scoped repositories, deny-by-default authorization, row-level security where suitable, negative cross-tenant tests | P0 |
| T05 | Denial of service | Heartbeat flood, expensive search/export, connection exhaustion | Per-tenant/device limits, bounded payloads, pagination caps, quotas, backpressure, timeouts | P1 |
| T06 | Elevation of privilege | Admin assigns Owner role through group/permission bug | Server-side permission graph validation, separation of duties, privileged action re-authentication, tests | P0 |
| T07 | Session hijack/replay | Reused remote-session token or connector message | Short-lived single-use grants, nonce/sequence, channel binding, replay cache, revocation | P0 |
| T08 | Agent compromise | Malicious MCP host or local process invokes powerful tool | Read-only default, explicit allowlist, local peer checks, typed schemas, user consent, no generic shell | P0 |
| T09 | Supply-chain compromise | Malicious dependency or tampered custom client | Pinned dependencies, dependency review, SBOM, provenance, signed artifacts, reproducible build evidence | P1 |
| T10 | Secret exfiltration | Logs, crash dumps, config files or artifacts expose keys | Secret-store integration, redaction, no secrets in URLs/arguments, least privilege, scanning | P0 |
| T11 | SSRF / network pivot | Tenant connector or webhook URL reaches cloud metadata/private networks | No arbitrary URL fetch; strict egress allowlist; DNS/IP revalidation; block link-local/private ranges as appropriate | P0 |
| T12 | Malicious update | Compromised update channel pushes arbitrary agent code | Signed metadata/artifacts, pinned trust roots, rollback protection, staged rollout, revocation | P0 |
| T13 | Privacy abuse | Silent screen capture, clipboard/file access, or recording | Visible consent state, policy gating, session indicator, purpose limitation, recording disabled by default | P0 |
| T14 | Billing fraud | Forged/replayed payment webhook changes entitlement | Signature verification, idempotency, event replay handling, server-side entitlement reconciliation | P1 |
| T15 | Offline stale authority | Disconnected connector continues a revoked permission | Bounded offline lease, policy expiry, local deny after expiry, revocation reconciliation | P0 |

## 6. Mandatory security requirements

### Identity and authorization
- OIDC Authorization Code + PKCE for interactive clients.
- Validate issuer, audience, signature, expiry, not-before, nonce/state, and key rotation.
- Require MFA for privileged roles; step-up authentication for sensitive operations.
- Use application-owned permissions and resource attributes; do not equate an IDP group or role claim with authorization.
- Every API, background job, export, websocket and connector request must enforce tenant and resource scope.
- Prevent privilege escalation through role/group nesting and self-assignment.
- Revoke user sessions and device/connector credentials independently.

### Tenant isolation and data
- Tenant context must be established from verified identity or connector registration.
- Do not accept a tenant identifier as an authorization decision from request body, query, header, or MCP arguments.
- Include tenant scope in database access paths and unique constraints for tenant-owned records.
- Add cross-tenant negative tests for list, read, update, delete, export, search, websocket, and background jobs.
- Apply data minimization, retention, deletion, and export authorization to audit and session data.

### Agent and remote access
- Device enrollment is one-time, expiring, tenant-bound, and replay-resistant.
- Agent private keys are device-bound and protected by OS facilities where available.
- No public inbound agent listener; use outbound authenticated connections.
- Default agent capability is read-only and narrowly allowlisted.
- No arbitrary shell, script execution, file transfer, clipboard, screen capture, or input injection until separately reviewed.
- A remote session requires a server-authorized, short-lived, single-use grant with explicit operator identity, target device, requested capabilities, consent/policy decision, expiry, and revocation.
- Display an unambiguous local session indicator and provide a local kill/revoke path.
- Remote media/control traffic is encrypted end-to-end or through a documented trusted relay model; control-plane credentials must not be reusable as media-plane credentials.

### Application and infrastructure
- Validate input schemas, sizes, content types, file paths and pagination limits.
- Use parameterized SQL and safe serialization; prevent injection and unsafe deserialization.
- Enforce SSRF protections for webhooks, imports, integrations and connector configuration.
- Apply rate limits and quotas per tenant, user, device, IP and operation.
- Keep CORS, cookies, CSP, TLS, proxy trust and forwarded headers explicit and fail closed.
- Use least-privilege service identities, network policies, secret stores and immutable image references.
- Log security events with correlation IDs while excluding tokens, secrets, screen contents and sensitive payloads.

### Supply chain and release
- Pin CI actions and dependencies according to policy; review dependency changes.
- Run SAST, dependency review, secret scanning, container/IaC scanning as applicable.
- Generate SBOM and provenance for release artifacts.
- Sign agent/client artifacts and verify signatures before installation/update.
- Separate build, signing and release permissions; use protected environments and independent approval for signing.
- Maintain a supported-version and security-update policy.

## 7. Abuse cases and required tests

1. Tenant A user requests Tenant B device by guessed UUID: must return non-disclosing denial.
2. Tenant A exports an audit CSV containing Tenant B events: must be impossible.
3. User modifies role or tenant fields in a request: server ignores or rejects unauthorized values.
4. Revoked device key reconnects: connector rejects it and records a security event.
5. Replayed enrollment token/session grant: rejected and audited.
6. Expired offline policy lease: agent denies privileged action until refreshed.
7. Malicious MCP arguments request shell/file mutation: no such tool exists in the initial allowlist.
8. Connector endpoint resolves to loopback, link-local or cloud metadata address: configuration rejected unless explicitly approved local-only path.
9. Untrusted webhook repeats a payment event: idempotent processing; entitlement does not double-apply.
10. Build artifact signature is invalid or trust root revoked: update/install fails closed.

## 8. Verification gates

| Gate | Evidence required | State before implementation |
|---|---|---|
| Threat model | Independent review of boundaries, abuse cases and mitigations | UNVERIFIED |
| Tenant isolation | Automated cross-tenant negative tests across all access paths | UNVERIFIED |
| IAM | OIDC/MFA/step-up and role escalation tests | UNVERIFIED |
| Device identity | Enrollment, key rotation, revocation and replay tests | UNVERIFIED |
| Remote session | Consent, scoped grant, revocation, transport security and local kill tests | NOT IMPLEMENTED |
| Audit integrity | Append-only behavior, access tests, retention/export controls | NOT IMPLEMENTED |
| Supply chain | Dependency/SAST/SBOM/signature evidence | UNVERIFIED |
| Recovery | Backup/restore and key-recovery/rotation drills | UNVERIFIED |

## 9. References

- OWASP ASVS 5.0.0: https://asvs.owasp.org/
- OWASP ASVS repository: https://github.com/OWASP/ASVS
- Repository policy: `SECURITY.md`, `GOVERNANCE.md`, and `AGENTS.md`

ASVS is used as a security verification baseline; no certification or compliance status is claimed.

## 10.1 Normative decisions for previously ambiguous controls

### T08 — local consent principal
The local consent authority is the authenticated interactive OS user on the enrolled device, not the agent service, MCP host, remote operator or an arbitrary local process. Consent requires a trusted local prompt and one-time binding to device key, OS user SID/UID, session ID, operator, exact capability set and expiry. Linux peer credentials and Windows named-pipe DACL/token/session validation are mandatory. Failure to establish the principal means deny.

### T04/T05 — ownership invariants
Device tenant and organization are immutable for an enrollment; connector credentials are tenant- and organization-bound. Transfer requires quarantine, revoke, retirement, fresh destination invitation, new device key and re-enrollment. Tenant transfer is prohibited as an in-place mutation. Partial transfer failure leaves the device quarantined. Add cross-tenant and cross-organization negative tests for every API, export, websocket and background-job path.

### T15 — bounded offline authority
Offline lease TTL is at most 15 minutes. Only signed-policy local read-only health/diagnostics may continue. No privileged or remote session capability is allowed offline. Bind lease to device, tenant, organization, policy version and capabilities; enforce monotonic elapsed time and persisted wall-clock high-water mark. Reboot, clock rollback, expiry, invalid binding or uncertain time fails closed. Apply revocations before accepting queued telemetry after reconnect; never replay privileged operations.

### T11 — connector egress / SSRF
Destinations must be explicitly provisioned by an administrator. Validate every DNS A/AAAA answer, reject mixed answer sets containing prohibited IPs, pin selected address per connection and revalidate on reconnect. Reject loopback, link-local, multicast, unspecified, reserved, IPv4-mapped IPv6 and metadata ranges. Disable redirects and ambient proxies. Permit private customer IPs only for exact preconfigured on-premises endpoint/port/purpose allowlists; never permit arbitrary private-network scanning or metadata access.

### Break-glass / key recovery
MFA bypass is prohibited. Emergency access requires phishing-resistant MFA, two distinct approvers, incident reference, explicit scope, 15-minute maximum grant and immutable audit; it cannot bypass local consent or grant shell/file/screen access. Recovery requires identity proofing and two-person approval. Suspected key compromise triggers revoke, quarantine, session invalidation and fresh key generation. Every activation and recovery is reviewed within one business day.

These are design requirements only. They are not evidence of implementation or verification; implementation gates remain open until tests and operational evidence exist.
