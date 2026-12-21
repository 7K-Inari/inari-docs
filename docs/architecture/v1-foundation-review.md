# v1 foundation review

**Document type:** initial pre-W2 architecture record
**Status:** decisions accepted; implementation planned; live evidence **NOT EXECUTED**
**Last updated:** 2026-12-18
**Source:** Inari pre-v1 cleanup and architecture assessment (Kandev task `e4ca7633-5c19-4b21-9c79-6801253532ff`)

This is the initial foundation record required before the fresh schema baseline. It separates source-derived current evidence from the approved target. It is not a load-test report and contains no measured benchmark results. [M1W6] appends final measurements and verdicts after executing the [live E2E evidence runbook](../ops/v1-live-e2e-evidence.md).

## Architectural verdict

The foundation remains a modular monolith with strict internal interfaces. The review changes correctness, ownership and operating contracts rather than replacing technologies to create distributed-system churn.

| Area | Selected decision and rationale | Canonical decision |
| --- | --- | --- |
| Deployable | Keep the modular monolith. Domain findings do not justify multiplying distributed transactions and operations. | [ADR-0019](../adr/0019-pre-v1-clean-baseline.md) |
| System of record | Keep PostgreSQL for tenant state, transactional audit/outbox, leases and recovery; strengthen constraints, pooling, indexes and retention. | [ADR-0020](../adr/0020-v1-event-delivery-and-replay.md) |
| Internal event delivery | Use PostgreSQL outbox rows and per-handler delivery workers. Remove the v1 internal NATS runtime and operational dependency while retaining a future relay seam. | [ADR-0020](../adr/0020-v1-event-delivery-and-replay.md) |
| Authorization | Keep OpenFGA as a complete rebuildable projection with pinned models and explicit readiness/recovery. | [ADR-0021](../adr/0021-authorization-projection-and-recovery.md) |
| Identity | Keep single-realm Keycloak Organizations/OIDC, exact issuer/audience checks, per-cluster clients and short token lifetimes. | [ADR-0021](../adr/0021-authorization-projection-and-recovery.md) |
| Agent protocol | Keep direct outbound h2c streams and N/N−1; add cluster-wide ownership and optimize polling/ingestion. | [ADR-0023](../adr/0023-agent-gateway-ownership-and-ingestion.md) |
| Production topology | Require validated HA dependencies and shared Redis invalidation for REST/API and agent control paths. | [ADR-0022](../adr/0022-production-dependency-baseline.md) |
| Kubectl data plane | Keep the dedicated single-replica kubeproxy outside the control-plane HA claim and measure self-healing interruption. | [ADR-0022](../adr/0022-production-dependency-baseline.md) |
| Larger topology | Defer extraction, additional brokers, direct agent-to-NATS, universal RLS, SPIFFE/mTLS and multi-region active-active until their evidence triggers are met. | [ADR-0020](../adr/0020-v1-event-delivery-and-replay.md), [ADR-0023](../adr/0023-agent-gateway-ownership-and-ingestion.md) |

## Current implementation evidence versus target

The observations below are from the attached source snapshot, not a live environment. Paths identify implementation evidence; target paths are downstream and do not imply current existence.

