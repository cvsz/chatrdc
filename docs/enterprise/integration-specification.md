# ZEAZDEV Remote Management Platform — Integration Specification

- Status: Proposed
- Date: 2026-12-20
- Product scope: Enterprise
- Deployment target: Hybrid Cloud + Customer On-Premises
- Repository: `cvsz/chatrdc`

## 1. Purpose

Define the product boundary and integration contracts required to evolve chatrdc into an enterprise remote-management platform. This specification is a design artifact, not evidence that the described services or integrations already exist.

## 2. Current repository baseline

The current `main` branch is the ztemplate-derived repository foundation. It includes repository governance, CI, CodeQL for GitHub Actions, Dependency Review, Dependabot, documentation and validation scaffolding.

The following open work is relevant but not integrated into `main`:
- PR #3: proposes the local FastAPI agent, local UI, stdio MCP server and read-only diagnostics.
- PR #5: proposes live dashboard/agent/MCP connectivity and is based on PR #3.
- PR #6: proposes repository validator exclusions and is based on the PR #5 staging branch.
- PR #16: proposes security workflow/credential trust-boundary changes; its review and compatibility must be handled independently.

Before reuse, reconcile each dependency against current `main`, inspect the full diff, re-run exact-head CI/security checks, and obtain independent review. Do not assume an open PR is approved or safe to integrate.

## 3. Logical components

| Component | Responsibility | Initial interface | Trust boundary |
|---|---|---|---|
| Management Portal | Organization, users, devices, sessions, policy, audit and billing UI | HTTPS browser app | Untrusted browser |
| Control Plane API | Tenant-scoped business operations and authorization | Versioned HTTPS REST API | Authenticated service boundary |
| Identity Provider | Authentication, MFA, federation and session identity | OIDC/OAuth2 | External identity trust |
| Tenant Connector | Outbound bridge between customer environment and cloud control plane | mTLS HTTPS/WebSocket or equivalent reviewed channel | Customer/cloud boundary |
| Local Agent | Device identity, heartbeat and explicitly permitted capabilities | Local IPC + outbound connector | Endpoint trust boundary |
| MCP Adapter | Typed tool interface for approved AI clients | MCP stdio initially; remote MCP only after separate review | AI host/plugin boundary |
| Event Worker | Audit ingestion, notifications, exports and asynchronous jobs | Durable queue interface | Async trust boundary |
| Remote Session Gateway | Future remote session signaling/relay/media | Separate session protocol | Remote data-plane boundary |
| Build Service | Custom client configuration and signed artifact production | Job API + artifact store | Build supply-chain boundary |
| Billing Adapter | Subscription/payment provider integration | Signed webhooks + server API | External financial boundary |

## 4. Deployment profiles

### Cloud SaaS
- Portal, API, worker, identity integration, PostgreSQL and optional Redis are operated by ZEAZDEV.
- Tenant data is isolated logically and cryptographically where warranted.
- Devices establish outbound authenticated connectivity.
- Tenant-level export, retention and region policy are explicit.

### Hybrid
- Cloud control plane manages account, entitlement and fleet metadata.
- Customer-operated connector runs in the customer network and initiates outbound connections only.
- Customer may retain selected telemetry, audit payloads, session recording and policy data on-premises.
- Connector continues only bounded, pre-authorized local functions during cloud outage.
- Offline leases expire; privileged/remote operations fail closed after expiry.
- Cloud and connector versions negotiate a supported protocol range.

### On-Premises
- Portal/API/identity/database/worker and connector are deployed within customer infrastructure.
- Outbound license/update/support connectivity is optional and explicitly configured.
- Customer owns data retention, backup, key custody and operational monitoring.
- Installation and upgrade packages are signed and versioned.

## 5. Identity, tenancy and authorization contract

### Core entities
- `Tenant`: security and billing boundary.
- `Organization`: customer organizational grouping under a tenant.
- `User`: human identity mapped from OIDC subject.
- `Group`, `Role`, `Permission`: application-owned authorization model.
- `Device`: enrolled endpoint with tenant-scoped identity.
- `Connector`: customer on-premises bridge with independent credential.
- `Policy`: versioned device/session capability policy.
- `Session`: remote session metadata and authorization lifecycle.
- `AuditEvent`: append-only security/business activity.
- `Entitlement`: plan/license feature and quota state.

