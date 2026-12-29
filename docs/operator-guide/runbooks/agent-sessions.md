# Agent sessions

## Scope

Use this runbook to distinguish cluster-wide DB session state from process-local ownership diagnostics and to interpret renewal/listener/fencing signals. All series here are central server observations with `service_name="inari-server"`.

| Signal | Exact catalog / Prometheus identity | Interpretation |
| --- | --- | --- |
| Global active sessions | `inari.agent.sessions.active` / `inari_agent_sessions_active` | DB-backed count of valid `agent_sessions` lease/fencing rows; aggregate with `max` |
| Local sessions | `inari.agent.sessions.local` / `inari_agent_sessions_local` | Exact process-local registry length; diagnostic only |
| Session lifecycle | `inari.agent.session.events` | Bounded operation/result events |
| Renewal operations | `inari.agent.session.renewal.operations` | Set-based renewal operation success/error |
| Renewal sessions | `inari.agent.session.renewal.sessions` | Renewed/lost session outcomes |
| Renewal duration | `inari.agent.session.renewal.duration` | Renewal operation histogram |
| Agent listener | `inari.agent.listener.events` | Connected/error/invalid session/command listener events |
| Ownership convergence | `inari.agent.session.ownership.convergence.duration` | Server-observed fencing convergence by result |

The only canonical panel is [query-global-agent-sessions-max](../metrics-and-slos.md#query-global-agent-sessions-max). No canonical availability ratio or numeric ownership-convergence query is invented here.

## Bounded interpretation

1. **Check private collection first.** Missing global series means `unknown`, not zero sessions. A zero-valued valid gauge and an absent target are different states.
2. **Use `max` for global state.** Every server replica reports the same DB lease/fencing state. Never sum global values across pods, and never use the local gauge as a replacement.
3. **Keep local values per instance.** `inari_agent_sessions_local` explains which process currently owns streams. It can differ between replicas during normal ownership transitions; summing local values does not produce an authoritative fleet gauge.
4. **Investigate persistent disagreement.** If global and local observations disagree persistently, inspect bounded session events, renewal operations/results, listener events, and authorized per-pod logs. Do not emit session, tenant, cluster, owner, or fencing-generation IDs as labels.
5. **Separate renewal failure modes.** Renewal operation errors describe the set-based operation; renewed/lost session outcomes describe affected sessions. Correlate both with listener errors and global state rather than treating one counter as an availability SLI.
6. **Interpret ownership convergence as a histogram.** Aggregate buckets by `le` if an external diagnostic quantile is needed. Do not average pod percentiles or invent a numeric lease bound; the live manifest must record the actual TTL/renewal/jitter configuration and the evidence document owns its gate.
7. **Do not derive HA from a gauge.** A plausible global session count does not prove fencing correctness, reconnect latency, zero failed requests, or recovery. Use the authorized HA procedure for those claims.

## Symptom guide

| Observation | Bounded next checks | Evidence boundary |
| --- | --- | --- |
| Global gauge absent | Check external scrape/target health and private server exposure | Absence is `unknown`, not zero or healthy |
| Global value is unexpected | Compare the authorized DB evidence source and per-pod global values with `max`; inspect renewal/listener outcomes | Do not sum replicas or infer ownership from global state alone |
| One local value is high or another is zero | Inspect local ownership diagnostics, session events, and per-instance logs | Local is diagnostic only, not a fleet total |
| Lost sessions or renewal errors rise | Correlate renewal operations, session outcomes, listener events, and ownership convergence | Counters alone do not prove HA failure or recovery |
| Ownership convergence observations appear | Inspect result and histogram buckets with the recorded lease configuration | No convergence RTO/HA verdict without the authorized live run |

The [high-availability guide](../high-availability.md), [ADR-0023](../../adr/0023-agent-gateway-ownership-and-ingestion.md), and [live E2E evidence runbook](../../ops/v1-live-e2e-evidence.md) own fencing, disruption, reconnect, and rolling-version evidence. Coordinated live HA remains NOT EXECUTED. This runbook does not restart pods, drain nodes, alter leases, or initiate a fault drill.
