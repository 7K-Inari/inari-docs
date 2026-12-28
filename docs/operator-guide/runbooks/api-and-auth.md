# API and authentication

## Scope and observation points

Use this runbook for server HTTP RED, token observations, cache/OpenFGA checks, and authorization rebuild/reconciliation signals.

- Server series use `service_name="inari-server"` on the central-private `:9090/metrics` listener.
- Agent token-refresh series use `service_name="inari-agent"` on tenant-local `:8080/metrics`; they never enter central API availability.
- Keycloak and OpenFGA are not instrumented as third-party dependencies by this catalog. Inari's `inari.fga.*` measurements describe the server's checks, not the dependency's own health.

## Signals and canonical panels

| Signal | Exact catalog / Prometheus identity | Interpretation |
| --- | --- | --- |
| HTTP duration | `http.server.request.duration` / `http_server_request_duration_seconds` | Bounded request histogram; `_count` is the request total |
| Active HTTP | `http.server.active-requests` / `http_server_active_requests` | Current in-flight requests by method/route |
| Cache | `inari.cache.operations`, `inari.cache.invalidations` | Cache outcomes and invalidation events by finite labels |
| FGA checks | `inari.fga.check`, `inari.fga.check.duration` | Server-observed allow/deny/error, cache origin, and check latency |
| Authorization rebuild | `inari.authz.rebuild.operations`, `inari.authz.rebuild.duration`, `inari.authz.rebuild.last-success-timestamp` | Projection rebuild outcomes/duration/freshness |
| Authorization reconciliation | `inari.authz.reconciliation.operations`, `inari.authz.reconciliation.duration`, `inari.authz.reconciliation.last-success-timestamp` | Incremental sync outcomes and freshness proxy |
| Agent token refresh | `inari.agent.token.refresh.duration`, `inari.agent.token.refresh.events` | Tenant-local refresh latency and outcomes |

Canonical panels:

- [query-api-availability](../metrics-and-slos.md#query-api-availability)
- [query-api-read-p95](../metrics-and-slos.md#query-api-read-p95) and [query-api-read-p99](../metrics-and-slos.md#query-api-read-p99)
- [query-token-server-p95](../metrics-and-slos.md#query-token-server-p95)
- [query-agent-token-refresh-p95](../metrics-and-slos.md#query-agent-token-refresh-p95) and [query-agent-token-failure-ratio](../metrics-and-slos.md#query-agent-token-failure-ratio)
- [query-authz-reconciliation-staleness](../metrics-and-slos.md#query-authz-reconciliation-staleness)

## Bounded interpretation

1. **Establish collection and state.** Confirm the private server target before interpreting a ratio. Apply the 30-event short-window and 1,000-event 30-day gates to the valid API denominator; collection absence is `unknown` and low volume is `insufficient_data`.
2. **Classify the result before diagnosing.** `success` is good; `quality` is valid traffic but not success; `error` is bad availability; 429/`saturation` and `client_canceled` remain separate. Expected 401/403/404/409/validation responses are not automatically server availability failures, while server 5xx responses are errors.
3. **Inspect only normalized dimensions.** Use `http_route`, `http_request_method`, bounded status, `error_type`, and `result`. `_OTHER` methods remain in valid API denominator results; unknown routes collapse to `other`. Do not inspect or add concrete organization/resource paths as labels.
4. **Use the histogram correctly.** Request totals come from `_count`; read latency comes from summed bucket rates by `le`. Do not average pod percentiles or infer an exact maximum from a quantile.
5. **Separate the token legs.** Compare server token latency with authorized tenant-local refresh latency/outcomes where available. An independent external login/token journey can observe the complete edge/Keycloak path; its results never join real-request ratios.
6. **Treat authorization freshness as a proxy.** `query-authz-reconciliation-staleness` uses maximum age. Inspect reconciliation `sync`/`result` and rebuild freshness to distinguish a stalled sync from a failing rebuild, but fresh reconciliation does not prove cross-pod actual denial.
7. **Escalate without declaring recovery.** Actual revocation/denial convergence belongs to [ADR-0021](../../adr/0021-authorization-projection-and-recovery.md) and the [live E2E evidence runbook](../../ops/v1-live-e2e-evidence.md), whose coordinated verdict remains NOT EXECUTED.

## Symptom guide

| Observation | Bounded next checks | What not to conclude |
| --- | --- | --- |
| API ratio degrades with sufficient samples | Inspect normalized route/method, `error_type`, 5xx results, and active requests; correlate with server logs through authorized operational tooling | Do not blame a tenant/user through metric labels or claim a production verdict |
| Quality responses rise | Inspect the bounded route/status mix and expected auth/validation behavior separately from availability | Quality is neither success nor server error |
| Saturation rises | Inspect 429 and active requests independently of the availability ratio | Do not silently count saturation as success or failure |
| Token path degrades | Compare server and tenant-local observations, then use the external token journey owner for the full path | Server latency alone is not complete Keycloak evidence |
| Authorization timestamp is stale | Inspect reconciliation outcomes and bounded `sync`; compare rebuild freshness | Staleness alone does not measure actual denial convergence |

The [high-availability guide](../high-availability.md) and [event and authorization maintenance guide](../event-and-authorization-maintenance.md) own their operational procedures. This runbook does not prescribe a rebuild, restart, revocation, or dependency mutation.
