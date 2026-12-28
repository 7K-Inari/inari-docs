# Agent command and sync

## Scope and observation points

Use this runbook for command lifecycle/roundtrip, gateway ingestion, agent sync/resync, and capability/status measurements.

- Central command availability, ACK latency, and gateway ingestion use `service_name="inari-server"` on private `:9090/metrics`.
- Agent execution and end-to-end sync observations use `service_name="inari-agent"` on tenant-local `:8080/metrics`.
- `scope="gateway"` and `scope="agent"` are mandatory sync distinctions. Neither replaces `service_name`, and neither may be pooled with the other.

## Signals and canonical panels

| Signal | Exact catalog identity | Interpretation |
| --- | --- | --- |
| Command lifecycle | `inari.agent.command.events`, `inari.agent.command.duration` | Producer-specific lifecycle/stage events and durations |
| Command roundtrip | `inari.agent.command.roundtrip.duration` | Server dispatch-to-terminal-ACK by operation, result, and stage |
| Delivered batch | `inari.agent.command.delivered-batch.size` | Server delivered batch-size histogram |
| End-to-end sync | `inari.agent.sync.duration` | Handshake-to-terminal path with `sync_kind`, `result`, and `scope` |
| Agent sync freshness | `inari.agent.sync.last-success-timestamp` | Tenant-local last successful end-to-end sync |
| Server capability processing | `inari.capability.operations`, `inari.capability.items`, `inari.capability.store-statements`, `inari.capability.operation.duration` | Bounded operation outcomes/items/SQL work; operation duration is not end-to-end sync |
| Server status | `inari.status.reports` | Bounded route/kind/result observations |
| Agent status | `inari.agent.status.reports` | Tenant-local capability/status/addon/metadata outcomes |
| Agent capability updates | `inari.agent.capability.updates-sent`, `inari.agent.capability.update-batch-size`, `inari.agent.capability.update-chunk` | Sent updates, batch size, and chunk bytes |

Canonical panels:

- [query-agent-command-availability](../metrics-and-slos.md#query-agent-command-availability)
- [query-agent-ingestion-availability](../metrics-and-slos.md#query-agent-ingestion-availability)
- [query-fleet-resync-max](../metrics-and-slos.md#query-fleet-resync-max)
- [query-command-ack-p95](../metrics-and-slos.md#query-command-ack-p95) and [query-command-ack-p99](../metrics-and-slos.md#query-command-ack-p99)
- [query-capability-sync-max](../metrics-and-slos.md#query-capability-sync-max)

## Bounded interpretation

1. **Check collection and each denominator independently.** Command availability is gated per operation. Ingestion has its own gateway denominator. Each real-request component uses the 30-event short-window and 1,000-event 30-day gates; never borrow volume from API, registration, stream, or another operation.
2. **Select terminal roundtrip only.** Command availability and ACK p95/p99 use `stage="total"` and retain `operation`. Use `dispatch_wait`, `delivery`, `execution`, and `ack_processing` only to localize a terminal problem; they are not interchangeable totals.
3. **Distinguish producer-specific duration.** `inari.agent.command.duration` can explain a server dispatch/ACK or agent execution stage, but it does not replace the server terminal roundtrip.
4. **Separate ingestion from agent sync.** Gateway ingestion availability and fleet resync use `scope="gateway"`; per-agent capability/status sync uses `scope="agent"`. Compare them for diagnosis without pooling their numerators or denominators.
5. **Do not substitute SQL timing.** `inari.capability.operation.duration` measures its declared SQL/finalize operation. Use end-to-end sync duration for the sync/resync gate, and correlate capability items/store statements to locate work volume.
6. **Inspect bounded work dimensions.** Use operation, sync kind, result, scope, handler-like route/kind where declared, batch, and chunk families. Command IDs, cluster IDs, payloads, repository names, and raw errors never become labels.
7. **Treat duplicate effects as separate evidence.** A successful ACK or sync ratio does not prove idempotent side effects. The load/evidence procedures own duplicate-command and lost-command assertions.

## Symptom guide

| Observation | Bounded next checks | What remains unproven |
| --- | --- | --- |
| Command availability degrades for one operation | Inspect that operation's terminal results and diagnostic stages; compare producer-specific duration where authorized | Do not hide it by aggregating all operations |
| ACK p95/p99 degrades | Inspect summed terminal buckets by `le,operation`, then dispatch/delivery/execution/ACK-processing stages | Quantiles do not prove duplicate-free effects |
| Gateway ingestion degrades while agent sync looks healthy | Compare server `scope="gateway"` with tenant-local `scope="agent"` and inspect sync kind/result | One scope cannot clear the other |
| Agent sync is stale | Inspect last-success freshness, sync results/kind, capability update/chunk/batch work, and stream connectivity | SQL operation duration alone is not sync freshness |
| Status errors rise | Distinguish server `inari.status.reports` from agent `inari.agent.status.reports` by producer and bounded kind/result | Do not infer a specific tenant/resource from labels |

The [load report](../../ops/load-test-v1.md) and [live E2E evidence runbook](../../ops/v1-live-e2e-evidence.md) own command ACK, sync, churn, cold-start, duplicate-effect, and fleet gates. Those live results remain NOT_RUN/NOT EXECUTED; this runbook does not issue commands, generate load, or run a disruption.
