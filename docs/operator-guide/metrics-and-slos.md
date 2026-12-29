# Metrics, SLIs, and SLOs

This is the authoritative human guide for Inari service-metric semantics and external SLI/SLO evaluation. Inari emits bounded measurements and optional integration templates; it does not deploy or operate a collector, Prometheus, Grafana, Alertmanager, storage backend, alert routing, or synthetic probe runner.

!!! warning "Technical states only"

    `healthy`, `degraded`, `critical`, `unknown`, and `insufficient_data` describe measurements only. They are not production-readiness, HA, scale, recovery, revocation, or RTO verdicts. The [high-availability guide](high-availability.md), [load report](../ops/load-test-v1.md), [live E2E evidence runbook](../ops/v1-live-e2e-evidence.md), and [backup and restore runbook](backup-restore.md) remain authoritative for those decisions.

The machine-readable authorities are `inari-api/contract/telemetry/v1/catalog/metrics.yaml` and `slos.yaml`. Services do not download the catalog at runtime. The [service metrics assessment](../ops/metrics-assessment.md) owns the historical baseline and current merged/NOT_RUN evidence register.

## 1. Producer exposure and service identity

### Private exposure matrix

| Producer | Prometheus `service_name` | Metrics exposure | Operational boundary |
| --- | --- | --- | --- |
| Server | `inari-server` | Central-private `:9090/metrics`; optional deployer-configured OTLP | API, server-observed agent control, outbox, authorization, DB, and private runtime observations |
| Kubeproxy | `inari-kubeproxy` | Central-private `:9090/metrics`; optional deployer-configured OTLP | Measurement-only kubectl relay; outside the control-plane availability claim |
| Agent | `inari-agent` | Tenant-local `:8080/metrics` only | No OTLP, remote-write, collector sidecar, or central tenant export |
| Tunnel-agent | `inari-tunnel-agent` | Tenant-local `:8083/metrics` only; health remains `:8082` | Tenant-local relay observations only |
| Extension SDK / ArgoCD reference | `inari-ext-argocd` for the initial registered producer | Extension-local, deployer-configured private `/metrics`; no fixed global port; disabled/no-op by default | W5 implementation is **merged** with final Review/QA/CI evidence; deployment or live monitoring is not implied; no third-party ArgoCD telemetry |

The server and kubeproxy application handlers do not expose `/metrics`. Their separate ClusterIP-only metrics Services and optional ServiceMonitor/NetworkPolicy/PrometheusRule templates do not install CRDs, controllers, or a monitoring backend. ServiceMonitor and NetworkPolicy integrations are opt-in; PrometheusRule is disabled in default/development values, while the existing production example explicitly opts in. None of these settings proves a deployed monitoring stack. Public application, agent, and kubectl routes never reference the private metrics listener. Optional OTLP export is asynchronous and fail-open for application requests; successful application requests do not prove telemetry delivery.

### Resource identity

Every custom series carries only these resource values as Prometheus labels:

| OTel resource attribute | Prometheus label | Source |
| --- | --- | --- |
| `service.name` | `service_name` | Finite producer identity from the matrix above |
| `service.version` | `service_version` | Producer build/version |
| `service.instance.id` | `service_instance_id` | One deployment instance, normally a pod UID |
| `deployment.environment.name` | `deployment_environment_name` | `ci`, `e2e`, `development`, `staging`, or `production` |

Instance identity is not a tenant, cluster, agent, user, request, or arbitrary Kubernetes object label. Standard Go/process/controller-runtime families are reserved diagnostic families, not additional Inari custom metric IDs. Server and kubeproxy standard runtime collectors remain on the private Prometheus scrape rather than becoming custom OTLP runtime contracts.

## 2. Catalog semantics, types, units, and buckets

### Names and observation types

A stable catalog ID, OTel instrument name, and Prometheus name are related but not interchangeable. For example, `http.server.request.duration` is the catalog/OTel ID and `http_server_request_duration_seconds` is the Prometheus histogram family. OTel attribute names become Prometheus labels such as `http.request.method` → `http_request_method`, `http.route` → `http_route`, and `error.type` → `error_type`.

| Semantic type | Interpretation | Aggregation rule |
| --- | --- | --- |
| Counter | Monotonic cumulative events, bytes, or seconds; Prometheus names normally end in `_total` | Use `rate`/`increase` and sum intended counter rates; handle counter resets |
| Gauge | Current state or timestamp | Do not rate. Use the catalog's declared current-state aggregation |
| UpDownCounter | Current in-flight or connected process state | Add/remove observations; it is not a cumulative event total |
| Histogram | Distribution in explicit finite buckets plus `+Inf`, `_sum`, and `_count` | Use `_count` for observation totals and aggregate bucket rates by `le` before quantiles |

