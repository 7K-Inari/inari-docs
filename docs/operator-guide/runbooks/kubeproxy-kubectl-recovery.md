# Kubeproxy and kubectl recovery

## Scope and observation points

Kubectl relay is **measurement_only**. It has no numeric availability SLO and is outside the REST/API and agent-control availability claim. Kubeproxy remains a single-replica data plane whose interruption and self-healing are measured separately.

- Central kubeproxy observations use `service_name="inari-kubeproxy"` on private `:9090/metrics`.
- Tenant-local tunnel observations use `service_name="inari-tunnel-agent"` on `:8083/metrics`; health remains `:8082`.
- The two observation points explain different relay legs. Tunnel observations are never centrally exported, and the two observation points are never pooled into an availability ratio.

## Signals and canonical panels

| Producer | Exact catalog identity | Interpretation |
| --- | --- | --- |
| Kubeproxy | `inari.kubeproxy.request.duration` | Terminal request-duration histogram with normalized method/route and result/error type |
| Kubeproxy | `inari.kubeproxy.connection.events` | Open/close/byte-cap/no-tunnel lifecycle events |
| Kubeproxy | `inari.kubeproxy.connections.active` | Current active kubectl connections, independent of events |
| Kubeproxy | `inari.kubeproxy.connection.open.duration` | Connection-open duration by result/reason |
| Kubeproxy | `inari.kubeproxy.relayed.bytes` | Cumulative successfully observed relay bytes by direction |
| Kubeproxy | `inari.kubeproxy.tunnel.sessions.active` | Current tunnel sessions, independent of register/unregister events |
| Kubeproxy | `inari.kubeproxy.tunnel.session.events` | Tunnel session lifecycle events |
| Kubeproxy | `inari.kubeproxy.tunnel.heartbeat.failures` | Heartbeat failure counter by bounded reason |
| Tunnel-agent | `inari.tunnel.sessions.active`, `inari.tunnel.connections.active` | Tenant-local current session/connection state |
| Tunnel-agent | `inari.tunnel.connection.open.duration`, `inari.tunnel.connection.duration` | Tenant-local open latency and connection lifetime |
| Tunnel-agent | `inari.tunnel.relayed.bytes` | Tenant-local cumulative relay bytes by direction |
| Tunnel-agent | `inari.tunnel.connection.events` | Tenant-local open/close/error lifecycle events |

Canonical panels:

- [query-kubeproxy-open-p95](../metrics-and-slos.md#query-kubeproxy-open-p95)
- [query-kubeproxy-active](../metrics-and-slos.md#query-kubeproxy-active)
- [query-kubeproxy-heartbeat-rate](../metrics-and-slos.md#query-kubeproxy-heartbeat-rate)

## Bounded interpretation

1. **Check collection at the correct boundary.** Missing kubeproxy collection makes its measurements `unknown`; missing central tunnel-agent series is expected because tunnel telemetry is tenant-local. Neither condition is healthy by default.
2. **Do not create an availability SLO.** Request/open success, p95 latency, active connections, bytes, heartbeat failures, and recovery RTO remain separate measurements. They never enter API or agent-control ratios.
3. **Interpret terminal request outcomes.** A successful open followed by max-lifetime, shutdown, receive/send reset, byte-cap, or another bounded terminal error must not be recorded as a successful terminal request. Original request cancellation/deadline retains precedence. This is part of the final W4 remediation semantics.
4. **Keep current state separate from events.** Active connections/sessions are gauges and can return to zero; lifecycle counters are cumulative and cannot reconstruct current state after restart. The canonical active panel uses `max` for the single-replica kubeproxy measurement.
5. **Inspect normalized routes and reasons.** Kubectl routes collapse to registered templates or `other`; nonstandard methods become `_OTHER`. Use bounded event/result/reason/error type and never a raw kubectl path, cluster ID, session ID, or resource name.
6. **Interpret bytes and heartbeats by type.** Relayed bytes are monotonic by `upstream`/`downstream`; heartbeat failures are monotonic by bounded reason. Neither is a current connection gauge or a recovery timestamp.
7. **Require real recovery evidence.** An `EXECUTED` recovery record needs coherent disruption and restoration timestamps and a finite nonnegative derived RTO. Missing/reversed timestamps or an arbitrary zero are invalid; scrape-only evidence leaves recovery **NOT_RUN**.
8. **Escalate to the scoped drill owner.** Only the authorized live procedure can measure actual interruption/RTO while checking that API and agent control remain healthy. Do not turn offline integration, mock scrape, or merged code into live recovery proof.

## Symptom guide

| Observation | Bounded next checks | Evidence boundary |
| --- | --- | --- |
| Open latency degrades | Inspect open result/reason and request terminal result/error type; compare authorized tenant-local open observations | p95 is not a numeric kubectl availability SLO |
| Active connections fall or stick | Compare current gauge with lifecycle events and tunnel sessions without deriving state from counters | Gauge behavior alone does not prove self-healing |
| Heartbeat failures rise | Inspect timeout/write-failed/session-closed reason and tunnel session events | Heartbeat rate alone is not an RTO |
| Terminal errors follow an open | Inspect max-lifetime/shutdown/reset/byte-cap reasons and original cancellation/deadline context | Do not count the whole request as successful merely because open succeeded |
| Relay bytes diverge by direction | Compare kubeproxy and authorized tenant-local cumulative deltas by direction | Byte totals alone do not prove request success or recovery |
| Recovery evidence has no valid timestamps | Mark recovery NOT_RUN and refer it to the live evidence owner | Never insert zero RTO or infer restoration from a scrape |

The [high-availability guide](../high-availability.md) defines kubeproxy's exclusion and single-replica posture. The [live E2E evidence runbook](../../ops/v1-live-e2e-evidence.md) owns the scoped interruption drill and sanitized evidence. W4 live tunnel execution, HA/restart/RTO drills, external backend queries, and production/HA/DR validation remain **NOT_RUN** in the [merged/evidence register](../../ops/metrics-assessment.md#14-current-merged-implementation-and-execution-evidence). This runbook does not kill, restart, reschedule, or probe a kubeproxy.
