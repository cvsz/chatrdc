# ZEAZDEV Remote Management Platform — Implementation Roadmap

- Status: Proposed
- Date: 2026-12-20
- Scope: Enterprise
- Deployment: Hybrid Cloud + On-Premises
- Governance: PR-only; independent review; exact-head required checks

## Delivery principles

- Keep `main` protected. All work enters through focused pull requests.
- Reconcile existing PR dependencies before building on unmerged branches.
- Preserve current repository governance and CI/security controls.
- Do not introduce production DNS, Cloudflare tunnel, cloud credentials, or live infrastructure changes in this repository.
- Separate implementation, test evidence, CI evidence, independent approval, merge, deployment and production verification.
- Use OWASP ASVS 5.0.0 as a verification reference; map applicable controls into tests and release gates.

## Current verified baseline (2026-12-20)

| Area | Evidence-backed state |
|---|---|
| Repository | Public Python repository; default branch `main`; current head `b0c2ea0da6db8b185e01b9088055dbcc516d7e25` |
| Main branch | GitHub reports protected; active ruleset `ZEAZDEV-PRODUCTION-GATE` applies to `refs/heads/main` |
| Required reviews | One approval; stale approvals dismissed; latest push approval required; review threads resolved |
| Required checks | `CodeQL`, `dependency-review`, `repository-baseline` |
| Force-push/deletion | Ruleset includes non-fast-forward and deletion restrictions; bypass actors empty; current user bypass = never |
| CODEOWNERS enforcement | CODEOWNERS file exists, but ruleset currently sets `require_code_owner_review=false`; enforcement is not verified |
| Main CI | Latest fetched check-run evidence for the recorded main SHA includes successful `Analyze GitHub Actions`; other repeated workflow runs are not a substitute for the required three named checks |
| Application runtime | Not present on current `main`; main README identifies a template foundation |
| Local agent/MCP | Proposed in open PR #3; not merged |
| Live local connectivity | Proposed in open PR #5; based on PR #3 branch |
| Remote gateway/control plane/portal | Not implemented on current `main` |
| Billing/custom client generator | Not implemented on current `main` |

Open PR chain at discovery:
- PR #3: `feat/chatrdc-v1-foundation` → `main`, draft; head `989af9583bf1394584776faaf572886f009c7749`; recorded base SHA is older than current main.
- PR #5: `staging/connectivity-first` → PR #3 branch, draft; head `270da220a42c2a8ff88fba546553daef0730787d`.
- PR #6: `fix/validator-skip-generated-dirs` → PR #5 staging branch, draft; head `c356049d5e48a1664a10dbf008422b956c4a87b3`; GitHub previously reported mergeable=false.
- PR #16: security workflow hardening, draft; must be independently reviewed and not mixed into product scope.

These are point-in-time observations and must be refreshed before subsequent work.

## Phase 0 — Architecture and governance baseline (P0)

**Deliverables**
- ADR for hybrid enterprise architecture.
- Threat model and abuse-case register.
- Integration specification and versioned component boundaries.
- Implementation roadmap and acceptance gates.
- Repository PR chain and governance state report.

**Acceptance**
- Architecture and security reviewers agree on scope, non-goals and trust boundaries.
- Existing PR dependency chain has a documented disposition.
- No application code or production infrastructure changes are included in this phase.
- Required checks remain enabled and pass on the exact documentation PR head.
- Independent review is recorded before merge.

**Exit:** Phase 0 documentation approved; no implied runtime readiness.

## Phase 1 — Reconcile local foundation (P0)

**Deliverables**
- Rebase/retarget or supersede PR #3/#5/#6 using normal, non-force updates after comparing complete diffs.
- Preserve read-only behavior and loopback-only defaults.
- Verify FastAPI agent, UI, MCP connector, URL validation, host/origin validation and proxy trust.
- Add Windows and Linux tests where the code paths exist.
- Update project identity/docs only after the implementation branch is accepted.

**Acceptance**
- No arbitrary shell, file mutation, process control, screen capture or remote control.
- Local agent binds only to loopback.
- MCP tools are typed and read-only.
- Exact-head CI, CodeQL, dependency review and security tests pass.
- Independent review and required governance checks pass.

## Phase 2 — Identity and tenant foundation (P0)

**Deliverables**
- OIDC integration and identity-provider adapter.
- Tenant, organization, user, group, role and permission model.
- MFA and privileged step-up policy.
- Central authorization service and tenant-scoped data access.
- Audit events for identity and permission changes.

**Acceptance**
- Cross-tenant negative tests cover API, search, export, async jobs and websocket paths.
- Role/group escalation tests pass.
- Token issuer/audience/signature/expiry/nonce validation is verified.
- Tenant context cannot be overridden by client input.
- Migration and restore procedures are tested.

## Phase 3 — Device enrollment and inventory (P0)

**Deliverables**
- One-time enrollment invitation and device key proof.
- Device identity, heartbeat, inventory and lifecycle.
- Connector registration and outbound authenticated connectivity.
- Key rotation, quarantine, revocation and re-enrollment.

**Acceptance**
- Enrollment replay and expired token tests pass.
- Revoked keys cannot reconnect.
- Tenant ownership cannot be changed by client input.
- Offline policy lease expiry fails closed.
- Device data is tenant-scoped in all API paths.

## Phase 4 — Policy, address book and audit (P1)

**Deliverables**
- Personal and organization address books.
- Tags, aliases, comments, import/export and permission-aware visibility.
- Versioned policy profiles and device assignment.
- Searchable audit log with pagination and filtered export.

**Acceptance**
- Import is validated and transactional.
- CSV export honors filters and authorization.
- Audit records are append-only at the application boundary.
- All policy changes are attributable and versioned.

