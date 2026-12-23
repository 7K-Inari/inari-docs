# High availability

The selected production control-plane target is **99.9% availability** with **zero failed user requests during loss of one pod or one node**. This page defines the required posture and its exact scope. It is not evidence that the current development defaults or an ordinary release smoke satisfy that target.

!!! warning "Release evidence required"

    Production HA sign-off is **blocked** until the coordinated candidate passes the [v1 live E2E evidence runbook](../ops/v1-live-e2e-evidence.md). Current live verdict: **NOT EXECUTED**. Development profiles remain supported but are not production HA profiles.

## Availability target and scope

| Budget | Value |
| --- | --- |
| Availability target | 99.9% for REST/API and agent control paths |
| Max downtime per year | ≤ 8.77 h |
| Max downtime per month | ≤ 43.8 min |
| Single-pod/node disruption | Zero failed REST user requests; agent control reconnect and ownership must meet the live gate |

The claim covers REST/API user requests and agent registration, stream, command and ingestion control paths. Beyond a single pod/node failure, recovery is governed by **RPO ≤ 5 minutes** and **RTO ≤ 60 minutes** in the [DR runbook](backup-restore.md).

### Kubeproxy is outside the claim

`inari-kubeproxy` remains a dedicated **single-replica** kubectl data plane. Tunnel sessions are pinned to its process, so v1 relies on Kubernetes self-healing rather than active-active kubeproxy replicas. Kubectl requests may fail during restart or rescheduling.

The scoped drill kills/restarts kubeproxy during control-plane load. REST/API and agent control paths must remain healthy, while kubectl interruption and self-healing RTO are measured separately. Kubeproxy recovery is never counted as evidence that kubectl itself is HA-covered. See [ADR-0022](../adr/0022-production-dependency-baseline.md).

## Component matrix

| Component | Required production model | Verification / notes |
| --- | --- | --- |
| `inari-server` | At least 2 replicas with readiness, PDB and anti-affinity/topology spread | Agent-serving scale-out requires cluster-wide fencing, set-based renewal, graceful drain and two-pod tests from [ADR-0023](../adr/0023-agent-gateway-ownership-and-ingestion.md). Failed critical reconciliation blocks readiness; liveness remains process-only. |
| `inari-console` | At least 2 stateless nginx replicas with PDB and spreading | Any replica can serve a request; disruption evidence still covers the console path. |
| PostgreSQL event delivery | Outbox plus per-handler delivery workers on the shared HA database | At-least-once/idempotent handlers, expiring claims and replay according to [ADR-0020](../adr/0020-v1-event-delivery-and-replay.md). NATS and nats-box are not candidate dependencies. |
| Redis/shared invalidation | Required for multi-replica production authorization invalidation | Memory cache is development-only. Redis outage fails open to direct OpenFGA/PostgreSQL checks with logging/metrics; revocation convergence still requires live proof. |
| PostgreSQL | CNPG or managed HA with TLS and PITR/WAL | Includes explicit connection budgets, monitored backup and isolated restore drills. |
| Keycloak | At least 2 replicas with stable issuer and externalized rotated credentials | Realm sync preserves runtime-managed Organizations, groups and per-cluster clients. |
| OpenFGA | At least 2 replicas with anti-affinity/PDB and model-compatible rollout | Empty-store rebuild and complete permission matrix follow [ADR-0021](../adr/0021-authorization-projection-and-recovery.md). Backup is mandatory until that proof passes. |
| `inari-agent` per tenant cluster | Active-passive `replicas: 2` with leader election | Fail-closed command dispatch and checksum resync remain. N/N−1 mixed-agent rolling evidence is mandatory. |
| `inari-kubeproxy` | Exactly 1 replica with self-healing | Outside the 99.9% control-plane claim; measure its kubectl interruption separately. |

## PostgreSQL pool and listener budget

The frozen configuration budget is not a capacity claim: each `inari-server` pod has `MaxConns=20`, `MinConns=2`, with one event-dispatcher LISTEN connection and one combined agentgateway session/command LISTEN connection, leaving 18 query/transaction slots. Kubeproxy uses 8/Min1 with no listeners; maintenance and tool processes use 4 with no listeners. All use explicit 30-minute lifetime, 5-minute jitter, 5-minute idle, 30-second health check, and 5-second connect timeout.

For `S` server replicas, `K` kubeproxy replicas, `J` concurrent maintenance Jobs, and `H` PostgreSQL operator/CNPG/backup headroom, require `max_connections >= 20S + 8K + 4J + H`. The selected 2/1/1 topology needs 52+H; H=16 gives floor 68 and the configured 200 passes. Integration validates this formula and must not hide listener reservations. Recovery tests hold both listeners, saturate all 18 query slots, bound the extra acquire timeout, and prove recovery/metrics without terminating peer workloads.