| Area | Current source evidence | Approved target posture | Owner / current state |
| --- | --- | --- | --- |
| Event relay | `inari-server/internal/audit/nats.go` couples PubAck waits to claim transactions and has the 50-attempt false-completion risk. | Short claim/outcome transactions, per-handler terminal state, expiring claims and durable replay. | W3 event workers + W4 integration / **planned** |
| Event deployment | Server chart and `gitops/platform/nats.yaml` make NATS part of the current candidate. | Candidate has no NATS/nats-box runtime or recovery dependency. | W4 integration + W4 recovery / **planned** |
| Agent ownership | `internal/agentgateway/session_registry.go` is process-local. | `agent_sessions` fencing directory, set-based renewal and bounded cross-pod convergence. | W2 schema + W3 agent scaling / **planned** |
| Command work | `stream.go` uses per-session polling; acknowledgement and namespaced-ID paths perform repeated lookups. | Pod-level wakeups, durable fallback, one-statement resolution and batch delivered marking. | W2 schema + W3 agent scaling / **planned** |
| Capability ingestion | `internal/capabilities/capabilities.go` and store reconciliation use per-item work. | Bounded set-based statements with duplicate folding and preserved sync semantics. | W3 agent scaling / **planned** |
| Status ingestion | Reconnect snapshots can repeat material writes in inventory/platform-resource stores. | Matched-but-unchanged reports create no timestamp, audit, outbox or notification writes. | W3 agent scaling / **planned** |
| Authorization rebuild | Team-driven role synchronization can miss empty organizations; every parent/grant class is not rebuilt. | Full current-state projection and empty-store allow/deny matrix verification. | W3 authz recovery / **planned** |
| Authorization readiness | Startup reconciliation can log and continue; model creation is not release-pinned by content. | Failed critical reconciliation blocks readiness; canonical Go model is content-hashed and exported for drift checks. | W3 authz recovery + W4 integration / **planned** |
| Production invalidation | Memory cache is a current default and GitOps OpenFGA is single-replica. | Shared Redis invalidation in multi-replica production and validated HA dependencies. | W4 integration / **planned** |
| Tenant constraints | Independent foreign keys can permit cross-tenant parent/child combinations; fleet addon scope uses a sentinel. | Tenant-aware composite constraints, explicit scope and adversarial SQL/API tests. | W2 schema / **planned** |
| Recovery | Current documentation and scripts have conflicting NATS/tuple-recovery assumptions. | NATS-independent PITR/WAL, Keycloak restore, empty-FGA rebuild and full agent/API verification. | W4 recovery + W6 evidence / **planned** |
| Scale evidence | Existing `test/load/` content is not the complete protocol-faithful fleet harness and report results are placeholders. | Sequential identical-shape baseline/candidate S1–S5 and numeric release verdicts. | W1 fleet baseline + W6 evidence / **NOT EXECUTED** |

## Tenant and relational invariant matrix

These invariants are requirements for `0001_v1_schema.sql`, not a second migration applied after the baseline.

| Boundary | Required invariant | Required verification |
| --- | --- | --- |
| Resource instance → cluster | Organization on the instance must match the referenced cluster through a tenant-aware composite key/FK. | Cross-tenant insert and update are rejected. |
| Cluster/addon repository references | Repository and credential references must belong to the same organization as their consumer. | Cross-tenant references fail; current sole-store behavior remains. |
| Resource targets and grants | Target, grant and organization identity must agree, including polymorphic target review. | Every supported target class has allow/deny and adversarial SQL coverage. |
| Rollout targets | Rollout, target and organization ownership must be structurally consistent. | Invalid target combinations fail without weakening supported fleet targeting. |
| Zone/account relationships | Tenant zone, cloud account and cluster references must share the intended organization. | Invalid zone/account links fail. |
| Catalog addon scope | Replace `cluster_id='*'` with explicit `fleet` or `cluster` scope and nullable cluster ID. | Fleet rows require null cluster; cluster rows require a valid same-org cluster. |
| Addon uniqueness | Enforce one fleet row per organization/catalog item and one cluster row per organization/cluster/catalog item through partial unique indexes. | Duplicate scope rows and cross-tenant rows fail. |
| Organization foreign keys | Review every `org_id` and polymorphic `target_id`; close accidental gaps. | Matrix links each supported relationship to a constraint or a deliberate written exception. |
| Audit/outbox retention | Retention-driven relationship exceptions are allowed only with an explicit reason and recovery-safe retention. | Replay/retention tests prove required history is not removed early. |
| PostgreSQL RLS | Do not enable universal RLS by default in this baseline. | Composite constraints, least-privilege roles, OpenFGA and adversarial tests define v1 posture. |

W2 implements and tests the matrix. W6 reruns adversarial verification against the coordinated candidate and records any deliberate exception in the [assessment ledger](../ops/v1-cleanup-assessment.md).

## Scale envelopes and measurement contract

| Envelope | Classification | Required outcome |
| --- | --- | --- |
| **100 clusters, 5,000 resource instances, 50 active sync streams** | Fixed v1 release gate | Baseline and candidate S1–S5, event recovery, HA, revocation and disruption evidence pass the numeric runbook thresholds. |
| **200 clusters, 10,000 instances, 100 active syncs** | Diagnostic headroom | Record achieved rates, first bottleneck and capacity limit; not a hidden launch requirement. |
| **2× orchestration-event benchmark** | Separate diagnostic | Record sustainable production/consumption, lag, SQL/WAL and first bottleneck; a queued backlog alone is not a pass. |
| **1,000+ agents** | Future architecture runway | Not a v1 gate. Measurements can justify gateway sharding or a future relay only through separate review. |

