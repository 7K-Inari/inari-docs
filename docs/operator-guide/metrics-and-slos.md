# Server metrics and SLIs

This guide defines how an **external monitoring consumer** uses the Phase 1 server measurements. Inari emits measurements and optional integration templates; it does not deploy or operate a collector, Prometheus, Grafana, Alertmanager, storage backend, or synthetic probe runner.

!!! warning "Technical SLI states only"

    Healthy, Degraded, Critical, Unknown, and Insufficient Data describe measurements only. They are not production-readiness, HA, scale, or recovery verdicts. Existing [high-availability](high-availability.md), [load-test](../ops/load-test-v1.md), and [live E2E evidence](../ops/v1-live-e2e-evidence.md) documents remain authoritative for those decisions.

The canonical metric/SLO definitions and complete consumer register are in the [service metrics assessment](../ops/metrics-assessment.md). Services do not download that catalog at runtime.

## 1. Private exposure and service identity

| Setting | Phase 1 behavior |
| --- | --- |
| Application listener | Default `:8080`; no application `/metrics` route |
| Metrics listener | Default `:9090`; serves only `GET /metrics` |
| Kubernetes Service | Separate ClusterIP-only `<release>-metrics` Service with named `metrics` port |
| Public HTTPRoutes | Application and agent catch-all routes never reference the metrics Service or port |
| ServiceMonitor | Disabled by default; selects only the metrics Service |
| NetworkPolicy | Disabled by default; requires explicit monitoring namespace and pod selectors and preserves application-port ingress |
| OTLP | Disabled until a deployer supplies an OTLP endpoint; export is asynchronous and does not block application requests |
| PrometheusRule | Disabled in default/development values; the existing production example explicitly opts in |

The chart never installs the ServiceMonitor/PrometheusRule CRDs or a monitoring controller. An external operator owns those dependencies, scrape/receive configuration, retention, rules, and alert delivery.

Every custom series carries these resource values as Prometheus labels:

| OTel resource attribute | Prometheus label | Source |
| --- | --- | --- |
| `service.name` | `service_name` | `inari-server` |
| `service.version` | `service_version` | Server build/version |
| `service.instance.id` | `service_instance_id` | One deployment instance per pod, normally pod UID |
| `deployment.environment.name` | `deployment_environment_name` | `ci`, `e2e`, `development`, `staging`, or `production` |

Tenant, organization, cluster, agent, user, request, and Kubernetes object identities are not metric labels.

## 2. Phase 1 producer semantics

| Signal | Meaning |
| --- | --- |
| `http_server_request_duration_seconds` | HTTP duration histogram with bounded method, normalized route, status, result, and error type. Its `_count` series is the request total; no separate request counter exists. |
| `http_server_active_requests` | Current in-flight requests using UpDownCounter semantics. It increases before handler execution and decreases on every completion path. |
| `inari_agent_registration_duration_seconds` and `inari_agent_registration_events_total` | Server-observed register/redeem duration and one outcome per attempt. |
| `inari_agent_stream_establish_duration_seconds` and `inari_agent_stream_establish_events_total` | Server-observed stream establishment through successful handshake-response send. Later stream lifetime and terminal-chunk sync are separate measurements. |
| `inari_db_pool_acquires_total`, `inari_db_pool_empty_acquires_total`, `inari_db_pool_canceled_acquires_total` | Monotonic cumulative DB-pool event counters. |
| `inari_db_pool_acquire_duration_seconds_total` | Monotonic cumulative acquire-duration seconds counter. |

The registration and stream names are intentionally shared catalog definitions with tenant-local agent producers. Central server queries **must** select `service_name="inari-server"`; never pool them with `service_name="inari-agent"`.

### Bounded method, route, and result normalization

- Canonical HTTP methods remain unchanged. Every nonstandard or unregistered method is measured as `http_request_method="_OTHER"` in both HTTP instruments. The raw method and `http.request.method_original` are never emitted.
- A safely matched route uses its registered template, such as `/api/v1/tenants/{org}`. Unknown paths and noncanonical wildcard routes become `http_route="other"`. Concrete organization/resource values and raw URLs or query strings are never emitted.
- A 405 response is `result="quality"`. Because 405 is not in the bounded status list, its numeric status attribute is omitted. Server 5xx responses are `result="error"`; 429 is `saturation`; client cancellation is separate.
- The API availability denominator has no method exclusion. `_OTHER` observations with `success`, `quality`, or `error` remain valid denominator events; a 405 quality observation is not a success.

## 3. External dashboard example

These are external-evaluation examples, not deployed recording rules. The short-form expressions use five-minute rates. Apply the sample gates below before assigning a state.

### API availability and read latency

**Panel:** API real-request availability<br>
**Canonical query ID:** `query-api-availability`<br>
**Target:** 99.9 percent over 30 days