A duration histogram's `_count` series is its request/observation total. Do not invent a parallel request counter or use `_sum` as an event count. Never derive a percentile from `_sum / _count`, average pod percentiles, or treat `histogram_quantile(1.0)` as an exact maximum. Exact maximum/per-event gates use the canonical threshold-bucket/`_count` comparisons.

### Units

| Unit | Meaning | Examples |
| --- | --- | --- |
| `s` | Seconds | Request, command, sync, open, and delivery durations; timestamp gauges use seconds since epoch |
| `By` | Bytes | Relayed bytes and capability chunk sizes |
| `1` | Dimensionless count/state | Events, active sessions, queue depth/capacity, and connection counts |

`inari_db_pool_acquire_duration_seconds_total` is cumulative acquire-duration seconds and therefore a counter, not a latency histogram. `inari_db_pool_acquires_total`, `_empty_acquires_total`, and `_canceled_acquires_total` are also monotonic counters. Source-pool resets are converted into new positive deltas rather than negative counter observations.

### Canonical bucket sets

All finite boundaries below come from `metrics.yaml`; every histogram also has `+Inf`, `_sum`, and `_count`.

| Bucket set | Unit | Finite boundaries |
| --- | --- | --- |
| `api_http_seconds_v1` | `s` | 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2, 5, 10 |
| `command_ack_seconds_v1` | `s` | 0.05, 0.1, 0.25, 0.5, 1, 2, 5, 10, 30, 60 |
| `event_delivery_seconds_v1` | `s` | 0.01, 0.05, 0.1, 0.5, 1, 2, 5, 10, 30, 60, 300 |
| `sync_seconds_v1` | `s` | 0.5, 1, 5, 10, 30, 60, 120, 180, 300, 600 |
| `kubeproxy_open_seconds_v1` | `s` | 0.01, 0.05, 0.1, 0.25, 0.5, 1, 2, 5, 10, 30 |
| `agent_session_lifetime_seconds_v1` | `s` | 1, 5, 30, 60, 120, 300, 600, 1800, 3600 |
| `batch_size_v1` | `1` | 1, 2, 5, 10, 25, 64, 128, 256 |
| `capability_chunk_bytes_v1` | `By` | 1024, 4096, 16384, 65536, 262144, 1048576 |

Rebalancing a bucket set requires a canonical contract review; an external dashboard must not create local bucket semantics.

## 3. Bounded labels, privacy, and cardinality

### Label families

All application attributes are finite allowlists. Important families include:

| Family | Bounded dimensions and interpretation |
| --- | --- |
| Server HTTP | `http_request_method`, normalized `http_route`, optional bounded `http_response_status_code`, optional `error_type`, and `result` |
| Registration/stream | `operation`, `result`, and bounded `reason` as declared for each instrument |
| Command | Declared `operation`, `result`, and, for roundtrip only, `stage` |
| Sync/status/capability | `sync_kind`, `scope`, `kind`, `sync`, and `result` as declared by the specific instrument |
| Outbox | Registered `handler`, `outcome`, `result`, and bounded `reason` |
| DB pool | Finite `component`; current gauges and cumulative counters remain distinct |
| Kubeproxy/tunnel | Normalized method/route, `event`, `result`, bounded `reason`/`close_reason`, and `direction` |
| Extension | Registered `extension`, declared `action`, `result`, and normalized `code` |

Canonical HTTP methods are GET, POST, PUT, PATCH, DELETE, OPTIONS, and HEAD. Every other method is `http_request_method="_OTHER"`; raw method names are never emitted. A registered route uses its template, while an unknown/noncanonical route becomes `http_route="other"`. Raw paths, concrete identifiers, and query strings are never labels.

The HTTP result taxonomy is:

- `success`: a good availability event;
- `quality`: an expected authentication, authorization, validation, conflict, not-found, or similar response; it is valid denominator traffic but not a success;
- `saturation`: 429/backpressure, evaluated separately;
- `client_canceled`: client cancellation, evaluated separately rather than silently counted as success or failure;
- `error`: a bad server/internal/deadline/unavailable availability event.