Outbox replay retention starts at 720 hours (30 days) in development and is explicit in production. This is independent of the five-minute RPO. Notification, verification, and operator-owned audit hot/archive policies are separately bounded, and terminal tenant-approval history is pruned only after terminal delivery and the replay horizon.

## Required production value boundaries

Use `charts/*/values-production.yaml` as the chart starting point or select `profiles/production` with Kustomize. `profiles/development` preserves the single-replica development installation. Production rendering fails closed on insecure or invalid HA combinations; `scripts/test-production-profiles.sh` supplies positive and negative evidence. The profile is still not live HA evidence.

### Server and console

| Chart | Required settings |
| --- | --- |
| `inari-server` | `replicaCount: 2`; `probes.readiness.enabled: true`; `probes.liveness.enabled: true`; `pdb.enabled: true`; `pdb.minAvailable: 1`; `podAntiAffinity.enabled: true`; production-appropriate `topologySpreadConstraints`; `cache.backend: redis`; external hardened `redis.urlSecret` referencing a `rediss://` URL (or a separately approved production Redis composition). |
| `inari-server` kubeproxy block | `kubeproxy.replicaCount: 1`; do not scale it out as part of the control-plane HA profile. |
| `inari-console` | `replicaCount: 2`; `pdb.enabled: true`; `pdb.minAvailable: 1`; production `affinity` and `topologySpreadConstraints` to spread replicas. |

The server chart's `pdb` and `podAntiAffinity` render only when `replicaCount >= 2`. The existing Redis subchart is a development/E2E standalone option, not the required hardened production topology.

Each server pool reserves one outbox LISTEN connection and one combined agentgateway session/command LISTEN connection. Defaults are server 20, kubeproxy 8 and maintenance 4 maximum connections. Require `max_connections >= 20S + 8K + 4J + H`; two servers, one kubeproxy and one maintenance Job need `52 + H`, or 68 with `H=16`. Kubeproxy remains one replica and adds no LISTEN reservation.

Tenant deletion, credential rotation and kubectl access use fresh authorization checks. Production uses shared Redis for ordinary cached authorization and validates a configured realm/client token lifetime of at most 300 seconds; actual issued-token proof remains part of the live evidence run.

### Platform dependencies

| Area | Required settings / target |
| --- | --- |
| PostgreSQL | `postgresql.instances >= 2`; `postgresql.backup.enabled: true`; valid `postgresql.backup.objectStoreName`; production `postgresql.auth.existingSecret` rather than known development passwords; TLS and continuous WAL archiving. |
| Keycloak | `keycloak.instances >= 2`; stable `keycloak.hostname.hostname`; `keycloak.hostname.strict: true`; external rotated admin/provisioner secrets; `keycloak.realmSync.enabled: true` only with verified preservation of runtime-managed resources. |
| OpenFGA | Production overlay sets at least 2 replicas with anti-affinity/PDB and a tested model-compatible rolling upgrade; the current single-replica GitOps default is not production posture. |
| Agent | `replicas: 2` and `leaderElection.enabled: true`; never run multiple active agents without the lease. |

Production rendering must reject known credentials, missing external secret references, required-TLS omissions, unstable issuer, disabled required backups and single-replica hard dependencies in a declared HA profile. Positive and negative fixtures are release gates.

## Validation

Execute the [live E2E evidence runbook](../ops/v1-live-e2e-evidence.md), including:

- two selected server pods receiving duplicate streams for one cluster, stale release/renewal checks and lost-notification fallback;
- server pod kill, controlled node drain, dependency failover and rolling deployment during S1 traffic and commands;
- zero failed REST user requests, ownership convergence within its documented lease SLO and agent reconnect within 30 seconds;
- N/N−1 mixed-agent behavior, readiness removal after failed reconciliation and PDB/anti-affinity checks;
- two-pod shared-Redis revocation within 5 seconds after reconciliation/tuple deletion, 60-second Keycloak fresh-check convergence and the ≤5-minute JWT-only bound;
- the separately scoped single-replica kubeproxy interruption drill;
- isolated PITR/WAL recovery at RPO ≤ 5 minutes and RTO ≤ 60 minutes with complete post-restore verification.

Results, run IDs and final verdicts belong in the [load report](../ops/load-test-v1.md), [foundation review](../architecture/v1-foundation-review.md), DR runbook and evidence index. Until then every result is **NOT EXECUTED** and production HA remains unsigned.