```promql
sum(rate(http_server_request_duration_seconds_count{service_name="inari-server",http_route!~"/healthz|/readyz|/metrics",result="success"}[5m])) / sum(rate(http_server_request_duration_seconds_count{service_name="inari-server",http_route!~"/healthz|/readyz|/metrics",result=~"success|quality|error"}[5m]))
```

The valid denominator includes `success`, `quality`, and `error`. Saturation and client cancellation are evaluated separately, not silently counted as success or failure. Health, readiness, and metrics routes use the canonical exclusions.

**Panel:** API GET read p95<br>
**Canonical query ID:** `query-api-read-p95`<br>
**Existing load gate:** p95 at most 500ms under S1/S5; this is not a newly approved rolling latency SLO

```promql
histogram_quantile(0.95, sum(rate(http_server_request_duration_seconds_bucket{service_name="inari-server",http_request_method="GET",http_route=~"/api/v1/.*"}[5m])) by (le))
```

### Agent registration and stream availability

Use two independent panels in one agent-control dashboard section. Do not combine them with API availability or with each other to hide a low-volume failure.

**Panel:** server-observed registration availability<br>
**Canonical query ID:** `query-agent-registration-availability`

```promql
sum(rate(inari_agent_registration_events_total{service_name="inari-server",result="success"}[5m])) / sum(rate(inari_agent_registration_events_total{service_name="inari-server",result=~"success|error"}[5m]))
```

**Panel:** server-observed stream establishment availability<br>
**Canonical query ID:** `query-agent-stream-availability`

```promql
sum(rate(inari_agent_stream_establish_events_total{service_name="inari-server",result="success"}[5m])) / sum(rate(inari_agent_stream_establish_events_total{service_name="inari-server",result=~"success|error"}[5m]))
```

The agent-control target is also 99.9 percent over 30 days. Registration and stream are separate components; command and ingestion belong to later implementation waves and must not be represented as complete by this Phase 1 dashboard.

## 4. Sample gates and technical states

Evaluate the valid denominator for each query and window before interpreting its ratio:

1. **Collection absent:** no target/series or failed collection means **Unknown**. It never means healthy.
2. **Insufficient samples:** each short alert window (`5m`, `1h`, `2h`, and `1d`) requires at least **30 valid events**. The 30-day evaluation requires at least **1,000 valid events**. Below the applicable threshold, report **Insufficient Data**.
3. **Sufficient samples:** evaluate the SLI and target. Alert inactivity below a gate is not evidence of health.

| State | Technical interpretation |
| --- | --- |
| Healthy | Sufficient data and the technical SLI is within its target |
| Degraded | Sufficient data and the SLI is outside its warning threshold |
| Critical | Sufficient data and the SLI crosses the configured critical threshold |
| Unknown | Collection is absent or its validity cannot be established |
| Insufficient Data | Fewer than 30 valid events in a short window or 1,000 over 30 days |

External synthetic journeys may run independently every 60 seconds. They are recommendations for the monitoring owner, are not deployed by Inari, and never contribute successes or failures to these real-request numerators or denominators.

## 5. Histogram and counter rules

- Use the duration histogram `_count` for request totals. Do not invent a parallel request counter or use `_sum` as an event count.
- For quantiles, aggregate `_bucket` rates by `le` and intended bounded dimensions before `histogram_quantile`. Never average pod percentiles, compute a quantile from `_sum/_count`, or use `histogram_quantile(1.0)` as an exact maximum.
- Sum counter rates across server pods. Do not sum current-state gauges indiscriminately.
- Active requests can return to zero after completion; this is reset of current in-flight state, not a counter reset.
- DB-pool counters are monotonic. Source-pool resets are converted into new positive deltas rather than negative counter observations.

## 6. Interpretation runbook

1. **Check collection first.** Distinguish absent collection (`Unknown`) from a low event count (`Insufficient Data`). Do not treat either as healthy.
2. **Check the window and denominator.** Apply the 30-event short-window or 1,000-event 30-day gate to the same valid population as the SLI.
3. **Keep producers separate.** Confirm `service_name="inari-server"`. Do not pool tenant-local agent observations or API traffic into agent registration/stream ratios.
4. **Inspect bounded dimensions.** Use normalized route, canonical method or `_OTHER`, result, error type, and registration/stream reason. There should be no raw URL, identity, payload, token, or error-message label.
5. **Use the right aggregation.** API and registration/stream availability use event/histogram counts; latency uses bucket quantiles. DB rates use monotonic counters.
6. **Escalate to existing evidence.** Use the [high-availability guide](high-availability.md), [load report](../ops/load-test-v1.md), and [live E2E evidence runbook](../ops/v1-live-e2e-evidence.md) for their owned gates. A single SLI, probe status, or dashboard badge does not grant production readiness.