A 405 response is `result="quality"`; because 405 is not in the bounded status list, its numeric status attribute is omitted. The API availability denominator has no method exclusion: `_OTHER` observations with `success`, `quality`, or `error` remain valid denominator events, and a 405 quality observation is not a success.

Unknown extension/action values use the declared `other` fallback. The extension `code` allowlist has no `other` value; do not invent `code="other"`. Merged W5 tests cover this normalization behavior, but those tests are not live deployment evidence.

### Forbidden labels and privacy

Never add organization/tenant/team IDs or slugs, user/subject IDs, cluster/agent IDs, command/request/resource IDs, raw URLs/paths/query strings, payloads, tokens/secrets/authorization context, error messages/details, repository/application/resource names, remote-entry URLs, or unbounded Kubernetes names to a metric or resource attribute.

### Series budgets

Catalog estimates are per pod. Histogram estimates multiply label cardinality by finite buckets plus three for `+Inf`, `_sum`, and `_count`.

| Producer | Custom estimate | Standard-runtime reserve | Total / limit |
| --- | ---: | ---: | --- |
| Server | 2477 | 512 | 2989 / 5000 |
| Kubeproxy | 289 | 256 | 545 / 5000 |
| Agent | 712 | 512 | 1224 / 2000 |
| Tunnel-agent | 110 | 512 | 622 / 2000 |
| Extension SDK / reference | 224 planning estimate per producer | 0 | **No approved hard limit** |

The extension value is a planning estimate, not a measured or worst-case bound. Merged W5 dogfood/dial evidence is recorded in the assessment register; it does not turn this estimate into a production measurement or hard limit.

## 4. Producer, scope, and stage distinctions

### Shared names do not imply shared observations

Registration, stream establishment, command, and sync definitions can have both server and agent producers. Always select the exact `service_name`:

| Signal | Server observation | Tenant-local agent observation |
| --- | --- | --- |
| Registration | Central register/redeem handling and result | Agent-side registration attempt and result |
| Stream establishment | Server handshake establishment through its defined response boundary | Agent connection/handshake establishment |
| Command | Server lifecycle/stage observations and terminal roundtrip | Agent execution/ACK observations |
| Sync | `scope="gateway"` handshake-to-terminal ingestion path | `scope="agent"` end-to-end agent sync/resync |

Central API/agent-control ratios never include tenant-local agent data. Tenant-local consumers may evaluate agent/token/sync measurements independently, but no central dashboard assumes those series exist.

### `service_name`, `scope`, and `stage`

- `service_name` identifies the emitting producer. `scope` is a required bounded attribute of `inari.agent.sync.duration`; it is not a replacement for producer selection.
- Agent-control command SLIs use only `stage="total"` and retain `operation` grouping. `dispatch_wait`, `delivery`, `execution`, and `ack_processing` are diagnostics, not alternative end-to-end totals.
- `inari.agent.command.roundtrip.duration` is the server dispatch-to-terminal-ACK measurement. `inari.agent.command.duration` is producer-specific stage timing and is not a substitute.
- `inari.capability.operation.duration` is SQL/finalize timing, not end-to-end sync. Use `inari.agent.sync.duration` with the intended scope.
- `inari_agent_sessions_active` is a DB-backed global count over valid `agent_sessions` lease/fencing rows. Every server pod reports the same DB state, so aggregate with `max`, never `sum`.
- `inari_agent_sessions_local` is process-local diagnostics only. It never enters global fleet totals or availability ratios.
- Extension `extension`/`action` labels describe the declared invocation; `service_name` identifies the emitting extension producer.

## 5. Objectives and target ownership

The catalog contains 11 objectives. Existing targets and numeric release gates are not redefined here; follow the linked authoritative documents. Canonical threshold buckets/comparisons remain visible in the exact query library.

