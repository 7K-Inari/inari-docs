# Agent registration and stream

## Scope and observation points

Registration and stream instruments have shared catalog names but independent server and tenant-local agent observations.

- Use `service_name="inari-server"` for central registration and stream-establishment agent-control SLIs.
- Use `service_name="inari-agent"` only through an authorized tenant-local consumer on `:8080/metrics`.
- Never pool server and agent series, and never expect agent series in a central dashboard. Agent telemetry has no central export path.

## Signals and canonical panels

| Signal | Exact catalog identity | Interpretation |
| --- | --- | --- |
| Registration | `inari.agent.registration.duration`, `inari.agent.registration.events` | Register/redeem duration and one outcome per attempt at each observing producer |
| Stream establishment | `inari.agent.stream.establish.duration`, `inari.agent.stream.establish.events` | Establishment duration/outcomes; later lifetime and sync are separate |
| Stream lifecycle | `inari.agent.stream.sessions`, `inari.agent.stream.session.duration` | Tenant-local session events and lifetime |
| Current connectivity | `inari.agent.stream.connected` | Tenant-local current state, not cumulative connections |
| Reconnect | `inari.agent.stream.reconnect.duration`, `inari.agent.stream.reconnect.events` | Reconnect latency/outcomes by bounded reason |
| Token refresh | `inari.agent.token.refresh.duration`, `inari.agent.token.refresh.events` | Tenant-local token path during stream operation |
| Send/events queues | `inari.agent.stream.send-queue-depth`, `inari.agent.stream.events-queue-depth` | Current queue depth |
| Queue capacity/backpressure | `inari.agent.stream.queue.capacity`, `inari.agent.stream.queue.blocked.duration` | Capacity by queue and blocked-episode histogram |

Canonical panels:

- [query-agent-registration-availability](../metrics-and-slos.md#query-agent-registration-availability)
- [query-agent-stream-availability](../metrics-and-slos.md#query-agent-stream-availability)
- [query-agent-reconnect-max](../metrics-and-slos.md#query-agent-reconnect-max)
- [query-agent-stream-establish-max](../metrics-and-slos.md#query-agent-stream-establish-max)
- [query-agent-token-refresh-p95](../metrics-and-slos.md#query-agent-token-refresh-p95) and [query-agent-token-failure-ratio](../metrics-and-slos.md#query-agent-token-failure-ratio)

## Bounded interpretation

1. **Select the observation point.** A server registration/stream failure can differ from what the tenant-local agent observes. Confirm `service_name` and collection health before comparing them.
2. **Apply component-specific sample gates.** Registration and stream availability each require at least 30 valid events in every short burn window and 1,000 over 30 days. Do not pool their denominators to escape `insufficient_data` for a low-volume component.
3. **Inspect finite reasons.** Registration uses bounded `operation`, `result`, and `reason`; establishment/reconnect use `result` and `reason`. Distinguish authentication/permission, deadline/unavailable, token rotation, receive/send, handshake, and shutdown categories without emitting raw errors or cluster IDs.
4. **Keep lifecycle phases separate.** Establishment ends at its defined handshake boundary; it is not stream lifetime, reconnect duration, or terminal-chunk sync. Current `connected` state cannot be reconstructed by summing cumulative session events after a restart.
5. **Interpret queues by type.** Queue depth and capacity are current last-value gauges. Blocked duration is a histogram of episodes by `queue` and completion `result`; it is not the current queue depth. Compare depth with capacity and inspect blocked episodes before diagnosing saturation.
6. **Use exact threshold semantics.** Reconnect and cold-stream gates use the canonical threshold-bucket/`_count` comparisons, not `histogram_quantile(1.0)` or averaged pod maxima.
7. **Correlate command/sync separately.** A connected stream does not prove command ACK or ingestion health; use the [command and sync runbook](agent-command-and-sync.md).

## Symptom guide

| Observation | Bounded next checks | Evidence boundary |
| --- | --- | --- |
| Registration errors | Compare server/agent bounded operation and reason; check collection at both authorized observation points | Do not centralize tenant telemetry or expose token/cluster identity |
| Stream establishment fails or is slow | Compare establishment events and duration, then inspect reconnect/token reasons | Establishment alone does not prove later sync or command health |
| Repeating reconnects | Inspect bounded reconnect reason, token-refresh outcomes, and current connectivity | A reconnect threshold panel is not live HA evidence |
| Queue depth approaches capacity | Compare each queue independently and inspect blocked-duration results | Do not sum send/events queues into a fake global capacity |
| No central agent series | Confirm that this is the expected tenant-local boundary | Absence centrally is not a healthy scrape or a failed agent by itself |

Planned rotation, cold start, and fleet behavior remain subject to the [load report](../../ops/load-test-v1.md), [live E2E evidence runbook](../../ops/v1-live-e2e-evidence.md), and [ADR-0023](../../adr/0023-agent-gateway-ownership-and-ingestion.md). Their live rows remain NOT_RUN/NOT EXECUTED until the authorized run supplies evidence; this runbook does not initiate rotation, restart, load, or disruption.
