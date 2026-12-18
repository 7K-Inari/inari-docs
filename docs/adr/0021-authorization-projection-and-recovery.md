# 21. Authorization projection and recovery

- Status: Accepted
- Date: 2026-12-18
- Deciders: Inari platform engineering
- Source: Inari pre-v1 architecture review (Kandev task `e4ca7633-5c19-4b21-9c79-6801253532ff`)

> **Implementation status:** planned. The complete projection, readiness changes and live empty-store recovery proof are downstream P0 gates.

## Context

OpenFGA remains the appropriate authorization engine for organization roles, team membership, resource hierarchies and resource-target grants. It must nevertheless be a reproducible projection of PostgreSQL and Keycloak state, not an unreproducible second source of truth.

Current source does not support the existing recovery claim:

- organization role synchronization enumerates teams and can omit active organizations with no teams, leaving stale tuples;
- startup role synchronization can log an error and continue, allowing readiness after partial reconciliation;
- incremental synchronization does not cover every parent edge and resource-target grant;
- historical outbox deltas are not a current-state rebuild;
- `ensureModel` can create and pin a new model on every replica startup, while the checked-in `model.fga` mirror has no established parity with Go `ModelV1`;
- per-process memory invalidation is insufficient as the production multi-replica revocation contract.

## Decision

We will make OpenFGA a **complete current-state authorization projection** shared by incremental handlers and an explicit rebuild-and-verify operation.

### Projection coverage and rebuild

The projection covers:

- every active organization, including organizations with no teams;
- all team memberships and team-to-organization role permissions;
- every child-parent edge for clusters, resource instances, catalog items, cloud accounts, policy packs, cluster sets, zones, extensions, rollouts and drift events;
- platform-administrator tuples and resource-target grants;
- retraction of stale tuples for deleting or deleted organizations, teams and resources.

Small PostgreSQL and Keycloak read adapters feed pure tuple builders. Incremental authorization paths reuse those builders where practical without making `authz` import tenancy and create a cycle. Composition occurs at the application boundary.

An operator maintenance mode and Job/runbook will rebuild and verify an empty store. The P0 exit is restoring PostgreSQL and Keycloak into an empty OpenFGA store and proving allow/deny equivalence for the complete permission matrix, including empty organizations, deleted teams, all parent edges and resource-target grants.

**OpenFGA model and tuple backup is mandatory until that empty-store rebuild passes the full matrix.** Recovery documentation must not describe tuple backup as merely optional. After the gate, empty-store rebuild remains part of the DR verification procedure.

### Model versioning and readiness

Go `ModelV1` is the canonical model input. Models are content-hashed and release-pinned: a replica creates a model only when that exact version is absent, fails on unexpected drift and uses a reviewed migration for changes. An inspectable versioned JSON export and CI drift check replace the unverified `model.fga` mirror; this decision does not add a second DSL parser.

Readiness is composite: PostgreSQL health, OpenFGA reachability/model compatibility and successful initial critical reconciliation are required before traffic. A failed startup synchronization means not ready, not log-and-serve. Liveness remains process-only so a dependency failure does not cause a restart loop.

### Shared invalidation and revocation objectives

Multi-replica production requires Redis/shared invalidation. The memory backend is development-only. Cache failures retain the deliberate fail-open behavior to direct OpenFGA or PostgreSQL, with logging and metrics; cache unavailability must not itself fail requests.

Revocation is measured separately by path:

| Path | Required convergence |
| --- | --- |
| Cross-pod cached authorization after reconciliation/tuple deletion | Denial within **5 seconds** on the other replica |
| Keycloak group removal on a fresh-check path | Convergence within **60 seconds** |
| JWT-only authorization claims | Bounded by the short token lifetime, currently **≤ 5 minutes** |

Tenant deletion, credential rotation and kubectl access use fresh checks rather than waiting for a maximum background interval. Grant/revocation SLOs and reconciliation-age alerts are release evidence. The full two-pod procedure is in the [live E2E evidence runbook](../ops/v1-live-e2e-evidence.md).

## Consequences

- Recovery no longer depends on incomplete historical deltas or team-driven organization enumeration.
- Startup becomes safer, but a failed critical reconciliation intentionally prevents readiness.
- Model rollouts become deterministic and reviewable, with less mixed-model ambiguity.
- Production operates a shared invalidation dependency while preserving direct-check fail-open behavior on cache outage.
- Rebuild correctness requires broad domain adapter and permission-matrix coverage; incremental-only tests are insufficient.
- OpenFGA backup remains mandatory until the empty-store proof and continues to provide defense in depth afterward.

Related decisions are [ADR-0020](0020-v1-event-delivery-and-replay.md) for event replay and [ADR-0022](0022-production-dependency-baseline.md) for production topology and recovery objectives. Current and final evidence is indexed in the [v1 foundation review](../architecture/v1-foundation-review.md).