| Objective ID | Evaluation / adoption | Components and query IDs | Target/evidence authority |
| --- | --- | --- | --- |
| `rest-api-availability` | `real_request_ratio`; approved rolling objective | Requests: `query-api-availability` | [High availability](high-availability.md), [ADR-0022](../adr/0022-production-dependency-baseline.md) |
| `agent-control-availability` | `real_request_ratio`; approved rolling objective | Registration, stream, command, and ingestion evaluated independently: `query-agent-registration-availability`, `query-agent-stream-availability`, `query-agent-command-availability`, `query-agent-ingestion-availability`; global sessions are a separate measurement panel | [High availability](high-availability.md), [ADR-0022](../adr/0022-production-dependency-baseline.md), [ADR-0023](../adr/0023-agent-gateway-ownership-and-ingestion.md) |
| `api-read-latency-load-gate` | `histogram_quantile`; existing load gate, not a new rolling latency SLO | Reads: `query-api-read-p95`, `query-api-read-p99` | [Load report](../ops/load-test-v1.md), [live E2E evidence](../ops/v1-live-e2e-evidence.md) |
| `token-path-load-gate` | `histogram_quantile` plus outcome ratio; existing load gate | Server token path and tenant-local refresh: `query-token-server-p95`, `query-agent-token-refresh-p95`, `query-agent-token-failure-ratio` | [Load report](../ops/load-test-v1.md), [live E2E evidence](../ops/v1-live-e2e-evidence.md) |
| `agent-reconnect-cold-start-gate` | Existing HA/load gate | Reconnect, cold stream, and fleet resync: `query-agent-reconnect-max`, `query-agent-stream-establish-max`, `query-fleet-resync-max` | [Load report](../ops/load-test-v1.md), [live E2E evidence](../ops/v1-live-e2e-evidence.md), [ADR-0023](../adr/0023-agent-gateway-ownership-and-ingestion.md) |
| `command-ack-load-gate` | `histogram_quantile`; existing load gate | Terminal ACK by operation: `query-command-ack-p95`, `query-command-ack-p99` | [Load report](../ops/load-test-v1.md), [live E2E evidence](../ops/v1-live-e2e-evidence.md) |
| `capability-status-sync-gate` | Existing per-event load gate | Agent-observed end-to-end sync: `query-capability-sync-max` | [Load report](../ops/load-test-v1.md), [live E2E evidence](../ops/v1-live-e2e-evidence.md) |
| `event-delivery-gate` | Existing steady/post-outage load gate | Delivery p95 and durable oldest age: `query-event-delivery-p95`, `query-outbox-oldest-max`, `query-outbox-drain-max` | [Load report](../ops/load-test-v1.md), [live E2E evidence](../ops/v1-live-e2e-evidence.md), [ADR-0020](../adr/0020-v1-event-delivery-and-replay.md) |
| `authorization-convergence-gate` | `external_synthetic`; existing evidence gate | Actual denial is authoritative; `query-authz-reconciliation-staleness` is only a proxy | [ADR-0021](../adr/0021-authorization-projection-and-recovery.md), [live E2E evidence](../ops/v1-live-e2e-evidence.md) |
| `backup-recovery-gate` | `external_evidence`; no service SLI or query | Isolated recovery with complete post-restore verification | [Backup and restore](backup-restore.md), [ADR-0022](../adr/0022-production-dependency-baseline.md), [live E2E evidence](../ops/v1-live-e2e-evidence.md) |
| `kubectl-relay-measurement` | `measurement_only`; no numeric availability SLO | `query-kubeproxy-open-p95`, `query-kubeproxy-active`, `query-kubeproxy-heartbeat-rate` | [High availability](high-availability.md), [live E2E evidence](../ops/v1-live-e2e-evidence.md) |

API availability and agent-control availability remain separate. Registration, stream, command, and ingestion also remain separate components: a high-volume operation must never mask a failing low-volume path. Kubectl measurements never enter the API or agent-control ratios.

## 6. Sample gates and technical states

Evaluate collection and sample sufficiency before interpreting any real-request ratio:

1. **Collection absent:** no target/series, failed collection, or validity that cannot be established means `unknown`. It never means healthy.
2. **Short-window gate:** each `5m`, `1h`, `2h`, and `1d` real-request window requires at least **30 valid events in that window**.
3. **Rolling gate:** the `30d` real-request evaluation requires at least **1,000 valid events**.
4. **Below a gate:** report `insufficient_data`. Apply the gate to the same valid denominator population and component grouping as the SLI; alert inactivity below a gate is not evidence of health.
5. **Sufficient samples:** evaluate the technical SLI and external warning/critical policy.

| State | Technical interpretation |
| --- | --- |
| `healthy` | Sufficient valid data and the technical SLI is within its existing target |
| `degraded` | Sufficient valid data and the externally configured warning threshold is crossed |
| `critical` | Sufficient valid data and the externally configured critical threshold is crossed |
| `unknown` | Collection is absent or its validity cannot be established |
| `insufficient_data` | Fewer than 30 valid events in a short window or 1,000 over 30 days |

`measurement_only` and `external_evidence` objectives do not acquire an invented availability target or state. Their evidence remains missing/unknown or NOT_RUN/NOT EXECUTED according to the owning evidence document.

