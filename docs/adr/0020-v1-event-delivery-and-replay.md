# 20. v1 event delivery and replay

- Status: Accepted
- Date: 2026-12-18
- Deciders: Inari platform engineering
- Supersedes: [ADR-0014](0014-nats-event-bus-outbox-relay.md) for v1 internal event delivery
- Source: Inari pre-v1 architecture review (Kandev task `e4ca7633-5c19-4b21-9c79-6801253532ff`)

> **Implementation status:** implemented in the v1 candidate. PostgreSQL workers, NATS-free deployment wiring and operator maintenance commands are present; live production, HA and recovery evidence remains a downstream release gate.

## Context

Every inari-server mutation writes business state, audit state and an outbox row in one PostgreSQL transaction. ADR-0014 selected JetStream relay and durable consumer groups for internal handlers, but source review found that the implementation does not satisfy its recovery contract:

- `inari-server/internal/audit/nats.go` holds a database transaction and row locks while publishing asynchronously and waiting for PubAcks, coupling lock time and pool occupancy to broker health.
- A transport failure increments attempts for every claimed row. At 50 attempts a row can be marked published without a PubAck, permanently skipping it after recovery.
- One outbox `last_error` cannot represent independent terminal state for multiple handlers, and no supported operator replay command exists.
- Every durable consumer receives the broad outbox subject and then acknowledges unrelated event types, multiplying traffic and wakeups.

All 13 durable handler groups are internal to the modular monolith. NATS does not terminate agent streams, absorb per-agent command polling or capability writes, or reduce Keycloak token issuance. The former kubectl frame-bus motivation is also obsolete: kubectl uses a direct h2c stream.

## Decision

We will use the **PostgreSQL transactional outbox plus per-handler delivery workers as the only v1 internal delivery path**. NATS JetStream and its runtime, chart, GitOps and recovery coupling are removed from the v1 candidate. We will not run two internal delivery implementations or retain a runtime dual-mode fallback.

### Delivery state and worker transaction boundaries

A fresh schema will include per-event, per-handler delivery state with a claim lease, expiry, attempt schedule and terminal result. Workers will:

1. Claim eligible rows in a short PostgreSQL transaction using `FOR UPDATE SKIP LOCKED`.
2. Execute the handler outside that transaction.
3. Record success, retry or terminal failure in a second short transaction.

Delivery rows include `next_attempt_at` and expiring leased claims so worker loss cannot strand work. PostgreSQL remains the source of truth. LISTEN/NOTIFY may reduce wakeup latency, but notifications are lossy hints; bounded polling and lease expiry remain recovery mechanisms.

Infrastructure outages in PostgreSQL, OpenFGA, Keycloak, Git or a future relay are transient conditions, not poison messages. Permanent handler errors require explicit classification and an operator-visible terminal state.

### Correctness contract

The supported contract is **at-least-once transport plus tested idempotency and durable replay**, not exactly-once delivery.

Every handler class must cover crash-after-side-effect/crash-before-outcome redelivery. Replay from PostgreSQL must work after loss or recreation of all worker delivery state and active claims. A replay must not produce visible duplicate effects.

Outbox and delivery retention is bounded and sized from measured growth and recovery requirements. Deletion must not destroy events still needed for replay or the selected recovery point objective.

Operators receive replay tooling and evidence for replay outcomes. Metrics and alerts include oldest undelivered event age, per-handler lag, retries, dead letters and replay results; backlog count alone is insufficient.

### Stable seam and deployment removal

The v1 work retains stable event envelopes, event IDs and versions, handler idempotency keys, per-handler delivery state, the replay contract and a narrow external-event `Publisher` seam. Domain handlers and business transactions must not depend on a broker-specific API.

The candidate removes the NATS subchart and GitOps Application, nats-box operational coupling, obsolete tunnel-subject helpers and NATS backup/restore requirements. Backup and restore must succeed with NATS and nats-box absent.

Agent streams continue to terminate directly in inari-server over h2c. [ADR-0023](0023-agent-gateway-ownership-and-ingestion.md) owns their ownership, command and ingestion behavior.

### Release evidence

The fixed v1 envelope is **100 clusters, 5,000 resource instances and 50 concurrently active sync streams**. A **200-cluster/10,000-instance/100-active-sync** run and a separate **2× orchestration-event** benchmark are diagnostic headroom, not hidden launch requirements.

Baseline and candidate runs use identical datasets and load shapes. The candidate report records achieved lag, SQL and WAL behavior, connection-pool pressure and the first bottleneck. Required thresholds and recovery faults are defined in the [live E2E evidence runbook](../ops/v1-live-e2e-evidence.md). Current evidence status is **NOT EXECUTED**.

## Consequences

### Easier

- Database transactions are short and independent of broker PubAck latency.
- Each handler has inspectable retry, terminal and replay state.
- Recovery no longer depends on NATS or nats-box health.
- One tested delivery path reduces operational and rollout combinations.

### Harder and retained trade-offs

- PostgreSQL carries delivery workload in addition to system-of-record traffic; pool budgets, indexes, WAL and retention require measurement.
- Handler idempotency becomes a hard correctness requirement because duplicates remain possible.
- Replay and retention require owned operator tooling rather than an implicit broker retention policy.
- External event consumers cannot assume a JetStream endpoint in v1.

**Revisit a JetStream relay only when** sustained internal lag, database WAL or lock pressure remains after relational optimization; committed independent external consumers justify it; or workers need decoupling across failure domains. The stable PostgreSQL outbox remains the system of record and any future relay is introduced through a separately reviewed transport/deployment ADR, not a domain-handler rewrite.

Current findings, ownership and final verdicts live in the [v1 foundation review](../architecture/v1-foundation-review.md) and [cleanup assessment](../ops/v1-cleanup-assessment.md). Operator replay, retention, readiness and rebuild procedures are in [event and authorization maintenance](../operator-guide/event-and-authorization-maintenance.md).