A tenant may contain multiple organizations and connectors. Device and connector ownership must be explicit. No cross-tenant resource sharing is allowed by default.

### Authorization
- Authentication uses OIDC; application authorization is enforced in the API/service layer.
- Effective permissions combine role grants with resource attributes, tenant scope, device policy and operation sensitivity.
- Tenant context is derived from the authenticated principal or registered connector, never trusted from caller-supplied tenant fields.
- Every list/read/write/export/search/background-job/websocket path must enforce the same policy service.
- Privileged actions require step-up MFA and a separate audit event.
- Denials must not disclose whether another tenant's resource exists.

## 6. Device enrollment and lifecycle

1. An authorized tenant administrator creates a short-lived enrollment invitation with explicit scope and quota.
2. The agent generates a device key pair locally.
3. The agent redeems the one-time enrollment token over TLS and proves possession of its key.
4. The server binds the public key, tenant, organization, device identity and policy version.
5. The server issues a device-scoped credential with expiry and rotation metadata.
6. The agent connects outbound, reports a minimal heartbeat and capability inventory.
7. Admin can quarantine, revoke, transfer (with explicit re-enrollment), or retire a device.
8. Key rotation and revocation must be idempotent and auditable.

Enrollment tokens must be hashed at rest, single-use, short-lived, tenant-bound and rate-limited. Agent private keys must not leave the endpoint.

## 7. Control-plane API contract

All endpoints are versioned under `/api/v1`. Exact OpenAPI schemas are to be produced during implementation.

| Endpoint | Purpose | Authorization |
|---|---|---|
| `POST /api/v1/enrollments` | Create invitation | Tenant admin + step-up MFA |
| `POST /api/v1/enrollments/redeem` | Redeem one-time invitation | Valid invitation + device proof |
| `GET /api/v1/devices` | List devices | Tenant-scoped device read |
| `GET /api/v1/devices/{device_id}` | Read device | Resource-scoped read |
| `POST /api/v1/devices/{device_id}/revoke` | Revoke device | Device admin + step-up |
| `GET /api/v1/policies` | List policies | Policy read |
| `PUT /api/v1/devices/{device_id}/policy` | Assign policy | Policy admin |
| `GET /api/v1/audit-events` | Search audit events | Audit read + export constraints |
| `POST /api/v1/sessions/requests` | Request future remote session | Session request permission |
| `POST /api/v1/sessions/{session_id}/approve` | Approve future session | Target consent/policy + approval permission |
| `POST /api/v1/sessions/{session_id}/revoke` | Revoke session | Session admin or local user |

Initial implementation may expose only enrollment and device inventory endpoints. Session endpoints are contract placeholders and must return unavailable until the remote data plane and consent model pass their gates.

### API requirements
- JSON schema validation, bounded request size and pagination.
- Idempotency keys for enrollment, revocation, billing and other retried mutations.
- Stable error envelope with non-disclosing authorization failures.
- Correlation ID on requests and audit records.
- Optimistic concurrency/version fields for mutable policies.
- Rate limits by tenant, user, device, connector and operation.
- OpenAPI compatibility checks and contract tests.

## 8. Event and audit contract

Events use a versioned envelope:

```json
{
  "event_id": "uuid",
  "event_type": "device.enrolled",
  "schema_version": 1,
  "occurred_at": "RFC3339 timestamp",
  "tenant_id": "server-derived tenant identifier",
  "actor": { "type": "user|device|connector|system", "id": "opaque-id" },
  "resource": { "type": "device", "id": "opaque-id" },
  "correlation_id": "uuid",
  "outcome": "success|denied|failure",
  "metadata": {}
}
```

The envelope is illustrative. The server must derive tenant and actor identity from verified credentials. Do not accept arbitrary actor/tenant claims from untrusted event producers. Events must be schema-validated, idempotently ingested, append-only at the application boundary and scrubbed of credentials and sensitive session content.