External synthetic journeys are recommended every **60 seconds** for critical paths, but no scheduled runner is deployed by Inari. Synthetic and real-request numerators, denominators, successes, failures, and ratios are always independent. Synthetic success can never make a real-request ratio healthy.

## 7. Canonical query library { #canonical-query-library }

These are the **24 canonical five-minute external-evaluation examples** from `slos.yaml`, not deployed recording or alert rules. Each expression has exactly one human copy here. External evaluators must preserve its metric, producer, selectors, grouping, and aggregation when evaluating another window, then apply the corresponding gates above. Runbooks link to these headings instead of copying formulas.

### API and authentication

#### query-api-availability

**Objective/component:** `rest-api-availability` / requests<br>
**Source/producer:** `real_request_ratio` / server<br>
**Metric ID:** `http.server.request.duration`

```promql
sum(rate(http_server_request_duration_seconds_count{service_name="inari-server",http_route!~"/healthz|/readyz|/metrics",result="success"}[5m])) / sum(rate(http_server_request_duration_seconds_count{service_name="inari-server",http_route!~"/healthz|/readyz|/metrics",result=~"success|quality|error"}[5m]))
```

The valid denominator includes success, quality, and error. Saturation and client cancellation are separate; health, readiness, and metrics routes are excluded.

#### query-api-read-p95

**Objective/component:** `api-read-latency-load-gate` / reads<br>
**Source/producer:** `histogram_quantile` / server<br>
**Metric ID:** `http.server.request.duration`

```promql
histogram_quantile(0.95, sum(rate(http_server_request_duration_seconds_bucket{service_name="inari-server",http_request_method="GET",http_route=~"/api/v1/.*"}[5m])) by (le))
```

#### query-api-read-p99

**Objective/component:** `api-read-latency-load-gate` / reads<br>
**Source/producer:** `histogram_quantile` / server<br>
**Metric ID:** `http.server.request.duration`

```promql
histogram_quantile(0.99, sum(rate(http_server_request_duration_seconds_bucket{service_name="inari-server",http_request_method="GET",http_route=~"/api/v1/.*"}[5m])) by (le))
```

#### query-token-server-p95

**Objective/component:** `token-path-load-gate` / token<br>
**Source/producer:** `histogram_quantile` / server<br>
**Metric ID:** `http.server.request.duration`

```promql
histogram_quantile(0.95, sum(rate(http_server_request_duration_seconds_bucket{service_name="inari-server",http_route=~".*tokens.*"}[5m])) by (le))
```

This server observation does not instrument Keycloak or replace an independent end-to-end token journey.

#### query-agent-token-refresh-p95

**Objective/component:** `token-path-load-gate` / token<br>
**Source/producer:** `histogram_quantile` / tenant-local agent<br>
**Metric ID:** `inari.agent.token.refresh.duration`

```promql
histogram_quantile(0.95, sum(rate(inari_agent_token_refresh_duration_seconds_bucket{service_name="inari-agent"}[5m])) by (le))
```

#### query-agent-token-failure-ratio

**Objective/component:** `token-path-load-gate` / token<br>
**Source/producer:** `real_request_ratio` / tenant-local agent<br>
**Metric ID:** `inari.agent.token.refresh.events`

```promql
sum(rate(inari_agent_token_refresh_events_total{service_name="inari-agent",result="error"}[5m])) / sum(rate(inari_agent_token_refresh_events_total{service_name="inari-agent",result=~"success|error"}[5m]))
```

Tenant-local token queries never enter central real-request availability ratios.

#### query-authz-reconciliation-staleness

**Objective/component:** `authorization-convergence-gate` / denial proxy<br>
**Source/producer:** `measurement_only` / server<br>
**Metric ID:** `inari.authz.reconciliation.last-success-timestamp`

```promql
max(time() - inari_authz_reconciliation_last_success_timestamp_seconds{service_name="inari-server"})
```

Fresh reconciliation does not prove actual cross-pod denial. Use the external authorization-convergence procedure for that verdict.

### Agent registration and stream

#### query-agent-registration-availability

**Objective/component:** `agent-control-availability` / registration<br>
**Source/producer:** `real_request_ratio` / server<br>
**Metric ID:** `inari.agent.registration.events`

```promql
sum(rate(inari_agent_registration_events_total{service_name="inari-server",result="success"}[5m])) / sum(rate(inari_agent_registration_events_total{service_name="inari-server",result=~"success|error"}[5m]))
```

#### query-agent-stream-availability