## Phase 5 — Remote session control plane (P0 security gate)

**Deliverables**
- Session request/approval/rejection/revocation lifecycle.
- Capability-scoped grants and local consent UX.
- Session signaling and metadata.
- Explicit local kill/revoke path.

**Acceptance**
- No session starts without policy and consent.
- Grants are short-lived, single-use, device-bound and revocable.
- Session state transitions are authorized and idempotent.
- Abuse cases and security tests are independently reviewed.

## Phase 6 — Remote data plane (P0 security/performance gate)

**Deliverables**
- Technology selection ADR.
- Secure signaling and transport.
- Relay/NAT traversal strategy.
- Screen streaming and input channel only after capability-level authorization.
- Optional file transfer/clipboard/recording as separately gated capabilities.

**Acceptance**
- Threat model covers relay, peer, media and control paths.
- Encryption, authentication, consent, revocation and local indicator verified.
- Latency, bandwidth, packet loss, reconnect and load tests pass.
- Recording disabled by default and has retention/access controls.
- No credential or session material appears in logs.

## Phase 7 — Custom client generator and signed distribution (P1)

**Deliverables**
- Declarative platform configuration for Windows/Linux/macOS/Android.
- Branding, allowlisted policy options and build history.
- Isolated build workers, artifact storage, signing and verification.

**Acceptance**
- No arbitrary build scripts or unsigned extensions.
- Artifacts have digest, provenance and signature verification.
- Signing keys are protected and access is separated.
- Reproducibility and rollback are documented.

## Phase 8 — Entitlements, billing and integrations (P2)

**Deliverables**
- License plans, trials, quotas and server-side entitlements.
- Subscription lifecycle, invoices and payment provider adapter.
- CRM/helpdesk integrations and notifications.

**Acceptance**
- Webhook signature/replay/idempotency tests pass.
- Entitlements reconcile against provider state.
- Payment credentials are tokenized and never stored in application logs.
- Tenant-level integration credentials and scopes are isolated.

## Phase 9 — Production operations and release (P0 release gate)

**Deliverables**
- Deployment profiles for cloud, hybrid and on-premises.
- HA, backup/restore, disaster recovery, monitoring, alerting and incident response.
- Capacity and resilience test suites.
- Release, upgrade, rollback and support policy.

**Acceptance**
- RPO/RTO are defined and restore drills pass.
- Deployment and rollback are verified in production-equivalent environments.
- Observability covers API, connector, agent, session gateway, queue and database.
- Capacity tests meet published service objectives.
- Security assessment and independent release review complete.
- Every applicable readiness gate is VERIFIED; NOT APPLICABLE has a reason.

## Cross-phase quality gates

| Domain | Required evidence |
|---|---|
| Code quality | Format, lint, type checks, unit/integration/E2E tests |
| Security | CodeQL/SAST, dependency review, secret scan, threat-model tests |
| Identity | OIDC, MFA, authorization, session revocation |
| Tenancy | Cross-tenant negative tests and database constraints |
| Supply chain | Pinned dependencies, SBOM, provenance, signed artifacts |
| Reliability | Timeouts, retries, idempotency, backpressure, health/readiness |
| Data | Migration, backup, restore, retention, deletion and export tests |
| Operations | Metrics, logs, traces, alerts, incident and rollback procedures |
| Governance | Required checks, independent review, CODEOWNER policy and exact-head evidence |

## Priority and sequencing

P0 gates block any production remote-access release. P1 features must not weaken P0 controls. P2 commercial integrations follow stable tenant, device and entitlement models. Work may proceed in parallel only when contracts and dependencies are stable and ownership is explicit.

## Phase 0 security decision closure — roadmap gates

The following decisions are now specified in the integration specification and threat model. They remain design-only until implemented and tested.

| Gate | Normative decision | Implementation evidence required |
|---|---|---|
| Local consent | Authenticated interactive OS user, trusted local prompt, device/user/session/capability-bound one-time grant; Linux SO_PEERCRED, Windows named-pipe DACL plus token/session validation | Platform trust-boundary tests; spoofing and non-interactive-session negative tests |
| Ownership | Immutable tenant and organization per enrollment; transfer requires quarantine, revoke, retire and fresh enrollment/key | DB constraints, authorization tests, transfer race and stale-token tests |
| Offline authority | Maximum 15-minute signed lease; read-only local diagnostics only; monotonic time plus rollback detection; fail closed on reboot/expiry/uncertainty | Clock/lease/revocation/reconnect tests |
| Egress / SSRF | Admin-provisioned exact destinations; DNS A/AAAA validation and per-connection pinning; no redirects; private ranges only for explicit on-prem endpoints | DNS rebinding, redirect, proxy, metadata and dual-stack tests |
| Break-glass | No MFA bypass; two-person approval; phishing-resistant MFA; 15-minute scope; immutable audit and post-incident review | Recovery runbook, approval workflow tests, audit evidence |

### Phase 1 entry criteria (all mandatory)
1. Independent architecture/security reviewer accepts revised Phase 0 documents on exact final commit.
2. PR #3/#5 dependency chain is reconciled with current main, all intended changes retained, and exact-head CI/security checks pass.
3. Active ruleset read-back confirms required CI contexts, CODEOWNERS review and approval policy; unavailable settings are not treated as verified.
4. Credential remediation/audit for historical reviewer credentials is complete.
5. Threat-model controls are translated into testable implementation requirements and owners.
6. No runtime capability outside explicitly approved Phase 1 scope is implemented.

Until every criterion is evidenced, Phase 1 status remains BLOCKED and no production deployment is authorized.