Every report defines messages/second and bytes/second by event type, payload-size distribution, full-sync chunk counts, reconnect/token-refresh rates, consumer lag and database write amplification. Baseline and candidate use the same dataset and load shape. P1 optimizations land before the final candidate run so one consistent release candidate is measured.

## Event, authorization and recovery requirements

### Event correctness

PostgreSQL is the replay source of truth. Delivery is at-least-once, handlers are idempotent, and transient infrastructure failures never become false completion. Required faults include process loss after side effect/before outcome, claim expiry, listener loss, dependency outage and total delivery-state loss. Steady oldest-event lag and post-outage drain must satisfy [ADR-0020](../adr/0020-v1-event-delivery-and-replay.md) and the numeric runbook.

### Authorization correctness

The rebuild covers every active and empty organization, team role/membership, parent edge, platform administrator and resource-target grant while excluding deleted state. Failed initial reconciliation blocks readiness. Production uses shared Redis invalidation and measures 5-second cross-pod cached denial, 60-second Keycloak fresh-check convergence and the ≤5-minute JWT-only bound. See [ADR-0021](../adr/0021-authorization-projection-and-recovery.md).

### Production availability and recovery

The 99.9%/zero-failed-request single-pod/node claim covers REST/API and agent control paths only. Kubeproxy remains one replica outside that claim. Production requires PITR/WAL, **RPO ≤ 5 minutes** and **RTO ≤ 60 minutes** through complete PostgreSQL, Keycloak, OpenFGA, event and agent verification. Full disruption access is limited to the approved disposable E2E preflight and cleanup contract. See [ADR-0022](../adr/0022-production-dependency-baseline.md).

Audit storage is application-level append-only and exportable, not WORM or immutable-compliance storage; PostgreSQL superusers can alter rows.

## Child and wave ownership

Task IDs make the implementation handoff explicit. The [assessment ledger](../ops/v1-cleanup-assessment.md) is the finding-level index and records PRs as they become available.

| Wave / owner | Kandev task ID | Foundation handoff |
| --- | --- | --- |
| W1 fleet harness and baseline | `a1f8cd50-176a-4c19-9174-31e4f8416a42` | Real registration canary, representative load shape, preflight and baseline S1–S5. |
| W2 schema/config baseline | `7420d85e-150d-4f4a-a327-6168be4c0016` | Consume this invariant matrix and ADRs before freezing `0001_v1_schema.sql`. |
| W3 PostgreSQL event workers | `6bb93248-6e57-49e4-b183-441ee6215f55` | Delivery state, workers, replay, idempotency and retention module. |
| W3 authorization recovery | `1d17f5c5-fcad-4ad3-ba1e-dc4c86315fb6` | Projection, model, readiness and Redis revocation tests. |
| W3 agent scaling | `1d132b8a-73f8-4054-aaf4-b122dd63b7a7` | Ownership, command wakeups, ingestion/status optimization and token jitter. |
| W4 server/production integration | `e7530bba-cdea-4b3b-89f9-429389c4c86e` | Composition, shared metrics, NATS removal and validated production profiles. |
| W4 recovery hardening | `81dba915-8044-4fb3-8f1d-e150c5a92a57` | Pool/retention/Keycloak hardening and NATS-independent backup/restore tooling. |
| W5 contract reset | `41bce286-0bdf-4042-8bad-d909938aafec` | Coordinated API/protocol/extension reset and restoration of additive gates. |
| W6 integrated evidence | `fbe28f1b-bcdf-4ef2-aea9-189f65b5238b` | Execute all required live gates and append final results and verdicts below. |

## W6 measured results — NOT EXECUTED

No baseline, candidate, HA, revocation, diagnostic or DR run has been executed for this document. Every field below remains release-blocking until W6 supplies sanitized evidence.

| Result field | Baseline | Candidate | Verdict / evidence |
| --- | --- | --- | --- |
| Run ID / exact SHA set | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| S1–S5 achieved load and latency | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Messages/second and bytes/second by event type | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| SQL rate, round trips, WAL and lock/pool behavior | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Idle command polling and ack-waiter query rate | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Capability/status write reduction | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Event lag, recovery and replay | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Two-pod fencing and rolling N/N−1 | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Revocation convergence | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Kubeproxy interruption/self-healing RTO | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| PITR RPO/RTO and full verification | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| 200/2× diagnostic first bottleneck | NOT EXECUTED | NOT EXECUTED | Diagnostic only; NOT EXECUTED |
| Overall foundation verdict | NOT EXECUTED | NOT EXECUTED | **RELEASE BLOCKED — NOT EXECUTED** |
