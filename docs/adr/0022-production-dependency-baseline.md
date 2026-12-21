# 22. Production dependency baseline

- Status: Accepted
- Date: 2026-12-18
- Deciders: Inari platform engineering
- Source: Inari pre-v1 architecture review (Kandev task `e4ca7633-5c19-4b21-9c79-6801253532ff`)

> **Implementation status:** required production posture, not shipped-default evidence. Production profiles, disruption runs and recovery drills remain release gates.

## Context

Development defaults make local installation simple but do not establish a production availability or recovery claim. Current source and release content include single-instance PostgreSQL, Keycloak and OpenFGA profiles, disabled PostgreSQL backup, per-process memory cache, development credentials and TLS/issuer settings that require operator hardening.

The availability claim also needs a precise boundary. REST/API and agent control paths can be designed for multi-replica disruption tolerance. The dedicated kubectl/kubeproxy data plane deliberately remains one replica because its tunnel sessions are pinned to that process; including it silently in the same claim would be misleading.

## Decision

We will require an explicit, validated **production dependency baseline** for the selected v1 production release. Development profiles remain supported and deliberately separate; no chart may silently present a single-node development installation as production HA.

### Availability scope

The production control-plane target is **99.9% availability** and **zero failed user requests during loss of one pod or one node**. It applies only to:

- REST/API user paths; and
- agent registration, stream, command and ingestion control paths.

The `inari-kubeproxy` kubectl data plane is **outside this claim**. It remains at one replica with Kubernetes self-healing. Kubectl requests may fail while it restarts or is rescheduled, and the live drill records the actual interruption and recovery time. REST/API and agent control paths must remain healthy during that drill.

### Required production dependencies

- **PostgreSQL:** CNPG or managed HA, TLS, explicit per-component/per-pod connection budgets, PITR with continuous WAL archiving, monitored backups and restore drills.
- **Keycloak:** at least two replicas, stable public hostname/issuer, externalized rotated administrative credentials and a static realm configuration path that preserves runtime-managed Organizations, groups and per-cluster clients. Chart-owned clients/scopes/mappers are separated from runtime-owned resources and realm-sync preservation is tested.
- **OpenFGA:** at least two replicas, anti-affinity/PDB and a model-compatible rolling upgrade. Empty-store rebuild follows [ADR-0021](0021-authorization-projection-and-recovery.md).
- **Redis/shared invalidation:** required for multi-replica production authorization invalidation. Memory cache remains development-only; runtime cache failure fails open to direct authorization/database checks.
- **inari-server and console:** at least two replicas with readiness, PDB and appropriate anti-affinity/topology spread. Agent-serving multi-replica promotion additionally requires [ADR-0023](0023-agent-gateway-ownership-and-ingestion.md).
- **Event delivery:** PostgreSQL outbox and workers according to [ADR-0020](0020-v1-event-delivery-and-replay.md). NATS and nats-box are not candidate dependencies.

Production rendering and values/schema validation must fail closed on known development credentials, missing external secret references, required-TLS omissions, an unstable issuer, disabled required backups or a declared HA profile with single-replica hard dependencies. Positive and negative fixtures prove each rule.

### Recovery objectives

Production requires **RPO ≤ 5 minutes** and **RTO ≤ 60 minutes**.

RPO is backed by PITR/WAL recovery, not logical dumps alone. RTO starts at incident declaration and ends only after complete verification: PostgreSQL and Keycloak restoration, empty-store OpenFGA rebuild, full authorization matrix, audit/outbox/delivery replay, canonical API/UI smoke and agent reconnection/resync. First-pod readiness does not end RTO.

The isolated recovery procedure is defined in the [DR runbook](../operator-guide/backup-restore.md) and [live E2E evidence runbook](../ops/v1-live-e2e-evidence.md).

### Authorized live evidence environment

A full coordinated disruption window is approved only for the intended disposable shared E2E environment after its preflight proves the target. Run-scoped fixtures, scaling, rollouts, pod kills, dependency outages and isolated restore drills are authorized there. Cleanup and restoration are mandatory, including interrupted runs.

This approval does not authorize production disruption, broad secret access or unscoped fixtures. Numeric gates, naming, backup/reset coordination, sanitization and cleanup are recorded in the evidence runbook.

## Consequences

- Production installation fails visibly on insecure or invalid HA configuration rather than inheriting development defaults.
- The availability statement is narrower and testable, with kubectl interruption reported honestly.
- Redis and HA dependencies add operational cost, but their absence blocks the selected production claim rather than being hidden exceptions.
- PITR/WAL and full post-restore verification require more than the existing logical fresh-kind drill.
- Missing production-profile validation, two-pod disruption evidence, revocation proof or recovery evidence prevents v1 production sign-off.

Current source findings and release status are indexed in the [v1 foundation review](../architecture/v1-foundation-review.md). The scoped kubeproxy addendum remains in `inari-server/docs/decisions/0014-kubectl-gateway-kubeproxy-tunnel.md` without changing that ADR's data-plane design.