**Objective/component:** `agent-control-availability` / stream<br>
**Source/producer:** `real_request_ratio` / server<br>
**Metric ID:** `inari.agent.stream.establish.events`

```promql
sum(rate(inari_agent_stream_establish_events_total{service_name="inari-server",result="success"}[5m])) / sum(rate(inari_agent_stream_establish_events_total{service_name="inari-server",result=~"success|error"}[5m]))
```

Registration and stream are independent agent-control components and are never pooled with API traffic or each other.

#### query-agent-reconnect-max

**Objective/component:** `agent-reconnect-cold-start-gate` / reconnect<br>
**Source/producer:** `measurement_only` / tenant-local agent<br>
**Metric ID:** `inari.agent.stream.reconnect.duration`

```promql
sum(rate(inari_agent_stream_reconnect_duration_seconds_bucket{service_name="inari-agent",le="30"}[5m])) / sum(rate(inari_agent_stream_reconnect_duration_seconds_count{service_name="inari-agent"}[5m])) == 1
```

#### query-agent-stream-establish-max

**Objective/component:** `agent-reconnect-cold-start-gate` / stream<br>
**Source/producer:** `measurement_only` / tenant-local agent<br>
**Metric ID:** `inari.agent.stream.establish.duration`

```promql
sum(rate(inari_agent_stream_establish_duration_seconds_bucket{service_name="inari-agent",le="120"}[5m])) / sum(rate(inari_agent_stream_establish_duration_seconds_count{service_name="inari-agent"}[5m])) == 1
```

These threshold-bucket checks are exact per-event gate comparisons, not percentile-of-percentiles calculations.

### Agent command and sync

#### query-agent-command-availability

**Objective/component:** `agent-control-availability` / command<br>
**Source/producer:** `real_request_ratio` / server<br>
**Metric ID:** `inari.agent.command.roundtrip.duration`

```promql
sum(rate(inari_agent_command_roundtrip_duration_seconds_count{service_name="inari-server",stage="total",result="success"}[5m])) by (operation) / sum(rate(inari_agent_command_roundtrip_duration_seconds_count{service_name="inari-server",stage="total",result=~"success|error"}[5m])) by (operation)
```

Apply sample gates per operation. Do not replace `stage="total"` with a diagnostic stage.

#### query-agent-ingestion-availability

**Objective/component:** `agent-control-availability` / ingestion<br>
**Source/producer:** `real_request_ratio` / server<br>
**Metric ID:** `inari.agent.sync.duration`

```promql
sum(rate(inari_agent_sync_duration_seconds_count{service_name="inari-server",scope="gateway",result="success"}[5m])) / sum(rate(inari_agent_sync_duration_seconds_count{service_name="inari-server",scope="gateway",result=~"success|error"}[5m]))
```

#### query-fleet-resync-max

**Objective/component:** `agent-reconnect-cold-start-gate` / fleet-resync<br>
**Source/producer:** `measurement_only` / server<br>
**Metric ID:** `inari.agent.sync.duration`

```promql
sum(rate(inari_agent_sync_duration_seconds_bucket{service_name="inari-server",scope="gateway",le="300"}[5m])) / sum(rate(inari_agent_sync_duration_seconds_count{service_name="inari-server",scope="gateway"}[5m])) == 1
```

#### query-command-ack-p95

**Objective/component:** `command-ack-load-gate` / ACK<br>
**Source/producer:** `histogram_quantile` / server<br>
**Metric ID:** `inari.agent.command.roundtrip.duration`

```promql
histogram_quantile(0.95, sum(rate(inari_agent_command_roundtrip_duration_seconds_bucket{service_name="inari-server",stage="total"}[5m])) by (le, operation))
```

#### query-command-ack-p99

**Objective/component:** `command-ack-load-gate` / ACK<br>
**Source/producer:** `histogram_quantile` / server<br>
**Metric ID:** `inari.agent.command.roundtrip.duration`

```promql
histogram_quantile(0.99, sum(rate(inari_agent_command_roundtrip_duration_seconds_bucket{service_name="inari-server",stage="total"}[5m])) by (le, operation))
```

#### query-capability-sync-max

**Objective/component:** `capability-status-sync-gate` / sync<br>
**Source/producer:** `measurement_only` / tenant-local agent<br>
**Metric ID:** `inari.agent.sync.duration`

```promql
sum(rate(inari_agent_sync_duration_seconds_bucket{service_name="inari-agent",scope="agent",le="120"}[5m])) / sum(rate(inari_agent_sync_duration_seconds_count{service_name="inari-agent",scope="agent"}[5m])) == 1
```