Minimum events: user login/logout and MFA changes; role/group/permission changes; enrollment/revocation; device online/offline/quarantine; policy changes; session request/approval/denial/start/end/revoke; artifact build/download/signature; billing entitlement changes; connector upgrade and key rotation.

## 9. MCP integration

- Keep MCP as a typed integration adapter, not an authorization bypass.
- Each tool maps to an application service and reuses the same authorization and audit path as REST.
- Initial tools should be read-only: health, approved device inventory summary and diagnostics.
- Mutating tools require explicit confirmation, narrowly scoped permissions and idempotency.
- Never expose generic shell, arbitrary URL fetch, arbitrary file access, credential retrieval or unrestricted command execution.
- MCP client identity and user delegation must be explicit; if the host cannot provide trustworthy user identity, restrict the adapter to local read-only operations.
- Remote MCP transport requires its own authentication, authorization, rate limiting and threat review.

## 10. Remote session data plane (future gate)

The remote data plane is deliberately separate from the control plane and MCP. It requires:
- explicit user consent and visible local session indicator;
- short-lived, single-use, device/session-bound grant;
- capability-scoped permission (view, input, clipboard, file transfer, recording);
- authenticated signaling and encrypted media/control channel;
- relay authorization, abuse controls and bandwidth/resource quotas;
- immediate revocation and local emergency stop;
- audit lifecycle events without recording sensitive payloads by default;
- security and performance tests under loss, latency and reconnect conditions.

No transport technology is selected by this specification. Evaluate viable protocols and libraries in a separate ADR using security maintenance, platform support, latency, bandwidth, NAT traversal, relay cost, licensing and operational complexity.

## 11. Billing, integrations and custom clients

- Billing provider webhooks require signature verification, replay protection and idempotent reconciliation.
- Entitlements are calculated server-side and cached only with bounded staleness.
- Custom client builds use declarative allowlisted configuration; never accept arbitrary build scripts or unsigned plugins.
- Build artifacts are isolated, signed, hashed, scanned and retained according to policy.
- Salesforce/Freshworks/CRM integrations use scoped OAuth credentials, explicit field mapping and tenant-specific enablement.
- Imports (CSV/JSON) require size limits, schema validation, safe parsing, preview and transactional apply.
- No payment provider or CRM connector is assumed to exist until credentials, sandbox tests and ownership are verified.

## 12. Observability, operations and compatibility

- Structured logs, metrics and traces carry tenant-safe opaque identifiers and correlation IDs; avoid PII and secrets.
- Health endpoints distinguish liveness, readiness and dependency health.
- Connector reports version, supported protocol range, last policy version and heartbeat time.
- Database migrations are forward-only by default, reviewed, tested and paired with a rollback/restore plan.
- Backup encryption, retention, restore drills, RPO/RTO and tenant data export/deletion are release gates.
- Maintain a compatibility matrix for portal/API/connector/agent/protocol versions.
- Feature flags and entitlement checks are server-side; disabled features fail closed.

## 13. Acceptance criteria for first implementation increment

1. Architecture ADR and threat model independently reviewed.
2. Repository PR chain reconciled; no stale branch is assumed to be merged.
3. Tenant and organization schema has explicit ownership and unique constraints.
4. OIDC authentication and tenant-scoped authorization are covered by positive and negative tests.
5. Device enrollment uses one-time token and device key proof.
6. Device inventory API and portal view show only the caller's authorized tenant scope.
7. Audit records are emitted for privileged changes and cannot be modified through ordinary APIs.
8. No remote-control, shell, screen capture or file transfer capability is exposed.
9. CI, CodeQL, dependency review, secret scanning and security tests pass on the exact PR head.
10. Independent review approves before merge; deployment remains a separate gate.

## 14. Out of scope

- Production deployment and DNS/tunnel changes.
- Remote-control feature activation.
- Automatic execution of arbitrary MCP commands.
- Payment processing or live billing activation.
- Unattended access or recording.
- Compliance certification claims.
