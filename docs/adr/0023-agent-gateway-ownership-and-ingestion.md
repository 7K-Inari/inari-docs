# 23. Agent gateway ownership and ingestion

- Status: Accepted
- Date: 2026-12-18
- Deciders: Inari platform engineering
- Source: Inari pre-v1 architecture review (Kandev task `e4ca7633-5c19-4b21-9c79-6801253532ff`)

> **Implementation status:** planned. Multi-replica agent serving and the production HA claim remain blocked until the integration and live disruption evidence passes. The [final W6 assessment](../ops/w6-agentfleet-assessment.md) records an ordinary candidate smoke PASS but a reference warm-up FAIL; dependent comparison and HA/DR evidence was not executed. No G2, production readiness, or parent completion is claimed.

## Context

Agent streams terminate directly in inari-server over h2c; an internal broker does not absorb connection, protocol decode, command polling or ingestion work. Source review found five v1 hot-path and HA limits:

- `session_registry.go` is process-local, so duplicate streams for one cluster can exist on different server pods without cluster-wide fencing.
- each session polls durable commands every second, while acknowledgement waiters poll repeatedly and resolve namespaced command IDs through multiple lookups;
- capability and soft-delete work performs per-item statements;
- reconnect snapshots can repeat material status and create duplicate writes and audit/outbox events;
- planned token-expiry rotation reconnects immediately, allowing a fleet cold start to remain synchronized on each token lifetime.

The v1 answer is to fix these paths directly while preserving durable queues, N/N−1 and at-least-once/idempotent behavior.

## Decision

### Cluster-wide session ownership

A fresh `agent_sessions` directory will use `cluster_id` as its primary key and store a unique fencing `session_id`, owning server instance and expiry.

- Stream admission acquires a new fencing generation; the new stream wins.
- Same-pod registration still cancels its local predecessor.
- Release and deletion are conditional on the same generation, so a stale owner cannot remove the replacement.
- One PostgreSQL ownership-change notification asks the previous owner's pod to drain. Lease expiry is the recovery path when that notification is lost.
- Every live session owned by one pod renews in **one set-based statement per renewal interval**, returning lost generations. Renewal is never one query per agent.
- TTL, renewal and jitter are configurable, and the notification listener is included in the database connection budget.
- Graceful shutdown stops admission, closes streams and releases only generations still owned by that pod.

Extension invocation consults the cluster-wide unexpired-session directory instead of a process-local live-session check.

The contract is **bounded ownership convergence with at-least-once/idempotent processing**. A lease is not instant fencing, exactly-once ingestion or a guarantee that two pods can never overlap briefly. Strict zero-overlap routing would require a separate controller-specific ADR; portable Gateway API HTTPRoute alone does not supply it.

### Command wakeups and durable fallback

One dedicated PostgreSQL listener connection per server pod receives short cluster/command wakeups. PostgreSQL remains the source of truth and notifications are lossy hints.

- Notify after commit when a command becomes pending and when it reaches acked/nacked. A schema trigger may guarantee coverage of every writer, including transactional credential-minting inserts and ordinary queue producers. Rollback emits no wakeup.
- Dispatch on session start and matching wakeup. A bounded, jittered fallback interval no shorter than `CommandRetryAfter` recovers missed notifications and listener failure.
- Unacknowledged commands retain durable retry-expiry redelivery.
- Acknowledgement waiters perform an initial durable read, then use terminal-status wakeups and a slow fallback rather than polling every 500ms.
- A bare command ID and every known namespaced form resolve in one cluster-scoped statement, rejecting ambiguity and preserving N/N−1 payload behavior.
- Commands sent in one dispatch pass may use batch delivered marking. A crash before that update remains an accepted at-least-once duplicate.

A global SKIP LOCKED command-claim dispatcher is deferred until measurements show the adaptive fallback is a bottleneck.

### Set-based capability ingestion

Capability upsert and delete-missing reconciliation will use a bounded number of set-based statements, such as `INSERT`/`UPDATE ... FROM` or `UNNEST`, rather than N statements wrapped in a batch.

One transaction per chunk/finalization, last-seen semantics, soft-delete resurrection, audit/outbox aggregation and full-sync keep-set/checksum behavior remain. Duplicate capability keys are folded deliberately, mixed upsert/delete input retains last-action-wins, and applied/audit counts remain accurate. Empty upsert/delete/keep sets and nil schema/UI hints remain valid.

Agent-side byte-bounded chunking and 100ms/64-item burst coalescing are unchanged. Addon report batching occurs only if measured query share justifies it.

### Material status changes

Server stores distinguish unmatched, materially changed and matched-but-unchanged reports using an atomic conditional update or locked equivalent.

A materially identical report returns matched but does not bump `updated_at`/`reported_at`, append audit/outbox rows or emit a notification. Health, sync, state, message, observed revision, operation identity/phase/finish and other contract-significant fields participate in material comparison; volatile observation timestamps alone do not force a write.

A genuine change still emits exactly one current audit/outbox event. `updated_at`/`reported_at` mean last material status change, while cluster `last_seen_at` remains fleet liveness. No lossy in-memory latest-state queue is introduced.

### Planned token rotation

Planned token-expiry reconnect uses bounded jitter tied to the remaining validity window and OAuth2 early-refresh margin. The old token must not expire before reconnect, and early refresh must not cause an immediate second rotation. Failure reconnect remains prompt, token expiry/revocation semantics are unchanged, and cancellation interrupts the jitter wait.

## Required verification

Two gateway instances over one PostgreSQL database must cover cross-pod duplicate streams, stale release/renewal, owner death/TTL takeover, lost notifications, listener reconnect, command delivery during takeover and rolling drain. Command tests cover commit/rollback notification, fallback, redelivery, one-query resolution, waiter timeout and idempotency. Ingestion tests cover large mixed batches, duplicates, ordering, resurrection, empty syncs and replay. Status tests cover duplicate reconnect snapshots, unmatched/cross-cluster reports, every material field and concurrent duplicate snapshots, including assertions that duplicates create no additional audit, outbox or notification side effects.

The [live E2E evidence runbook](../ops/v1-live-e2e-evidence.md) fixes the v1 gate at **100 clusters/5,000 instances/50 active syncs** and the diagnostic at **200/10,000/100**. It records query/write reductions, token rates, reconnect concurrency and fencing timelines. The controlled W6 reference warm-up **FAILED** at 17/100 complete with 83 pending at the unchanged 120-second gate. Reference S1–S5, matched candidate S1–S5, HA/ownership/DR, and dependent diagnostics are **NOT EXECUTED** because no complete reference manifest exists. **W4 remains SKIPPED, NOT PASSED.**

## Consequences

- Multi-replica agent HA has a cluster-wide ownership contract instead of relying on load balancing or process-local state.
- Idle agents and acknowledgement waiters no longer require their current polling rates, while durable fallback preserves recovery.
- Set-based ingestion and no-op suppression reduce database work without weakening genuine event delivery.
- LISTEN/NOTIFY adds listener recovery and connection-budget work, but never becomes a second source of truth.
- Brief ownership overlap remains possible and is handled by idempotency; this is an explicit trade-off.
- Gateway extraction, consistent-hash routing, global command claims, heartbeat batching or direct agent-to-NATS require separate evidence and ADRs. JetStream reconsideration follows [ADR-0020](0020-v1-event-delivery-and-replay.md).