Command and ingestion availability, ACK latency, fleet resync, and per-agent sync remain separate. No high-volume component hides another component's failure.

### Global agent sessions

#### query-global-agent-sessions-max

**Objective/component:** `agent-control-availability` supporting measurement<br>
**Source/producer:** `measurement_only` / server<br>
**Metric ID:** `inari.agent.sessions.active`

```promql
max(inari_agent_sessions_active{service_name="inari-server"})
```

This DB-backed global gauge is never summed across server pods. `inari_agent_sessions_local` is diagnostic-only and intentionally absent from this query.

### Outbox and durable event delivery

#### query-event-delivery-p95

**Objective/component:** `event-delivery-gate` / delivery<br>
**Source/producer:** `histogram_quantile` / server<br>
**Metric ID:** `inari.outbox.delivery.duration`

```promql
histogram_quantile(0.95, sum(rate(inari_outbox_delivery_duration_seconds_bucket{service_name="inari-server"}[5m])) by (le, handler))
```

#### query-outbox-oldest-max

**Objective/component:** `event-delivery-gate` / delivery<br>
**Source/producer:** `measurement_only` / server<br>
**Metric ID:** `inari.outbox.delivery.oldest-age`

```promql
max(inari_outbox_delivery_oldest_age_seconds{service_name="inari-server"}) by (handler)
```

#### query-outbox-drain-max

**Objective/component:** `event-delivery-gate` / delivery<br>
**Source/producer:** `measurement_only` / server<br>
**Metric ID:** `inari.outbox.delivery.oldest-age`

```promql
max(inari_outbox_delivery_oldest_age_seconds{service_name="inari-server"}) by (handler) > 300
```

Durable backlog, oldest age, dead letters, and last-success staleness use `max` by handler as declared. Counter outcomes/retries/listener/replay rates sum. A backlog snapshot alone is not recovery or drain evidence.

### Kubeproxy and kubectl

#### query-kubeproxy-open-p95

**Objective/component:** `kubectl-relay-measurement` / relay<br>
**Source/producer:** `histogram_quantile` / kubeproxy<br>
**Metric ID:** `inari.kubeproxy.connection.open.duration`

```promql
histogram_quantile(0.95, sum(rate(inari_kubeproxy_connection_open_duration_seconds_bucket{service_name="inari-kubeproxy"}[5m])) by (le))
```

#### query-kubeproxy-active

**Objective/component:** `kubectl-relay-measurement` / relay<br>
**Source/producer:** `measurement_only` / kubeproxy<br>
**Metric ID:** `inari.kubeproxy.connections.active`

```promql
max(inari_kubeproxy_connections_active{service_name="inari-kubeproxy"})
```

#### query-kubeproxy-heartbeat-rate

**Objective/component:** `kubectl-relay-measurement` / relay<br>
**Source/producer:** `measurement_only` / kubeproxy<br>
**Metric ID:** `inari.kubeproxy.tunnel.heartbeat.failures`

```promql
sum(rate(inari_kubeproxy_tunnel_heartbeat_failures_total{service_name="inari-kubeproxy"}[5m]))
```

These panels are measurement-only. They do not create a kubectl availability SLO or place kubeproxy inside the control-plane availability claim.

## 8. External evaluation and dashboard defaults

Every item in this section is a **recommendation for an independently operated monitoring consumer, not a deployed Inari asset**.

| Area | Recommended external default |
| --- | --- |
| Retention | 30 days full resolution and 13 months downsampled |
| Critical scrape/evaluation | 15–30 seconds |
| Expensive capacity rules | 1 minute |
| Fast burn | 14.4× over 5m + 1h, with both windows and applicable sample gates satisfied |
| Slow burn | 3× over 2h + 1d, with both windows and applicable sample gates satisfied |
| Shadow evaluation | At least 14 days and one representative load cycle before paging |
| Independent synthetics | Critical journeys every 60 seconds; never mixed with real-request ratios |

Suggested dashboard groups are API/auth, agent registration/stream, command/sync, global sessions, outbox/DB, kubeproxy/kubectl, extensions, and service export health. Show technical states and sample/collection status explicitly. Do not show production-readiness badges.

Alert destinations, ticket/page policy, on-call ownership, rule deployment, and response escalation belong to the external monitoring owner. The optional chart PrometheusRule templates are integration examples, not a deployed Alertmanager or routing contract.

## 9. Extension RED examples and implementation status

