# ADR 0001: Enterprise Hybrid Remote Management Platform

- Status: Proposed
- Date: 2026-12-20
- Owners: ZEAZDEV / chatrdc maintainers
- Scope: Enterprise product direction; no runtime behavior is authorized by this ADR alone

## Context

The product direction is to evolve chatrdc into the ZEAZDEV Remote Management Platform (ZRMP), an enterprise remote-management product with both multi-tenant cloud management and customer-operated on-premises deployments.

The current `main` branch is still the reusable repository-template baseline. It contains governance, CI, security workflows, documentation scaffolding, and a protected default branch. It does not contain a deployable management portal, control plane, remote desktop gateway, billing system, or production agent runtime.

An unmerged implementation line exists:
- PR #3 proposes a read-only local FastAPI agent, loopback-only launcher/UI, and stdio MCP connector.
- PR #5 proposes live local dashboard/agent/MCP connectivity and is based on PR #3's feature branch.
- PR #6 is a validator change based on PR #5's staging branch.
These are proposals on open branches, not capabilities already integrated into `main`. Their exact heads, compatibility, tests, and security properties must be revalidated before reuse.

The design must preserve local-first operation, support hybrid connectivity, avoid exposing device agents directly to the public Internet, enforce tenant isolation, and keep management/control traffic separate from remote desktop media/control traffic.

## Decision

Adopt a security-first, hybrid architecture with four logical planes:

1. **Management Portal** — organization administration, device inventory, address books, user/role management, policy configuration, sessions, audit, entitlements, and support workflows.
2. **Cloud Control Plane** — tenant-aware APIs, identity federation, enrollment authority, policy distribution, device/session metadata, audit ingestion, billing/entitlements, and asynchronous jobs.
3. **Customer On-Premises Connector** — outbound-only, mutually authenticated connection from a customer-controlled environment to the cloud control plane; supports local policy enforcement and customer-controlled data residency.
4. **Device Agent and Remote Data Plane** — least-privilege device agent plus a separately designed remote-session transport/gateway. Remote control, screen capture, file transfer, shell, and unattended access remain disabled until separately specified, threat-modeled, consented, and security-tested.

Start with a **modular monolith** for the control-plane API and worker processes, with explicit module boundaries and versioned contracts. Split services only when scale, isolation, ownership, or operational evidence justifies it. PostgreSQL is the authoritative transactional store; Redis may be introduced for ephemeral coordination, caching, rate limits, and job signaling but must not become the source of truth for durable business state.

Use OIDC as the identity federation contract. Keycloak is the preferred self-hostable reference identity provider, but the application must not couple domain authorization to Keycloak-specific roles or claims. Enforce authorization in the service layer using tenant-scoped permissions and resource attributes. MFA policy is required for privileged operations.

Use a versioned HTTPS API for control-plane operations and an outbound authenticated channel for on-premises/device connectivity. No inbound public listener on customer devices is required. Remote desktop data-plane transport must use a distinct protocol boundary, explicit session authorization, short-lived session credentials, and independently revocable grants.

The initial implementation sequence is documentation and governance, then identity/tenant foundations, then enrollment and device inventory, followed by policy/audit and only later remote-session transport. Do not begin broad remote-control implementation before its dedicated security gate.

## Alternatives considered

### A. Cloud-only SaaS

Rejected as the sole deployment model because customers may require local operation, data residency, network isolation, or on-premises control. Cloud SaaS remains one supported deployment profile.

### B. On-premises-only appliance

Rejected as the sole model because it makes centralized multi-site administration, subscription management, fleet visibility, and managed updates harder. It remains a supported deployment profile.

### C. Direct inbound connections to device agents

Rejected because it expands public attack surface, complicates NAT/firewall operations, and creates difficult credential and network trust boundaries.

### D. Microservices from day one

Rejected because service count, deployment complexity, and distributed failure modes are not justified before measured scale and team boundaries exist. Modular boundaries and asynchronous interfaces are required so future extraction remains possible.

### E. Treat the current local MCP connector as the remote-control protocol

Rejected. MCP is an integration/control interface, not a remote desktop media transport. MCP tools must remain allowlisted, typed, auditable, and separately authorized.

## Consequences

### Positive

- One product architecture supports cloud, hybrid, and on-premises deployments.
- Device agents need only outbound connectivity to an approved control endpoint.
- Tenant and authorization boundaries are explicit from the start.
- Local operation can continue during cloud connectivity loss according to cached, bounded policy.
- The local agent foundation can be reused after its open PRs are reconciled and reviewed.

### Negative / costs

- Enrollment, device identity, policy freshness, revocation, and offline behavior require careful design.
- Hybrid deployment adds version compatibility and support-matrix work.
- A separate remote data plane increases engineering scope and requires specialized security and performance testing.
- Modular monolith discipline and schema/API versioning are required to prevent future extraction becoming a rewrite.

### Security and operational constraints

- Default deny for enrollment, device commands, remote sessions, and privileged administration.
- No arbitrary shell execution or generic command passthrough.
- No remote session without explicit authorization, bounded duration, and revocation.
- Secrets are stored only in approved secret stores; private keys are never logged or placed in client configuration.
- Tenant IDs are derived from authenticated context, never trusted from client-supplied body fields alone.
- Audit records are append-only at the application boundary, with restricted access and export controls.
- Cloud and on-premises connectors use mutual authentication, replay protection, key rotation, and version negotiation.
- No public DNS, Cloudflare tunnel, or shared infrastructure ownership is added to this repository without approval from the designated infrastructure owner.

## Validation and reconsideration

This ADR remains Proposed until an independent architecture/security review approves it.

Required evidence before implementation:
- Threat model review and abuse-case coverage.
- Data classification and tenant isolation model.
- API and event contracts with compatibility/versioning rules.
- Agent capability and permission matrix.
- Deployment topology for cloud, hybrid, and disconnected/on-premises modes.
- CI/security gate mapping and acceptance criteria.

Reconsider the modular-monolith decision only when production-like measurements demonstrate a concrete scaling, isolation, ownership, or reliability need. Reconsider the transport decision only with a documented threat model and comparative evaluation.
