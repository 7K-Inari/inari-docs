# Metrics interpretation runbooks

These runbooks help SREs interpret Inari measurements and choose bounded diagnostic steps. They do not deploy alerts, assign on-call destinations, replace incident command, or grant production/HA/DR/revocation verdicts.

Use [Metrics, SLIs, and SLOs](../metrics-and-slos.md) for producer semantics, technical states, external-only defaults, and the single canonical 24-query library. Use the [merged/evidence register](../../ops/metrics-assessment.md#14-current-merged-implementation-and-execution-evidence) before describing any implementation or execution status.

## Common diagnostic sequence

1. **Check collection.** Missing or invalid collection is `unknown`, never healthy. Confirm that the observation point is expected to receive the producer's telemetry.
2. **Confirm identity and scope.** Select the exact `service_name`; also apply `scope`, `stage`, operation, or handler when the canonical query requires it.
3. **Check sample sufficiency.** Gated real-request short windows need at least 30 valid events each; the 30-day evaluation needs at least 1,000. Below the applicable gate, use `insufficient_data`.
4. **Use canonical aggregation.** Histogram `_count` supplies totals; quantiles aggregate bucket rates by `le`. Global DB sessions and declared staleness/backlog state use `max`; local sessions are diagnostic only.
5. **Inspect bounded dimensions only.** Never add identities, raw URLs, payloads, tokens, error messages, or unbounded Kubernetes names as labels.
6. **Correlate without pooling.** Server, tenant-local agent/tunnel, kubeproxy, and extension observations can explain different legs of a journey, but their ratios remain independent.
7. **Escalate to evidence owners.** Use the linked HA/load/live-E2E/backup documents for their owned procedures and verdicts. A healthy panel or merged PR is not live evidence.

## Runbooks

- [API and authentication](api-and-auth.md) — API RED, token paths, cache/FGA, and authorization freshness versus actual denial.
- [Agent registration and stream](agent-registration-and-stream.md) — registration, establishment, reconnect, token rotation, connectivity, and queues.
- [Agent command and sync](agent-command-and-sync.md) — command roundtrip/ACK, ingestion, sync/resync, and capability/status.
- [Agent sessions](agent-sessions.md) — global DB-backed sessions, local diagnostics, renewal, listeners, and ownership convergence.
- [Outbox and database](outbox-and-database.md) — delivery freshness/backlog, replay/retention signals, and DB-pool saturation.
- [Kubeproxy and kubectl recovery](kubeproxy-kubectl-recovery.md) — measurement-only kubectl and honest recovery evidence.
- [Extensions and export health](extensions-and-export-health.md) — extension RED status and central/tenant/extension-local collection boundaries.

External monitoring owners retain scrape/receive, storage, evaluation, dashboard, alert delivery, and optional synthetic-probe responsibility. No scheduled synthetic runner is deployed by these documents.