!!! note "W5 implementation merged"

    The two extension instruments are canonical catalog contracts with merged SDK/reference implementations. At the 2026-12-29 evidence refresh, PRs #66 and #153 had verified merge SHAs and final Review/QA/CI evidence. These examples remain external diagnostics, not proof of deployment, collection, or live health. See the [assessment register](../ops/metrics-assessment.md#14-current-merged-implementation-and-execution-evidence) for exact evidence and residual limits.

| Catalog ID | Prometheus name | Type/unit/buckets | Bounded labels |
| --- | --- | --- | --- |
| `inari.extension.invocation.duration` | `inari_extension_invocation_duration_seconds` | Histogram / `s` / `command_ack_seconds_v1` | `extension`, `action`, `result`, `code` |
| `inari.extension.invocations` | `inari_extension_invocations_total` | Counter / `1` | `extension`, `action`, `result`, `code` |

The declared extension is `inari-ext-argocd` or `other`; actions are `argocd.sync`, `argocd.refresh`, `argocd.rollback`, `argocd.resource-action`, or `other`. Result is `success` or `error`. Code is `success`, `invalid_argument`, `unauthenticated`, `permission_denied`, `not_found`, `failed_precondition`, `internal`, or `unavailable`. Success requires `result="success",code="success"`; errors use the finite error-code set.

There is no extension SLO or canonical query ID in `slos.yaml`. The following are **external diagnostic examples only**, with no availability target or production verdict.

**Invocation throughput:**

```promql
sum(rate(inari_extension_invocations_total{service_name="inari-ext-argocd"}[5m])) by (extension, action)
```

**Invocation error ratio:**

```promql
sum(rate(inari_extension_invocations_total{service_name="inari-ext-argocd",result="error"}[5m])) by (extension, action) / sum(rate(inari_extension_invocations_total{service_name="inari-ext-argocd",result=~"success|error"}[5m])) by (extension, action)
```

**Invocation p95:**

```promql
histogram_quantile(0.95, sum(rate(inari_extension_invocation_duration_seconds_bucket{service_name="inari-ext-argocd"}[5m])) by (le, extension, action))
```

No fixed extension port, third-party ArgoCD telemetry, or no-op-enabled health claim is introduced. Absent series mean unknown/not enabled until the extension's configuration and collection are established.

## 10. Export health, browser guidance, and separate processes

### Collection and export health

Use the external consumer's own target, scrape, receiver, and exporter telemetry to distinguish collection failure from no traffic. Do not invent an Inari export-health metric ID.

| Observation | Interpretation |
| --- | --- |
| Server/kubeproxy private target absent or scrape failing | `unknown`; inspect external scrape configuration and private Service/NetworkPolicy selection |
| Optional OTLP receiver/exporter failing | Application requests can remain successful because export is fail-open; telemetry delivery is still unproven |
| Agent/tunnel series absent centrally | Expected boundary, not a healthy central scrape; use an authorized tenant-local consumer |
| Agent/tunnel target absent in its tenant-local consumer | `unknown` for that observation point |
| Extension listener disabled or target absent | Not enabled or `unknown`; never healthy by default |
| No real requests but collection works | `insufficient_data` for gated real-request SLIs, not failure or health |

### Browser and RUM

RUM remains **disabled**: no browser endpoint, RUM schema, Web-Vitals ingestion, UI telemetry work, or direct browser-to-collector path is included. An external owner may independently run synthetic browser journeys every 60 seconds, such as login, a representative read, or extension load. Those probes are not deployed by Inari and never contribute to real-request ratios.

### DORA and interpretation runbooks

[DORA delivery metrics](../ops/dora-metrics.md) are a separate monthly delivery-process measurement. They are not runtime health, service SLIs, or inputs to the real-request gates.

Use the focused interpretation runbooks:

- [API and authentication](runbooks/api-and-auth.md)
- [Agent registration and stream](runbooks/agent-registration-and-stream.md)
- [Agent command and sync](runbooks/agent-command-and-sync.md)
- [Agent sessions](runbooks/agent-sessions.md)
- [Outbox and database](runbooks/outbox-and-database.md)
- [Kubeproxy and kubectl recovery](runbooks/kubeproxy-kubectl-recovery.md)
- [Extensions and export health](runbooks/extensions-and-export-health.md)

Every runbook starts with collection, producer/scope, applicable sample gates, bounded dimensions, and evidence ownership. None grants a live/production verdict or replaces alert routing and on-call procedures owned externally.
