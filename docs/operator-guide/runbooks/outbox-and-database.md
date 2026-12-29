# Outbox and database

## Scope

Use this runbook for durable outbox delivery, replay/retention/listener signals, and server DB-pool state. All are central `service_name="inari-server"` observations on private `:9090/metrics`.

## Signals and canonical panels

| Family | Exact catalog identities | Interpretation |
| --- | --- | --- |
| Delivery outcomes/latency | `inari.outbox.delivery.outcomes`, `inari.outbox.delivery.duration` | Handler outcomes and handler-invocation histogram |
| Durable current state | `inari.outbox.delivery.backlog`, `inari.outbox.delivery.oldest-age`, `inari.outbox.delivery.dead-letters` | Current backlog, oldest undelivered age, and dead-letter state by handler |
| Delivery work/freshness | `inari.outbox.delivery.retries`, `inari.outbox.delivery.last-success-timestamp` | Retry events and last applied successful delivery |
| Listener/replay/retention | `inari.outbox.listener.events`, `inari.outbox.replay.events`, `inari.outbox.retention.events` | Cumulative bounded outcomes, not current backlog |
| DB current state | `inari.db.pool.max-connections`, `inari.db.pool.total-connections`, `inari.db.pool.acquired-connections`, `inari.db.pool.idle-connections`, `inari.db.pool.constructing-connections` | Per-instance pool gauges by finite component |
| DB cumulative work | `inari.db.pool.acquires`, `inari.db.pool.acquire-duration`, `inari.db.pool.empty-acquires`, `inari.db.pool.canceled-acquires` | Monotonic counters, including cumulative seconds |

Canonical panels:

- [query-event-delivery-p95](../metrics-and-slos.md#query-event-delivery-p95)
- [query-outbox-oldest-max](../metrics-and-slos.md#query-outbox-oldest-max)
- [query-outbox-drain-max](../metrics-and-slos.md#query-outbox-drain-max)

## Bounded interpretation

1. **Check collection and handler scope.** Absent server collection is `unknown`. Retain registered `handler` grouping for delivery and durable-state diagnostics; do not let a busy handler hide another handler's delay.
2. **Apply the right gate.** Delivery p95 uses the real-request sample gates. Oldest-age and drain panels are declared measurement-only comparisons; do not invent an availability ratio from a backlog gauge.
3. **Aggregate durable state with `max`.** Backlog, oldest age, dead-letter state, and last-success staleness use maximum semantics by handler as declared. Never sum replica snapshots of the same DB state.
4. **Aggregate event work as counters.** Delivery outcomes, retries, listener, replay, and retention rates sum across intended server pods. Counter increases describe work/outcomes, not current durable backlog.
5. **Check freshness alongside backlog.** A nonzero backlog with fresh successful delivery can indicate sustainable work; an advancing backlog with stale last success can indicate a stopped handler. Neither pattern alone proves post-outage drain or exactly-once side effects.
6. **Distinguish replay from delivery.** Replay events and command output can show requeued work, but normal server workers perform delivery. Requeued is not delivered; verify subsequent freshness/outcomes through the authorized maintenance procedure.
7. **Keep DB gauges per instance/component.** Max, acquired, idle, total, and constructing connections are current last-value gauges. Evaluate saturation per server instance and component before any aggregate so summing cannot hide a hot pod or its reserved LISTEN connections.
8. **Rate DB cumulative counters.** Acquire count, empty/canceled acquires, and cumulative acquire seconds are monotonic. Do not interpret cumulative acquire seconds as a wait-latency histogram or a current gauge.

## Symptom guide

| Observation | Bounded next checks | What not to conclude |
| --- | --- | --- |
| Oldest age rises | Inspect by-handler backlog, delivery outcomes/retries, duration buckets, and last-success freshness | A single age sample is not complete recovery evidence |
| Dead letters rise | Inspect the registered handler and bounded outcome; correlate authorized logs and replay/maintenance evidence | Do not include event IDs, tenant IDs, payloads, or raw errors as labels |
| Replay activity rises | Separate replay selection/requeue outcomes from later delivery outcomes and freshness | Replay success is not delivery or drain success |
| Listener errors rise | Correlate listener result with delivery progress and DB-pool state | Listener events alone do not prove event loss |
| Acquired connections approach max | Inspect the same instance/component, idle/constructing/total state, acquire counters, and reserved listeners | Do not sum all pods before finding a hotspot or claim measured capacity |
| Empty/canceled acquires rise | Inspect cumulative deltas with per-instance pool saturation and authorized DB evidence | Counter rates alone are not a latency percentile or RTO |

The [event and authorization maintenance guide](../event-and-authorization-maintenance.md) owns replay/prune/rebuild procedures and listener budgets. [ADR-0020](../../adr/0020-v1-event-delivery-and-replay.md), the [load report](../../ops/load-test-v1.md), and the [live E2E evidence runbook](../../ops/v1-live-e2e-evidence.md) own event-delivery/recovery gates. Coordinated event recovery remains NOT_RUN/NOT EXECUTED; this runbook does not replay, prune, rebuild, or mutate the database.
