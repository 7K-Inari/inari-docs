# Load test report — v1 scale envelope

**Document type:** M4 report of record
**Scope:** 100 clusters, 5,000 resource instances and 50 concurrent active sync streams, including churn and API load
**Current verdict:** **NOT RUN — RELEASE BLOCKED**
**Detailed execution contract:** [v1 live E2E evidence runbook](v1-live-e2e-evidence.md)

The accepted architecture sets the release gate and numeric thresholds before execution. This report contains no measured result. W1 owns the initial harness/baseline; W6 executes the coordinated candidate and fills every result from sanitized run evidence.

## Test plan

### Harness and environment

- `inari-agent/test/load/agentfleet/` owns the protocol-faithful simulator, runner and scenario CLI, reusing real registration, OAuth2, stream and command paths with deterministic synthetic capability/status producers.
- `inari-server/test/load/agentfleet/` owns schema-valid datasets, expected assignments, assertions, SQL/metric collection and manifests. Existing k6 scenarios remain the S5 API load source.
- A real-registration canary covers the ESO/Vault/agent golden path. Bulk run-scoped clients are setup fixtures, not independent tenant clusters or measured registration load.
- Baseline records the current NATS implementation. Candidate uses the fresh schema and PostgreSQL outbox/delivery workers without NATS or nats-box.
- Baseline and candidate run sequentially with identical node pools, dependency versions, dataset generator and recorded real-agent load shape. Failures are preserved; competing generators never run concurrently.

The preflight must prove the disposable `inari-e2e` / `inari-e2e.7kgroup.org` target, metrics and `pg_stat_statements` sources, nightly-reset coordination, readable backup, capacity, run-scoped identities and cleanup handlers before any load.

### Numeric scenarios

| # | Scenario | Load profile | Pass criteria |
| --- | --- | --- | --- |
| S1 | Steady state | 100 agents, 5,000 instances, recorded representative status/capability rates for 1 hour | Zero unexpected stream drops; planned token rotations reconnect within 30s with no visible duplicate command effects; API read p95 ≤ 500ms and p99 ≤ 2s; no OOM, panic or unexpected pod restart. |
| S2 | Sync peak | 50 concurrent active full syncs; remaining agents idle-connected | Every sync completes within 120s per agent; no send-queue overflow; command ack p95 ≤ 2s and p99 ≤ 5s; record SQL/CPU/WAL baseline comparison. |
| S3 | Agent churn | 10% of agents cycle every 5 minutes with checksum resync and duplicate commands | 100% resync within 120s per agent; zero lost commands and zero visible duplicate effects; S1 API latency remains within budget. |
| S4 | Cold start | All 100 agents connect after a control-plane restart | All streams established within 120s; fleet-wide resync within 5 minutes; Keycloak token p95 ≤ 2s and failures < 2%. |
| S5 | API under load | Existing k6 console/CLI/login/OpenFGA scenarios concurrent with S1 | S1 API/token thresholds hold; record OpenFGA Check/ListObjects p99; investigate any > 20% baseline regression even when absolute thresholds pass. |

### Required measurements

Record API p50/p95/p99 by route class; stream establishment/drop/resync; command dispatch/ack and duplicate effects; token refresh/reconnect concurrency; OpenFGA Check/ListObjects p99; server CPU/memory; PostgreSQL CPU, WAL, locks, pool saturation and SQL statements/second by hot-query family; capability chunks/items/round trips; material-status changed/unchanged results; and event lag/drain behavior.

Reports define messages/second and bytes/second by event type, payload distribution, full-sync chunk counts and database write amplification. A broker or worker backlog is not throughput success unless consumers and PostgreSQL drain it sustainably. Metrics use low-cardinality result/reason labels only.

## Results — NOT RUN

No baseline or candidate run IDs exist in this initial record. Placeholders below are explicit release-blocking states, not results awaiting interpretation.

| Scenario | Baseline run / result | Candidate run / result | Verdict |
| --- | --- | --- | --- |
| S1 steady state | NOT RUN | NOT RUN | NOT RUN |
| S2 sync peak | NOT RUN | NOT RUN | NOT RUN |
| S3 churn | NOT RUN | NOT RUN | NOT RUN |
| S4 cold start | NOT RUN | NOT RUN | NOT RUN |
| S5 API under load | NOT RUN | NOT RUN | NOT RUN |
| Event recovery and replay | NOT RUN | NOT RUN | NOT RUN |
| Two-pod HA/disruption and rolling N/N−1 | NOT RUN | NOT RUN | NOT RUN |
| Authorization revocation | NOT RUN | NOT RUN | NOT RUN |
| Kubeproxy scoped interruption | NOT RUN | NOT RUN | NOT RUN |
| Isolated PITR/OpenFGA recovery | NOT RUN | NOT RUN | NOT RUN |

The numeric event, HA, revocation, kubeproxy and DR gates are maintained in the [live E2E evidence runbook](v1-live-e2e-evidence.md) so this report and the operator guides cannot diverge.

## Diagnostic headroom — NOT RUN

The separate diagnostic uses **200 agents, 10,000 resource instances and 100 active syncs**, plus a **2× orchestration-event benchmark**. Record achieved rates, SQL/WAL behavior, first bottleneck and capacity limit. These are not hidden v1 launch gates, but a diagnostic failure that also invalidates a 100-cluster gate blocks release.

| Diagnostic | Result | First bottleneck / evidence |
| --- | --- | --- |
| 200 agents / 10,000 instances / 100 active syncs | NOT RUN | NOT RUN |
| 2× orchestration events | NOT RUN | NOT RUN |

One-thousand-plus-agent scenarios remain future architecture runway, not v1 release criteria. Any gateway extraction, sharding or JetStream relay proposal requires its own evidence-triggered review.

## Findings and follow-ups

W6 appends baseline/candidate comparisons, achieved query/write reductions, token and reconnect behavior, event recovery, first bottlenecks and links to sanitized artifacts. Every failed required gate receives an owning fix and rerun; no historical or CI-only result closes it.

## Verdict

**NOT RUN — RELEASE BLOCKED.** The v1 scale envelope and its associated production evidence gates have not been executed for the coordinated candidate.
