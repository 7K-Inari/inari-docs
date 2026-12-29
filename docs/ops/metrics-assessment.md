# Service metrics assessment and implementation baseline

**Document type:** Phase 0 historical baseline and current implementation/evidence register<br>
**Catalog:** inari.dev/telemetry/v1 / v1<br>
**Status:** W1–W4 and W5 extension implementation merged; evidence refreshed 2026-12-29

!!! warning "No production-readiness verdict"

    This document does not claim production readiness, HA, scale, or recovery evidence. Existing release and evidence documents remain authoritative. No collector, monitoring backend, deployed probe, third-party dependency instrumentation, central tenant export, RUM schema, UI work, or 7k-app-of-apps change is included.

## 1. Canonical authority and consumer boundary

The machine-readable authority is in inari-api:

- contract/telemetry/v1/catalog/metrics.yaml — 85 globally unique custom metric definitions and 18 consumer registrations.
- contract/telemetry/v1/catalog/slos.yaml — 11 objectives and their service-aware query examples.
- contract/telemetry/v1/schema/metric-catalog-v1.schema.json and slo-catalog-v1.schema.json — versioned JSON Schemas.
- contract/telemetry/v1/types.go, decode.go, and validate.go — strict decoding and semantic validation.

Services never download these files at runtime. Producer waves pin a released inari-api contract and implement their assigned producer/test references. External monitoring operators own scrape, storage, evaluation, dashboards, and alerts. See Section 14 for the current merged implementation and execution evidence; the catalog's implementation labels and the historical baseline below are not live-environment status.

## 2. Phase 0 historical current-state assessment

This section records the pre-implementation observations used to plan W1–W4. It is not the current producer or deployment status; current merged evidence and residual limitations are in Section 14.

| Component | Phase 0 implementation and exposure | Phase 0 finding |
| --- | --- | --- |
| Server | OTel MeterProvider and Prometheus exporter on application /metrics; 42 custom server instruments plus two kubeproxy instruments in the shared package | Strong domain foundation; explicit buckets, resource identity, continuous HTTP RED, private exposure, and semantic corrections are required |
| Kubeproxy | /metrics on application port 8090; two custom connection/session instruments | Current-state gauges must be separated from event counters; private :9090 exposure is a later-wave contract |
| Agent | Controller-runtime registry on :8080 plus seven custom stream/capability instruments | Registration, token, connection, command, status, sync, and saturation coverage is incomplete; telemetry remains tenant-local |
| Tunnel-agent | /healthz and /readyz on :8082; no custom metrics listener | Six planned tenant-local signals target :8083; health remains :8082 |
| Extension SDK/reference extension | Declared Invoke handlers; no custom SDK/extension instruments | Two shared invocation definitions target optional no-op-by-default SDK telemetry and ArgoCD dogfooding |
| Release bundle | Six optional PrometheusRule alerts; server and kubeproxy application HTTPRoutes can expose /metrics | Existing alerts are registered below; private listener and route changes belong to producer waves |
| Probes | Process liveness and dependency/readiness checks | Probe status is not an availability SLI and does not establish readiness evidence |

The custom counts exclude standard Go/process/controller-runtime families. Current server output has no OTel resource identity. Exporter instrumentation-scope labels and controller-runtime standard labels are not business resource identity and are not counted as custom labels below.

## 3. Phase 0 existing-name, label, and histogram baseline

The names, types, and histogram observations below are the historical baseline used for atomic contract corrections. Use the canonical catalog and [operator guide](../operator-guide/metrics-and-slos.md) for current semantics rather than treating the Phase 0 source columns as deployed output.

Histogram legend:

- **D** — current OTel SDK default finite boundaries 0, 5, 10, 25, 50, 75, 100, 250, 500, 750, 1000, 2500, 5000, 7500, 10000 in instrument units. Server histograms currently have no explicit boundaries.
- **A** — current agent stream-lifetime boundaries 1, 5, 30, 60, 120, 300, 600, 1800, 3600 seconds.
- **B** — current agent capability-batch boundaries 1, 2, 5, 10, 25, 64, 128, 256 items.
- **C** — current capability-chunk boundaries 1024, 4096, 16384, 65536, 262144, 1048576 bytes. The source comment says 1KiB…4MiB, but the actual six boundaries end at 1MiB.
- Every histogram also exposes <code>+Inf</code>, <code>_sum</code>, and <code>_count</code>. A dash means not a histogram. Source evidence abbreviations: **M** = inari-server/internal/metrics/metrics.go, **R** = inari-server/internal/metrics/runtime.go, **S** = inari-agent/internal/stream/metrics.go, **C** = inari-agent/internal/capability/metrics.go.

| Baseline | Producer | Current source/OTel name | Current Prometheus name | Actual type / unit | Current custom labels | Histogram | Canonical disposition / evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BASE-001 | server | inari.cache.operations | inari_cache_operations_total | counter / 1 | cache,backend,op,result | — | Retain inari.cache.operations; M |
| BASE-002 | server | inari.cache.invalidations | inari_cache_invalidations_total | counter / 1 | cache | — | Retain inari.cache.invalidations; M |
| BASE-003 | server | inari.fga.check | inari_fga_check_total | counter / 1 | result,cached | — | Retain inari.fga.check; M |
| BASE-004 | server | inari.fga.check.duration | inari_fga_check_duration_seconds | histogram / s | result,cached | D | Retain with api_http_seconds_v1; M |
| BASE-005 | kubeproxy | inari.kubeproxy.connections | inari_kubeproxy_connections_total | counter / 1 | result=open,close,byte_cap_exceeded,no_tunnel | — | Rename to inari.kubeproxy.connection.events and add active gauge; M |
| BASE-006 | kubeproxy | inari.kubeproxy.tunnel_sessions | inari_kubeproxy_tunnel_sessions | UpDownCounter / 1 | event=register,unregister | — | Retype to inari.kubeproxy.tunnel.sessions.active and separate events; M |
| BASE-007 | server | inari.outbox.delivery.outcomes | inari_outbox_delivery_outcomes_total | counter / 1 | handler,outcome | — | Retain; R |
| BASE-008 | server | inari.outbox.delivery.duration | inari_outbox_delivery_duration_seconds | histogram / s | handler,outcome | D | Retain with event_delivery_seconds_v1; R |
| BASE-009 | server | inari.outbox.delivery.backlog | inari_outbox_delivery_backlog | gauge / 1 | handler | — | Retain, DB-state max; R |
| BASE-010 | server | inari.outbox.delivery.oldest_age | inari_outbox_delivery_oldest_age_seconds | gauge / s | handler | — | Retain, age/staleness max; R |
| BASE-011 | server | inari.outbox.delivery.dead_letters | inari_outbox_delivery_dead_letters | gauge / 1 | handler | — | Retain, DB-state max; R |
| BASE-012 | server | inari.outbox.delivery.retries | inari_outbox_delivery_retries_total | counter / 1 | handler,reason | — | Retain; R |
| BASE-013 | server | inari.outbox.listener.events | inari_outbox_listener_events_total | counter / 1 | result | — | Retain; R |
| BASE-014 | server | inari.outbox.replay.events | inari_outbox_replay_events_total | counter / 1 | handler,result | — | Retain; R |
| BASE-015 | server | inari.outbox.retention.events | inari_outbox_retention_events_total | counter / 1 | result | — | Retain; R |
| BASE-016 | server | inari.agent.session.events | inari_agent_session_events_total | counter / 1 | operation,result | — | Retain; R |
| BASE-017 | server | inari.agent.sessions.active | inari_agent_sessions_active | UpDownCounter / 1 | none | — | Retype to DB-backed global gauge with max; add local diagnostic; R |
| BASE-018 | server | inari.agent.session.renewal.operations | inari_agent_session_renewal_operations_total | counter / 1 | result | — | Retain; R |
| BASE-019 | server | inari.agent.session.renewal.sessions | inari_agent_session_renewal_sessions_total | counter / 1 | result=renewed,lost | — | Retain; R |
| BASE-020 | server | inari.agent.session.renewal.duration | inari_agent_session_renewal_duration_seconds | histogram / s | result | D | Retain with api_http_seconds_v1; R |
| BASE-021 | server | inari.agent.listener.events | inari_agent_listener_events_total | counter / 1 | result | — | Retain; R |
| BASE-022 | server | inari.agent.command.events | inari_agent_command_events_total | counter / 1 | operation,result | — | Retain with producer-specific agent addition; R |
| BASE-023 | server | inari.agent.command.duration | inari_agent_command_duration_seconds | histogram / s | operation,result | D | Retain stage semantics with command_ack_seconds_v1; R |
| BASE-024 | server | inari.agent.command.delivered_batch.size | inari_agent_command_delivered_batch_size | histogram / 1 | none | D | Retain with batch_size_v1; R |
| BASE-025 | server | inari.capability.operations | inari_capability_operations_total | counter / 1 | operation,result | — | Retain; R |
| BASE-026 | server | inari.capability.items | inari_capability_items_total | counter / 1 | operation,result | — | Retain; R |
| BASE-027 | server | inari.capability.store_statements | inari_capability_store_statements_total | counter / 1 | operation,result | — | Retain; R |
| BASE-028 | server | inari.capability.operation.duration | inari_capability_operation_duration_seconds | histogram / s | operation,result | D | Retain SQL-only meaning with api_http_seconds_v1; not end-to-end sync; R |
| BASE-029 | server | inari.status.reports | inari_status_reports_total | counter / 1 | route-or-kind,result | — | Retain bounded alternatives; R |
| BASE-030 | server | inari.authz.rebuild.operations | inari_authz_rebuild_operations_total | counter / 1 | operation,result | — | Retain; R |
| BASE-031 | server | inari.authz.rebuild.duration | inari_authz_rebuild_duration_seconds | histogram / s | operation,result | D | Retain with sync_seconds_v1; R |
| BASE-032 | server | inari.authz.rebuild.last_success_timestamp | inari_authz_rebuild_last_success_timestamp_seconds | gauge / s | none | — | Retain; R |
| BASE-033 | server | inari.authz.reconciliation.operations | inari_authz_reconciliation_operations_total | counter / 1 | sync,result | — | Retain; R |
| BASE-034 | server | inari.authz.reconciliation.duration | inari_authz_reconciliation_duration_seconds | histogram / s | sync,result | D | Retain with event_delivery_seconds_v1; R |
| BASE-035 | server | inari.authz.reconciliation.last_success_timestamp | inari_authz_reconciliation_last_success_timestamp_seconds | gauge / s | sync | — | Retain; R |
| BASE-036 | server | inari.db.pool.max_connections | inari_db_pool_max_connections | gauge / 1 | component | — | Retain; R |
| BASE-037 | server | inari.db.pool.total_connections | inari_db_pool_total_connections | gauge / 1 | component | — | Retain; R |
| BASE-038 | server | inari.db.pool.acquired_connections | inari_db_pool_acquired_connections | gauge / 1 | component | — | Retain; R |
| BASE-039 | server | inari.db.pool.idle_connections | inari_db_pool_idle_connections | gauge / 1 | component | — | Retain; R |
| BASE-040 | server | inari.db.pool.constructing_connections | inari_db_pool_constructing_connections | gauge / 1 | component | — | Retain; R |
| BASE-041 | server | inari.db.pool.acquire_count | inari_db_pool_acquire_count | gauge / 1 | component | — | Rename/retype to inari.db.pool.acquires counter; R |
| BASE-042 | server | inari.db.pool.acquire_duration | inari_db_pool_acquire_duration_seconds | gauge / s | component | — | Rename/retype to cumulative inari.db.pool.acquire_duration counter; R |
| BASE-043 | server | inari.db.pool.empty_acquires | inari_db_pool_empty_acquires | gauge / 1 | component | — | Rename/retype to cumulative counter with _total; R |
| BASE-044 | server | inari.db.pool.canceled_acquires | inari_db_pool_canceled_acquires | gauge / 1 | component | — | Rename/retype to cumulative counter with _total; R |
| BASE-045 | agent | direct Prometheus | inari_agent_stream_sessions_total | counter / 1 | cause | — | Assign inari.agent.stream.sessions; S |
| BASE-046 | agent | direct Prometheus | inari_agent_stream_session_duration_seconds | histogram / s | none | A | Assign inari.agent.stream.session.duration and retain A; S |
| BASE-047 | agent | direct Prometheus | inari_agent_stream_send_queue_depth | gauge / 1 | none | — | Assign inari.agent.stream.send_queue_depth; S |
| BASE-048 | agent | direct Prometheus | inari_agent_stream_events_queue_depth | gauge / 1 | none | — | Assign inari.agent.stream.events_queue_depth; S |
| BASE-049 | agent | direct Prometheus | inari_agent_capability_updates_sent_total | counter / 1 | sync=incremental,full | — | Assign inari.agent.capability.updates_sent; C |
| BASE-050 | agent | direct Prometheus | inari_agent_capability_update_batch_size | histogram / 1 | none | B | Assign inari.agent.capability.update_batch_size and retain B; C |
| BASE-051 | agent | direct Prometheus | inari_agent_capability_update_chunk_bytes | histogram / By | none | C | Assign inari.agent.capability.update_chunk and retain actual C; C |

## 4. Approved semantic corrections and aggregation

- DB-pool acquire counts, empty/canceled acquires, and cumulative acquire duration are monotonic counters. Their old gauge names occur only in this baseline and the atomic register, not as compatibility aliases.
- inari.agent.sessions.active is a DB-backed global gauge over valid agent_sessions lease/fencing rows. Every server replica reports the same DB state, so aggregate with max and never sum. inari.agent.sessions.local is diagnostic_only.
- Kubeproxy active connection/session gauges are distinct from lifecycle counters. Restart-safe current state is not reconstructed from process-local event deltas.
- Rates and event counters are summed. Backlog age/staleness uses max. Histogram quantiles aggregate _bucket rates by le before histogram_quantile; pod percentiles are never averaged.
- API and agent-control availability remain separate. Registration, stream, command, and ingestion components do not pool high-volume operations over low-volume failures.
- Real-request short windows 5m/1h/2h/1d each require at least 30 valid events; 30d requires at least 1,000. Below the applicable threshold the state is insufficient_data. Collection absence is unknown.
- External synthetic journeys are independent recommendations, suggested every 60 seconds for critical paths. Synthetic and real-request numerators and denominators are never mixed.

## 5. Canonical bucket sets

| Bucket set | Unit | Finite boundaries |
| --- | --- | --- |
| api_http_seconds_v1 | s | 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2, 5, 10 |
| command_ack_seconds_v1 | s | 0.05, 0.1, 0.25, 0.5, 1, 2, 5, 10, 30, 60 |
| event_delivery_seconds_v1 | s | 0.01, 0.05, 0.1, 0.5, 1, 2, 5, 10, 30, 60, 300 |
| sync_seconds_v1 | s | 0.5, 1, 5, 10, 30, 60, 120, 180, 300, 600 |
| kubeproxy_open_seconds_v1 | s | 0.01, 0.05, 0.1, 0.25, 0.5, 1, 2, 5, 10, 30 |
| agent_session_lifetime_seconds_v1 | s | 1, 5, 30, 60, 120, 300, 600, 1800, 3600 |
| batch_size_v1 | 1 | 1, 2, 5, 10, 25, 64, 128, 256 |
| capability_chunk_bytes_v1 | By | 1024, 4096, 16384, 65536, 262144, 1048576 |

## 6. Series-budget result

Estimates are per pod and use labelCardinality for ordinary series or labelCardinality × (finite buckets + 3) for histograms. The +3 accounts for +Inf, sum, and count. Standard-runtime reserves cover non-custom families and are not relabeled as Inari-owned metrics.

| Producer | Custom estimate | Standard-runtime reserve | Total / limit |
| --- | ---: | ---: | ---: |
| server | 2477 | 512 | 2989 / 5000 |
| kubeproxy | 289 | 256 | 545 / 5000 |
| agent | 712 | 512 | 1224 / 2000 |
| tunnel-agent | 110 | 512 | 622 / 2000 |
| extension-sdk | 224 | 0 | 224 / no approved hard limit |
| reference-extension | 224 | 0 | 224 / no approved hard limit |

## 7. Atomic consumer-update register

Pre-release cleanup uses clean rename/retype changes with no compatibility aliases. verify means the existing name remains canonical and only conformance evidence is required. update_expectations is the atomic DB-counter test update. dependency_excluded records third-party queries that are outside the Inari service catalog.

| Consumer/query ID | Repository and path | Current names | Required canonical metric IDs | Action / wave | Current query or note |
| --- | --- | --- | --- | --- | --- |
| consumer-runtime-db-counter-expectations | inari-server:internal/metrics/runtime_test.go | inari_db_pool_acquire_count, inari_db_pool_acquire_duration_seconds, inari_db_pool_empty_acquires, inari_db_pool_canceled_acquires | inari.db.pool.acquires, inari.db.pool.acquire-duration, inari.db.pool.empty-acquires, inari.db.pool.canceled-acquires | update_expectations / W2 | — |
| consumer-cache-scrape-expectations | inari-server:internal/metrics/metrics_test.go | inari_cache_operations_total, inari_cache_invalidations_total, inari_fga_check_total, inari_fga_check_duration_seconds | inari.cache.operations, inari.cache.invalidations, inari.fga.check, inari.fga.check.duration | verify / W2 | — |
| query-outbox-oldest-alert | 7K-Inari-inari-release-bundle-main:charts/inari-server/templates/prometheusrule.yaml | inari_outbox_delivery_oldest_age_seconds | inari.outbox.delivery.oldest-age | verify / W3 | inari_outbox_delivery_oldest_age_seconds > 30 |
| query-outbox-deadletter-alert | 7K-Inari-inari-release-bundle-main:charts/inari-server/templates/prometheusrule.yaml | inari_outbox_delivery_outcomes_total | inari.outbox.delivery.outcomes | verify / W3 | increase(inari_outbox_delivery_outcomes_total{outcome="dead_letter"}[5m]) > 0 |
| query-outbox-replay-alert | 7K-Inari-inari-release-bundle-main:charts/inari-server/templates/prometheusrule.yaml | inari_outbox_replay_events_total | inari.outbox.replay.events | verify / W3 | increase(inari_outbox_replay_events_total{result="failed"}[5m]) > 0 |
| query-agent-renewal-alert | 7K-Inari-inari-release-bundle-main:charts/inari-server/templates/prometheusrule.yaml | inari_agent_session_renewal_operations_total | inari.agent.session.renewal.operations | verify / W3 | increase(inari_agent_session_renewal_operations_total{result="error"}[5m]) > 0 |
| query-authz-stale-alert | 7K-Inari-inari-release-bundle-main:charts/inari-server/templates/prometheusrule.yaml | inari_authz_reconciliation_last_success_timestamp_seconds | inari.authz.reconciliation.last-success-timestamp | verify / W3 | time() - inari_authz_reconciliation_last_success_timestamp_seconds > 120 |
| query-db-saturation-alert | 7K-Inari-inari-release-bundle-main:charts/inari-server/templates/prometheusrule.yaml | inari_db_pool_acquired_connections, inari_db_pool_max_connections | inari.db.pool.acquired-connections, inari.db.pool.max-connections | verify / W2 | inari_db_pool_acquired_connections / inari_db_pool_max_connections > 0.85 |
| query-event-recovery-claim-expired | inari-server:test/load/agentfleet/event_recovery_metrics.go | inari_outbox_delivery_retries_total | inari.outbox.delivery.retries | verify / W3 | sum(inari_outbox_delivery_retries_total{handler="authz-tuple-writer",reason="claim_expired"}) or vector(0) |
| consumer-event-recovery-test | inari-server:test/load/agentfleet/event_recovery_metrics_test.go | inari_outbox_delivery_retries_total | inari.outbox.delivery.retries | verify / W3 | — |
| consumer-cache-adr | inari-server:docs/decisions/0010-pep-tenant-cache.md | inari_cache_operations_total, inari_cache_invalidations_total, inari_fga_check_total, inari_fga_check_duration_seconds | inari.cache.operations, inari.cache.invalidations, inari.fga.check, inari.fga.check.duration | verify / W2 | — |
| consumer-maintenance-guide | inari-docs:docs/operator-guide/event-and-authorization-maintenance.md | inari_outbox_delivery_*, inari_outbox_replay_events_total, inari_outbox_retention_events_total, inari_agent_session_*, inari_agent_command_*, inari_capability_*, inari_status_reports_total, inari_authz_* | inari.outbox.delivery.outcomes, inari.outbox.replay.events, inari.outbox.retention.events, inari.agent.session.events, inari.agent.command.events, inari.capability.operations, inari.status.reports, inari.authz.rebuild.operations | verify / W5 | — |
| consumer-dependency-queries | inari-server:test/load/agentfleet/metrics.go | container_cpu_usage_seconds_total, container_memory_working_set_bytes, grpc_server_handling_seconds_bucket | — | exclude_dependency / W3 | — |
| consumer-db-pool-source-test | inari-server:internal/db/metrics_test.go | inari_db_pool_acquire_count, inari_db_pool_acquire_duration_seconds, inari_db_pool_empty_acquires, inari_db_pool_canceled_acquires | inari.db.pool.acquires, inari.db.pool.acquire-duration, inari.db.pool.empty-acquires, inari.db.pool.canceled-acquires | verify / W2 | — |
| consumer-server-cache-producer | inari-server:internal/metrics/metrics.go | inari.cache.operations, inari.cache.invalidations, inari.fga.check, inari.fga.check.duration, inari.kubeproxy.connections, inari.kubeproxy.tunnel_sessions | inari.cache.operations, inari.cache.invalidations, inari.fga.check, inari.fga.check.duration, inari.kubeproxy.connection.events, inari.kubeproxy.tunnel.sessions.active | producer_evidence / W2 | — |
| consumer-server-runtime-producer | inari-server:internal/metrics/runtime.go | inari.outbox.delivery.outcomes, inari.agent.sessions.active, inari.db.pool.acquire_count | inari.outbox.delivery.outcomes, inari.agent.sessions.active, inari.db.pool.acquires | producer_evidence / W3 | — |
| consumer-agent-stream-producer | inari-agent:internal/stream/metrics.go | inari_agent_stream_sessions_total, inari_agent_stream_session_duration_seconds, inari_agent_stream_send_queue_depth, inari_agent_stream_events_queue_depth | inari.agent.stream.sessions, inari.agent.stream.session.duration, inari.agent.stream.send-queue-depth, inari.agent.stream.events-queue-depth | producer_evidence / W3 | — |
| consumer-agent-capability-producer | inari-agent:internal/capability/metrics.go | inari_agent_capability_updates_sent_total, inari_agent_capability_update_batch_size, inari_agent_capability_update_chunk_bytes | inari.agent.capability.updates-sent, inari.agent.capability.update-batch-size, inari.agent.capability.update-chunk | producer_evidence / W3 | — |

No additional Inari metric query consumers were found in inari-cli, inari-ui, inari-ui-plugin-sdk, inari-plugin-sdk, inari-ext-argocd, or 7k-app-of-apps. The UI inari_fga_denied string is an error code, not a metric. CLI workflows_scaffold_* fixtures are unrelated.

## 8. Ownership register

| Area | Accountable owner | Phase / evidence responsibility |
| --- | --- | --- |
| Contract and schema | inari-api maintainers | W1 strict decode, schema, validation, uniqueness, references, budgets, and releases |
| Server and control plane | inari-server maintainers | W2 HTTP/private exposure/DB/registration/stream; W3 agent/outbox/runtime evidence |
| Agent and tunnel-agent | inari-agent maintainers | W3 tenant-local instrumentation, chart scrape integration, and resource benchmarks |
| Kubeproxy | inari-server maintainers | W4 private listener, current-state/event separation, and scoped recovery evidence |
| Extension SDK | inari-plugin-sdk maintainers | W5 no-op-by-default provider and invocation wrapper tests |
| Reference extension | inari-ext-argocd maintainers | W5 ArgoCD dogfooding and dial-mode exposure evidence |
| External monitoring | Monitoring operator outside this task | Scrape/receive, retain, evaluate, visualize, alert, and optionally run independent synthetics |
| Release evidence | Existing release/evidence owners | Load, HA, revocation, kubeproxy, DR, and production verdicts; this assessment cannot grant them |

## 9. Metric, producer, and evidence-reference inventory

Every stable metric ID is listed with its producer, exposure, series envelope, implementation wave, and catalog-declared test/evidence references. **Catalog reference** below is a neutral pointer, not an assertion that the referenced check was executed. Use Section 14 for wave-level merged and executed-versus-NOT_RUN evidence and the [operator guide](../operator-guide/metrics-and-slos.md) for human query semantics.

| Metric ID | Producer / owner | OTel and Prometheus names | Wave / exposure | Series per producer | Test and evidence references |
| --- | --- | --- | --- | --- | --- |
| http.server.request.duration | server / inari-server-maintainers | http.server.request.duration / http_server_request_duration_seconds | W2 / server :9090/metrics | server=896 (labels=64) | inari-server:internal/metrics/http_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| http.server.active-requests | server / inari-server-maintainers | http.server.active_requests / http_server_active_requests | W2 / server :9090/metrics | server=16 (labels=16) | inari-server:internal/metrics/http_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.cache.operations | server / inari-server-maintainers | inari.cache.operations / inari_cache_operations_total | W2 / server :9090/metrics | server=36 (labels=36) | inari-server:internal/metrics/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.cache.invalidations | server / inari-server-maintainers | inari.cache.invalidations / inari_cache_invalidations_total | W2 / server :9090/metrics | server=3 (labels=3) | inari-server:internal/metrics/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.fga.check | server / inari-server-maintainers | inari.fga.check / inari_fga_check_total | W2 / server :9090/metrics | server=6 (labels=6) | inari-server:internal/metrics/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.fga.check.duration | server / inari-server-maintainers | inari.fga.check.duration / inari_fga_check_duration_seconds | W2 / server :9090/metrics | server=84 (labels=6) | inari-server:internal/metrics/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.delivery.outcomes | server / inari-server-maintainers | inari.outbox.delivery.outcomes / inari_outbox_delivery_outcomes_total | W3 / server :9090/metrics | server=24 (labels=24) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.delivery.duration | server / inari-server-maintainers | inari.outbox.delivery.duration / inari_outbox_delivery_duration_seconds | W3 / server :9090/metrics | server=336 (labels=24) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.delivery.backlog | server / inari-server-maintainers | inari.outbox.delivery.backlog / inari_outbox_delivery_backlog | W3 / server :9090/metrics | server=13 (labels=13) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.delivery.oldest-age | server / inari-server-maintainers | inari.outbox.delivery.oldest_age / inari_outbox_delivery_oldest_age_seconds | W3 / server :9090/metrics | server=13 (labels=13) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.delivery.dead-letters | server / inari-server-maintainers | inari.outbox.delivery.dead_letters / inari_outbox_delivery_dead_letters | W3 / server :9090/metrics | server=13 (labels=13) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.delivery.retries | server / inari-server-maintainers | inari.outbox.delivery.retries / inari_outbox_delivery_retries_total | W3 / server :9090/metrics | server=24 (labels=24) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.listener.events | server / inari-server-maintainers | inari.outbox.listener.events / inari_outbox_listener_events_total | W3 / server :9090/metrics | server=3 (labels=3) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.replay.events | server / inari-server-maintainers | inari.outbox.replay.events / inari_outbox_replay_events_total | W3 / server :9090/metrics | server=24 (labels=24) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.retention.events | server / inari-server-maintainers | inari.outbox.retention.events / inari_outbox_retention_events_total | W3 / server :9090/metrics | server=2 (labels=2) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.outbox.delivery.last-success-timestamp | server / inari-server-maintainers | inari.outbox.delivery.last_success_timestamp / inari_outbox_delivery_last_success_timestamp_seconds | W3 / server :9090/metrics | server=13 (labels=13) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.registration.duration | server / inari-server-maintainers<br>agent / inari-agent-maintainers | inari.agent.registration.duration / inari_agent_registration_duration_seconds | W2/W3 / server :9090/metrics, agent :8080/metrics | server=78 (labels=6), agent=78 (labels=6) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-agent:internal/registration/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.registration.events | server / inari-server-maintainers<br>agent / inari-agent-maintainers | inari.agent.registration.events / inari_agent_registration_events_total | W2/W3 / server :9090/metrics, agent :8080/metrics | server=6 (labels=6), agent=6 (labels=6) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-agent:internal/registration/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.establish.duration | server / inari-server-maintainers<br>agent / inari-agent-maintainers | inari.agent.stream.establish.duration / inari_agent_stream_establish_duration_seconds | W2/W3 / server :9090/metrics, agent :8080/metrics | server=78 (labels=6), agent=78 (labels=6) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.establish.events | server / inari-server-maintainers<br>agent / inari-agent-maintainers | inari.agent.stream.establish.events / inari_agent_stream_establish_events_total | W2/W3 / server :9090/metrics, agent :8080/metrics | server=6 (labels=6), agent=6 (labels=6) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.session.events | server / inari-server-maintainers | inari.agent.session.events / inari_agent_session_events_total | W3 / server :9090/metrics | server=8 (labels=8) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.sessions.active | server / inari-server-maintainers | inari.agent.sessions.active / inari_agent_sessions_active | W3 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.sessions.local | server / inari-server-maintainers | inari.agent.sessions.local / inari_agent_sessions_local | W3 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.session.renewal.operations | server / inari-server-maintainers | inari.agent.session.renewal.operations / inari_agent_session_renewal_operations_total | W3 / server :9090/metrics | server=2 (labels=2) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.session.renewal.sessions | server / inari-server-maintainers | inari.agent.session.renewal.sessions / inari_agent_session_renewal_sessions_total | W3 / server :9090/metrics | server=2 (labels=2) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.session.renewal.duration | server / inari-server-maintainers | inari.agent.session.renewal.duration / inari_agent_session_renewal_duration_seconds | W3 / server :9090/metrics | server=28 (labels=2) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.listener.events | server / inari-server-maintainers | inari.agent.listener.events / inari_agent_listener_events_total | W3 / server :9090/metrics | server=3 (labels=3) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.command.events | server / inari-server-maintainers<br>agent / inari-agent-maintainers | inari.agent.command.events / inari_agent_command_events_total | W3 / server :9090/metrics, agent :8080/metrics | server=12 (labels=12), agent=12 (labels=12) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-agent:internal/command/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.command.duration | server / inari-server-maintainers<br>agent / inari-agent-maintainers | inari.agent.command.duration / inari_agent_command_duration_seconds | W3 / server :9090/metrics, agent :8080/metrics | server=156 (labels=12), agent=156 (labels=12) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-agent:internal/command/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.command.roundtrip.duration | server / inari-server-maintainers | inari.agent.command.roundtrip.duration / inari_agent_command_roundtrip_duration_seconds | W3 / server :9090/metrics | server=156 (labels=12) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.command.delivered-batch.size | server / inari-server-maintainers | inari.agent.command.delivered_batch.size / inari_agent_command_delivered_batch_size | W3 / server :9090/metrics | server=11 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.sync.duration | server / inari-server-maintainers<br>agent / inari-agent-maintainers | inari.agent.sync.duration / inari_agent_sync_duration_seconds | W3 / server :9090/metrics, agent :8080/metrics | server=156 (labels=12), agent=156 (labels=12) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.session.ownership.convergence.duration | server / inari-server-maintainers | inari.agent.session.ownership.convergence.duration / inari_agent_session_ownership_convergence_duration_seconds | W3 / server :9090/metrics | server=28 (labels=2) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.capability.operations | server / inari-server-maintainers | inari.capability.operations / inari_capability_operations_total | W3 / server :9090/metrics | server=4 (labels=4) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.capability.items | server / inari-server-maintainers | inari.capability.items / inari_capability_items_total | W3 / server :9090/metrics | server=4 (labels=4) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.capability.store-statements | server / inari-server-maintainers | inari.capability.store_statements / inari_capability_store_statements_total | W3 / server :9090/metrics | server=4 (labels=4) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.capability.operation.duration | server / inari-server-maintainers | inari.capability.operation.duration / inari_capability_operation_duration_seconds | W3 / server :9090/metrics | server=56 (labels=4) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.status.reports | server / inari-server-maintainers | inari.status.reports / inari_status_reports_total | W3 / server :9090/metrics | server=12 (labels=12) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.authz.rebuild.operations | server / inari-server-maintainers | inari.authz.rebuild.operations / inari_authz_rebuild_operations_total | W3 / server :9090/metrics | server=4 (labels=4) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.authz.rebuild.duration | server / inari-server-maintainers | inari.authz.rebuild.duration / inari_authz_rebuild_duration_seconds | W3 / server :9090/metrics | server=52 (labels=4) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.authz.rebuild.last-success-timestamp | server / inari-server-maintainers | inari.authz.rebuild.last_success_timestamp / inari_authz_rebuild_last_success_timestamp_seconds | W3 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.authz.reconciliation.operations | server / inari-server-maintainers | inari.authz.reconciliation.operations / inari_authz_reconciliation_operations_total | W3 / server :9090/metrics | server=6 (labels=6) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.authz.reconciliation.duration | server / inari-server-maintainers | inari.authz.reconciliation.duration / inari_authz_reconciliation_duration_seconds | W3 / server :9090/metrics | server=84 (labels=6) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.authz.reconciliation.last-success-timestamp | server / inari-server-maintainers | inari.authz.reconciliation.last_success_timestamp / inari_authz_reconciliation_last_success_timestamp_seconds | W3 / server :9090/metrics | server=3 (labels=3) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.db.pool.max-connections | server / inari-server-maintainers | inari.db.pool.max_connections / inari_db_pool_max_connections | W2 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.db.pool.total-connections | server / inari-server-maintainers | inari.db.pool.total_connections / inari_db_pool_total_connections | W2 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.db.pool.acquired-connections | server / inari-server-maintainers | inari.db.pool.acquired_connections / inari_db_pool_acquired_connections | W2 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.db.pool.idle-connections | server / inari-server-maintainers | inari.db.pool.idle_connections / inari_db_pool_idle_connections | W2 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.db.pool.constructing-connections | server / inari-server-maintainers | inari.db.pool.constructing_connections / inari_db_pool_constructing_connections | W2 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.db.pool.acquires | server / inari-server-maintainers | inari.db.pool.acquires / inari_db_pool_acquires_total | W2 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.db.pool.acquire-duration | server / inari-server-maintainers | inari.db.pool.acquire_duration / inari_db_pool_acquire_duration_seconds_total | W2 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.db.pool.empty-acquires | server / inari-server-maintainers | inari.db.pool.empty_acquires / inari_db_pool_empty_acquires_total | W2 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.db.pool.canceled-acquires | server / inari-server-maintainers | inari.db.pool.canceled_acquires / inari_db_pool_canceled_acquires_total | W2 / server :9090/metrics | server=1 (labels=1) | inari-server:internal/metrics/runtime_test.go (catalog reference)<br>inari-docs:docs/ops/load-test-v1.md (existing) |
| inari.agent.stream.sessions | agent / inari-agent-maintainers | inari.agent.stream.sessions / inari_agent_stream_sessions_total | W3 / agent :8080/metrics | agent=6 (labels=6) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.session.duration | agent / inari-agent-maintainers | inari.agent.stream.session.duration / inari_agent_stream_session_duration_seconds | W3 / agent :8080/metrics | agent=12 (labels=1) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.send-queue-depth | agent / inari-agent-maintainers | inari.agent.stream.send_queue_depth / inari_agent_stream_send_queue_depth | W3 / agent :8080/metrics | agent=1 (labels=1) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.events-queue-depth | agent / inari-agent-maintainers | inari.agent.stream.events_queue_depth / inari_agent_stream_events_queue_depth | W3 / agent :8080/metrics | agent=1 (labels=1) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.connected | agent / inari-agent-maintainers | inari.agent.stream.connected / inari_agent_stream_connected | W3 / agent :8080/metrics | agent=1 (labels=1) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.reconnect.duration | agent / inari-agent-maintainers | inari.agent.stream.reconnect.duration / inari_agent_stream_reconnect_duration_seconds | W3 / agent :8080/metrics | agent=52 (labels=4) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.reconnect.events | agent / inari-agent-maintainers | inari.agent.stream.reconnect.events / inari_agent_stream_reconnect_events_total | W3 / agent :8080/metrics | agent=4 (labels=4) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.queue.capacity | agent / inari-agent-maintainers | inari.agent.stream.queue.capacity / inari_agent_stream_queue_capacity | W3 / agent :8080/metrics | agent=2 (labels=2) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.stream.queue.blocked.duration | agent / inari-agent-maintainers | inari.agent.stream.queue.blocked.duration / inari_agent_stream_queue_blocked_duration_seconds | W3 / agent :8080/metrics | agent=56 (labels=4) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.token.refresh.duration | agent / inari-agent-maintainers | inari.agent.token.refresh.duration / inari_agent_token_refresh_duration_seconds | W3 / agent :8080/metrics | agent=52 (labels=4) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.token.refresh.events | agent / inari-agent-maintainers | inari.agent.token.refresh.events / inari_agent_token_refresh_events_total | W3 / agent :8080/metrics | agent=4 (labels=4) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.sync.last-success-timestamp | agent / inari-agent-maintainers | inari.agent.sync.last_success_timestamp / inari_agent_sync_last_success_timestamp_seconds | W3 / agent :8080/metrics | agent=1 (labels=1) | inari-agent:internal/stream/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.status.reports | agent / inari-agent-maintainers | inari.agent.status.reports / inari_agent_status_reports_total | W3 / agent :8080/metrics | agent=6 (labels=6) | inari-agent:internal/status/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.capability.updates-sent | agent / inari-agent-maintainers | inari.agent.capability.updates_sent / inari_agent_capability_updates_sent_total | W3 / agent :8080/metrics | agent=2 (labels=2) | inari-agent:internal/capability/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.capability.update-batch-size | agent / inari-agent-maintainers | inari.agent.capability.update_batch_size / inari_agent_capability_update_batch_size | W3 / agent :8080/metrics | agent=11 (labels=1) | inari-agent:internal/capability/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.agent.capability.update-chunk | agent / inari-agent-maintainers | inari.agent.capability.update_chunk / inari_agent_capability_update_chunk_bytes | W3 / agent :8080/metrics | agent=9 (labels=1) | inari-agent:internal/capability/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.kubeproxy.request.duration | kubeproxy / inari-server-maintainers | inari.kubeproxy.request.duration / inari_kubeproxy_request_duration_seconds | W4 / kubeproxy :9090/metrics | kubeproxy=224 (labels=16) | inari-server:internal/kubeproxy/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.kubeproxy.connection.events | kubeproxy / inari-server-maintainers | inari.kubeproxy.connection.events / inari_kubeproxy_connection_events_total | W4 / kubeproxy :9090/metrics | kubeproxy=4 (labels=4) | inari-server:internal/kubeproxy/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.kubeproxy.connections.active | kubeproxy / inari-server-maintainers | inari.kubeproxy.connections.active / inari_kubeproxy_connections_active | W4 / kubeproxy :9090/metrics | kubeproxy=1 (labels=1) | inari-server:internal/kubeproxy/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.kubeproxy.connection.open.duration | kubeproxy / inari-server-maintainers | inari.kubeproxy.connection.open.duration / inari_kubeproxy_connection_open_duration_seconds | W4 / kubeproxy :9090/metrics | kubeproxy=52 (labels=4) | inari-server:internal/kubeproxy/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.kubeproxy.relayed.bytes | kubeproxy / inari-server-maintainers | inari.kubeproxy.relayed.bytes / inari_kubeproxy_relayed_bytes_total | W4 / kubeproxy :9090/metrics | kubeproxy=2 (labels=2) | inari-server:internal/kubeproxy/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.kubeproxy.tunnel.sessions.active | kubeproxy / inari-server-maintainers | inari.kubeproxy.tunnel.sessions.active / inari_kubeproxy_tunnel_sessions_active | W4 / kubeproxy :9090/metrics | kubeproxy=1 (labels=1) | inari-server:internal/kubeproxy/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.kubeproxy.tunnel.session.events | kubeproxy / inari-server-maintainers | inari.kubeproxy.tunnel.session.events / inari_kubeproxy_tunnel_session_events_total | W4 / kubeproxy :9090/metrics | kubeproxy=2 (labels=2) | inari-server:internal/kubeproxy/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.kubeproxy.tunnel.heartbeat.failures | kubeproxy / inari-server-maintainers | inari.kubeproxy.tunnel.heartbeat.failures / inari_kubeproxy_tunnel_heartbeat_failures_total | W4 / kubeproxy :9090/metrics | kubeproxy=3 (labels=3) | inari-server:internal/kubeproxy/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.tunnel.sessions.active | tunnel-agent / inari-agent-maintainers | inari.tunnel.sessions.active / inari_tunnel_sessions_active | W3 / tunnel-agent :8083/metrics | tunnel-agent=1 (labels=1) | inari-agent:internal/tunnelagent/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.tunnel.connections.active | tunnel-agent / inari-agent-maintainers | inari.tunnel.connections.active / inari_tunnel_connections_active | W3 / tunnel-agent :8083/metrics | tunnel-agent=1 (labels=1) | inari-agent:internal/tunnelagent/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.tunnel.connection.open.duration | tunnel-agent / inari-agent-maintainers | inari.tunnel.connection.open.duration / inari_tunnel_connection_open_duration_seconds | W3 / tunnel-agent :8083/metrics | tunnel-agent=52 (labels=4) | inari-agent:internal/tunnelagent/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.tunnel.connection.duration | tunnel-agent / inari-agent-maintainers | inari.tunnel.connection.duration / inari_tunnel_connection_duration_seconds | W3 / tunnel-agent :8083/metrics | tunnel-agent=48 (labels=4) | inari-agent:internal/tunnelagent/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.tunnel.relayed.bytes | tunnel-agent / inari-agent-maintainers | inari.tunnel.relayed.bytes / inari_tunnel_relayed_bytes_total | W3 / tunnel-agent :8083/metrics | tunnel-agent=2 (labels=2) | inari-agent:internal/tunnelagent/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.tunnel.connection.events | tunnel-agent / inari-agent-maintainers | inari.tunnel.connection.events / inari_tunnel_connection_events_total | W3 / tunnel-agent :8083/metrics | tunnel-agent=6 (labels=6) | inari-agent:internal/tunnelagent/metrics_test.go (catalog reference)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing) |
| inari.extension.invocation.duration | extension-sdk / inari-plugin-sdk-maintainers<br>reference-extension / inari-ext-argocd-maintainers | inari.extension.invocation.duration / inari_extension_invocation_duration_seconds | W5 / extension-sdk deployer_configured/metrics, reference-extension deployer_configured/metrics | extension-sdk=208 (labels=16), reference-extension=208 (labels=16) | inari-plugin-sdk:metrics_test.go (catalog reference)<br>inari-ext-argocd:internal/extplugin/metrics_test.go (catalog reference)<br>inari-docs:docs/operator-guide/extensions.md (existing)<br>inari-docs:docs/operator-guide/extensions.md (existing) |
| inari.extension.invocations | extension-sdk / inari-plugin-sdk-maintainers<br>reference-extension / inari-ext-argocd-maintainers | inari.extension.invocations / inari_extension_invocations_total | W5 / extension-sdk deployer_configured/metrics, reference-extension deployer_configured/metrics | extension-sdk=16 (labels=16), reference-extension=16 (labels=16) | inari-plugin-sdk:metrics_test.go (catalog reference)<br>inari-ext-argocd:internal/extplugin/metrics_test.go (catalog reference)<br>inari-docs:docs/operator-guide/extensions.md (existing)<br>inari-docs:docs/operator-guide/extensions.md (existing) |

## 10. SLO and evidence register

These are technical SLI/load/evidence definitions, not production-readiness badges. Existing load, HA, revocation, and DR documents own their verdicts.

| SLO ID | Evaluation / status | Target and window | Sample/missing-data rule | Evidence and query IDs |
| --- | --- | --- | --- | --- |
| rest-api-availability | real_request_ratio / existing_target_new_sli | 30d; availability=0.999 | short=30 each; 30d=1000; below=insufficient_data; absent=unknown | inari-docs:docs/operator-guide/high-availability.md (existing)<br>inari-docs:docs/adr/0022-production-dependency-baseline.md (existing)<br>query-api-availability |
| agent-control-availability | real_request_ratio / existing_target_new_sli | 30d; availability=0.999 | short=30 each; 30d=1000; below=insufficient_data; absent=unknown | inari-docs:docs/operator-guide/high-availability.md (existing)<br>inari-docs:docs/adr/0022-production-dependency-baseline.md (existing)<br>inari-docs:docs/adr/0023-agent-gateway-ownership-and-ingestion.md (existing)<br>query-agent-registration-availability, query-agent-stream-availability, query-agent-command-availability, query-agent-ingestion-availability, query-global-agent-sessions-max |
| api-read-latency-load-gate | histogram_quantile / existing_load_gate | S1/S5; p95<=0.5s (S1/S5); p99<=2s (S1/S5) | short=30 each; 30d=1000; below=insufficient_data; absent=unknown | inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing)<br>query-api-read-p95, query-api-read-p99 |
| token-path-load-gate | histogram_quantile / existing_load_gate | S4/S5; failure<=0.020; p95<=2s (S4/S5) | short=30 each; 30d=1000; below=insufficient_data; absent=unknown | inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing)<br>query-token-server-p95, query-agent-token-refresh-p95, query-agent-token-failure-ratio |
| agent-reconnect-cold-start-gate | histogram_quantile / existing_load_gate | HA/S4; max<=30s (HA reconnect); max<=120s (S4 cold stream); fleet<=300s (S4 fleet resync) | short=30 each; 30d=1000; below=insufficient_data; absent=unknown | inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing)<br>inari-docs:docs/adr/0023-agent-gateway-ownership-and-ingestion.md (existing)<br>query-agent-reconnect-max, query-agent-stream-establish-max, query-fleet-resync-max |
| command-ack-load-gate | histogram_quantile / existing_load_gate | S2; p95<=2s (S2); p99<=5s (S2) | short=30 each; 30d=1000; below=insufficient_data; absent=unknown | inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing)<br>query-command-ack-p95, query-command-ack-p99 |
| capability-status-sync-gate | histogram_quantile / existing_load_gate | S2/S3; per_event<=120s (S2/S3) | short=30 each; 30d=1000; below=insufficient_data; absent=unknown | inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing)<br>query-capability-sync-max |
| event-delivery-gate | histogram_quantile / existing_load_gate | steady/post-outage; p95<=10s (steady); max<=30s (steady oldest age); max<=300s (post-outage drain) | short=30 each; 30d=1000; below=insufficient_data; absent=unknown | inari-docs:docs/ops/load-test-v1.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing)<br>inari-docs:docs/adr/0020-v1-event-delivery-and-replay.md (existing)<br>query-event-delivery-p95, query-outbox-oldest-max, query-outbox-drain-max |
| authorization-convergence-gate | external_synthetic / existing_evidence_gate | revocation drill; max<=5s (cross-pod cached denial); max<=60s (Keycloak fresh-check); max<=300s (JWT-only bound) | real-request gates not_applicable; absent=unknown | inari-docs:docs/adr/0021-authorization-projection-and-recovery.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing)<br>query-authz-reconciliation-staleness |
| backup-recovery-gate | external_evidence / existing_evidence_gate | recovery drill; RPO<=300s; RTO<=3600s | real-request gates not_applicable; absent=unknown | inari-docs:docs/operator-guide/backup-restore.md (existing)<br>inari-docs:docs/adr/0022-production-dependency-baseline.md (existing)<br>inari-docs:docs/ops/v1-live-e2e-evidence.md (existing)<br> |
| kubectl-relay-measurement | measurement_only / measurement_only | not_applicable | real-request gates not_applicable; absent=unknown | inari-docs:docs/ops/v1-live-e2e-evidence.md (existing)<br>inari-server:docs/decisions/0014-kubectl-gateway-kubeproxy-tunnel.md (existing)<br>query-kubeproxy-open-p95, query-kubeproxy-active, query-kubeproxy-heartbeat-rate |

API and agent-control availability both retain 99.9 percent over 30 days. Agent-control registration, stream, command, and ingestion are separate components. Kubectl remains measurement_only with no numeric availability SLO. RUM/browser objectives and DORA process metrics are not in this runtime service catalog.

## 11. Canonical query library

The 24 canonical external-evaluation expressions have one human copy in [Metrics, SLIs, and SLOs](../operator-guide/metrics-and-slos.md#canonical-query-library). Each query has a stable query-ID heading and its exact `slos.yaml` expression. The SLO register above retains query IDs for traceability, and interpretation runbooks link to those headings rather than duplicating formulas.

These examples are not deployed recording or alert rules. Shared server/agent definitions include the exact producer `service_name`; no example averages percentiles or mixes real and synthetic sources. API availability excludes health, readiness, and metrics routes; command SLIs use only `stage="total"` and retain operation labels; outbox SLIs retain handler labels. Exact maximum/per-event gates compare the threshold bucket with `_count` instead of using `histogram_quantile(1.0)`, which cannot recover an exact maximum.

The non-rendered HTML comment below is a verification-only mirror required by the existing `inari-api` physical workspace reference test. It is not a second operational library. The canonical integrity check requires every entry to match both `slos.yaml` and the single rendered operator-guide expression.

<!-- WORKSPACE-REFERENCE-MIRROR
query-api-availability
sum(rate(http_server_request_duration_seconds_count{service_name="inari-server",http_route!~"/healthz|/readyz|/metrics",result="success"}[5m])) / sum(rate(http_server_request_duration_seconds_count{service_name="inari-server",http_route!~"/healthz|/readyz|/metrics",result=~"success|quality|error"}[5m]))
query-agent-registration-availability
sum(rate(inari_agent_registration_events_total{service_name="inari-server",result="success"}[5m])) / sum(rate(inari_agent_registration_events_total{service_name="inari-server",result=~"success|error"}[5m]))
query-agent-stream-availability
sum(rate(inari_agent_stream_establish_events_total{service_name="inari-server",result="success"}[5m])) / sum(rate(inari_agent_stream_establish_events_total{service_name="inari-server",result=~"success|error"}[5m]))
query-agent-command-availability
sum(rate(inari_agent_command_roundtrip_duration_seconds_count{service_name="inari-server",stage="total",result="success"}[5m])) by (operation) / sum(rate(inari_agent_command_roundtrip_duration_seconds_count{service_name="inari-server",stage="total",result=~"success|error"}[5m])) by (operation)
query-agent-ingestion-availability
sum(rate(inari_agent_sync_duration_seconds_count{service_name="inari-server",scope="gateway",result="success"}[5m])) / sum(rate(inari_agent_sync_duration_seconds_count{service_name="inari-server",scope="gateway",result=~"success|error"}[5m]))
query-global-agent-sessions-max
max(inari_agent_sessions_active{service_name="inari-server"})
query-api-read-p95
histogram_quantile(0.95, sum(rate(http_server_request_duration_seconds_bucket{service_name="inari-server",http_request_method="GET",http_route=~"/api/v1/.*"}[5m])) by (le))
query-api-read-p99
histogram_quantile(0.99, sum(rate(http_server_request_duration_seconds_bucket{service_name="inari-server",http_request_method="GET",http_route=~"/api/v1/.*"}[5m])) by (le))
query-token-server-p95
histogram_quantile(0.95, sum(rate(http_server_request_duration_seconds_bucket{service_name="inari-server",http_route=~".*tokens.*"}[5m])) by (le))
query-agent-token-refresh-p95
histogram_quantile(0.95, sum(rate(inari_agent_token_refresh_duration_seconds_bucket{service_name="inari-agent"}[5m])) by (le))
query-agent-token-failure-ratio
sum(rate(inari_agent_token_refresh_events_total{service_name="inari-agent",result="error"}[5m])) / sum(rate(inari_agent_token_refresh_events_total{service_name="inari-agent",result=~"success|error"}[5m]))
query-agent-reconnect-max
sum(rate(inari_agent_stream_reconnect_duration_seconds_bucket{service_name="inari-agent",le="30"}[5m])) / sum(rate(inari_agent_stream_reconnect_duration_seconds_count{service_name="inari-agent"}[5m])) == 1
query-agent-stream-establish-max
sum(rate(inari_agent_stream_establish_duration_seconds_bucket{service_name="inari-agent",le="120"}[5m])) / sum(rate(inari_agent_stream_establish_duration_seconds_count{service_name="inari-agent"}[5m])) == 1
query-fleet-resync-max
sum(rate(inari_agent_sync_duration_seconds_bucket{service_name="inari-server",scope="gateway",le="300"}[5m])) / sum(rate(inari_agent_sync_duration_seconds_count{service_name="inari-server",scope="gateway"}[5m])) == 1
query-command-ack-p95
histogram_quantile(0.95, sum(rate(inari_agent_command_roundtrip_duration_seconds_bucket{service_name="inari-server",stage="total"}[5m])) by (le, operation))
query-command-ack-p99
histogram_quantile(0.99, sum(rate(inari_agent_command_roundtrip_duration_seconds_bucket{service_name="inari-server",stage="total"}[5m])) by (le, operation))
query-capability-sync-max
sum(rate(inari_agent_sync_duration_seconds_bucket{service_name="inari-agent",scope="agent",le="120"}[5m])) / sum(rate(inari_agent_sync_duration_seconds_count{service_name="inari-agent",scope="agent"}[5m])) == 1
query-event-delivery-p95
histogram_quantile(0.95, sum(rate(inari_outbox_delivery_duration_seconds_bucket{service_name="inari-server"}[5m])) by (le, handler))
query-outbox-oldest-max
max(inari_outbox_delivery_oldest_age_seconds{service_name="inari-server"}) by (handler)
query-outbox-drain-max
max(inari_outbox_delivery_oldest_age_seconds{service_name="inari-server"}) by (handler) > 300
query-authz-reconciliation-staleness
max(time() - inari_authz_reconciliation_last_success_timestamp_seconds{service_name="inari-server"})
query-kubeproxy-open-p95
histogram_quantile(0.95, sum(rate(inari_kubeproxy_connection_open_duration_seconds_bucket{service_name="inari-kubeproxy"}[5m])) by (le))
query-kubeproxy-active
max(inari_kubeproxy_connections_active{service_name="inari-kubeproxy"})
query-kubeproxy-heartbeat-rate
sum(rate(inari_kubeproxy_tunnel_heartbeat_failures_total{service_name="inari-kubeproxy"}[5m]))
END-WORKSPACE-REFERENCE-MIRROR -->

## 12. Privacy and downstream guardrails

All instrumentation attributes are finite allowlists. Unknown route/result values collapse only to a declared other value. Forbidden attributes include org/tenant/team/user/subject/cluster/agent/command/request/resource identity, raw URLs/paths/query strings, payloads, tokens/secrets/authorization material, error messages, repository or remote-entry URLs, and unbounded Kubernetes object names. http.route is a normalized template, never a concrete request path.

The only resource attributes are service.name, service.version, service.instance.id, and deployment.environment.name. Instance identity is one deployment instance per pod and is not an arbitrary k8s.pod.name label. Each metric's finite `service.name` values exactly match its declared producers: server=`inari-server`, agent=`inari-agent`, tunnel-agent=`inari-tunnel-agent`, kubeproxy=`inari-kubeproxy`, and the initial SDK/reference extension=`inari-ext-argocd`. Agent and tunnel telemetry remains tenant-local. RUM remains disabled. Optional server/kubeproxy OTLP is deployer-configured and no collector is provisioned.

Producer changes must implement the catalog references without local renames or semantic drift. Any new signal, bucket set, port, generated asset, or repository write requires coordinator review.

## 13. Verification

From inari-api:

~~~sh
go test ./contract/telemetry/v1 -count=1
go test ./... -count=1
INARI_WORKSPACE_ROOT=.. go test ./contract/telemetry/v1 -run 'TestWorkspace|TestCanonical|TestReference' -count=1
make ci
make breaking
~~~

From inari-docs:

~~~sh
npx --yes markdownlint-cli2 "docs/**/*.md" "!**/CHANGELOG.md"
mkdocs build --strict
~~~

The workspace-root mode verifies physical sibling references and this register. A run without INARI_WORKSPACE_ROOT is offline structural validation only and must not be reported as physical cross-repository verification.

## 14. Current merged implementation and execution evidence

**Evidence freeze:** 2026-12-29. The nine pull requests and full merge SHAs below were revalidated through GitHub, with W5 extension evidence refreshed during QA. A merge records source integration only; it is not a production, scale, HA, DR, revocation, RTO, deployment, or monitoring-backend verdict.

| Wave / pull request | Merged main commit | Executed implementation evidence | Residual limits |
| --- | --- | --- | --- |
| W1 — [inari-api #115](https://github.com/7K-Inari/inari-api/pull/115) | [861db28e9e6404c0d41bc8ea211e96ce79e39b98](https://github.com/7K-Inari/inari-api/commit/861db28e9e6404c0d41bc8ea211e96ce79e39b98) | Typed schemas, strict validation, 85 metric definitions, 11 objectives, and 24 canonical queries; contract/workspace/reference tests and required contract CI passed. | Contract correctness is not producer, live-fleet, backend, or release evidence. |
| W2/W3 — [inari-server #302](https://github.com/7K-Inari/inari-server/pull/302) | [30db6ab3c149c387493a7170ccaf256c08c70bb1](https://github.com/7K-Inari/inari-server/commit/30db6ab3c149c387493a7170ccaf256c08c70bb1) | Private server listener, resource/HTTP RED, DB counters, registration/stream, command/sync/session/outbox/runtime work; Review, PR, and required image/integration/lint/OpenAPI/test CI passed. | **W3 server QA was NOT_RUN and explicitly waived by the user on 2026-12-28.** The waiver is residual release risk, not QA evidence. Live load, HA, revocation, DR, and backend evidence is not granted. |
| W2/W3 — [release-bundle #264](https://github.com/7K-Inari/inari-release-bundle/pull/264) | [d7e7ad5ee3102ad6b7f5f0a97e2b8e251a398c7e](https://github.com/7K-Inari/inari-release-bundle/commit/d7e7ad5ee3102ad6b7f5f0a97e2b8e251a398c7e) | Server private scrape and optional rules; offline chart/profile validation and required lint-test/classify/validate CI passed. | The associated W3 server QA waiver remains residual risk. Optional templates do not prove an installed or healthy monitoring stack. |
| W1/W2 — [inari-docs #40](https://github.com/7K-Inari/inari-docs/pull/40) | [6c163eb7ffa512f7648835b69dd795472fc60772](https://github.com/7K-Inari/inari-docs/commit/6c163eb7ffa512f7648835b69dd795472fc60772) | Initial assessment and server guide; docs build and lint checks passed. | Historical documentation baseline only; no live or release verdict. This merged PR is not reopened by W5. |
| W3 — [inari-agent #125](https://github.com/7K-Inari/inari-agent/pull/125) | [67393616788d012e3b01b13df76275f61824bcd4](https://github.com/7K-Inari/inari-agent/commit/67393616788d012e3b01b13df76275f61824bcd4) | Agent/tunnel tenant-local telemetry and chart integration; Review/QA completed; build, test, lint, helm-chart, footprint-guard, and kind-e2e checks passed; offline protocol/privacy/cardinality checks executed. | Candidate image-size footprint and live CRD-heavy resource baseline/delta, 100-agent S1/S2/S4, and 200-agent diagnostic rows remain **NOT_RUN** as recorded. No central tenant export or resource-default change was introduced. |
| W4 — [inari-server #304](https://github.com/7K-Inari/inari-server/pull/304) | [b7a7d4749c279647e8692db2bbce2637a307b259](https://github.com/7K-Inari/inari-server/commit/b7a7d4749c279647e8692db2bbce2637a307b259) | Kubeproxy private telemetry; Review/QA and all eight required checks passed. Final full unit/race, focused integration, pinned lint, native/container build, and canonical checks passed after remediation. | Live tunnel execution, scoped HA/restart/RTO drills, external backend queries, and production/HA/DR validation remain **NOT_RUN**. |
| W4 — [release-bundle #265](https://github.com/7K-Inari/inari-release-bundle/pull/265) | [2a921602a47f885fea712e9ac6045fe2ae8a9725](https://github.com/7K-Inari/inari-release-bundle/commit/2a921602a47f885fea712e9ac6045fe2ae8a9725) | Kubeproxy chart/private scrape integration; validate/classify/lint-test passed, candidate skipped as configured, and full offline release/profile/lint evidence was recorded. | No CRD/controller/backend installation or live recovery proof is implied. |
| W5 — [inari-plugin-sdk #66](https://github.com/7K-Inari/inari-plugin-sdk/pull/66) | [d9c8ecfe318f3df36f0b5cc236dc84639cb4529f](https://github.com/7K-Inari/inari-plugin-sdk/commit/d9c8ecfe318f3df36f0b5cc236dc84639cb4529f) | No-op-by-default extension invocation RED, private OTel/Prometheus exposure, resource/exemplar privacy, and concurrent-shutdown behavior; Review/QA completed and required lint/test CI passed. | Live kind, deployed collector/Prometheus/backend, and production-readiness checks remain **NOT_RUN**. Merged code is not deployment or live health evidence. |
| W5 — [inari-ext-argocd #153](https://github.com/7K-Inari/inari-ext-argocd/pull/153) | [2995f055b1b32f84fb12bdcb92198686aa42012b](https://github.com/7K-Inari/inari-ext-argocd/commit/2995f055b1b32f84fb12bdcb92198686aa42012b) | ArgoCD action dogfooding and private dial-mode exposure with the SDK pinned to merged main commit `d9c8ecf`; Review/QA completed and Go/in-process E2E, UI, and backend-image CI passed. | Dogfood and in-process E2E are not live-fleet or deployed-backend evidence. Extension telemetry remains disabled/no-op until configured; no production verdict is implied. |

### W4 remediation record

The final W4 evidence supersedes intermediate QA-local tool limitations and includes four bounded corrections:

1. Terminal request outcomes preserve errors after a successful open, including max-lifetime and reset paths.
2. Active-gauge unit metadata and canonical Prometheus names were corrected without compatibility aliases or ratio-family leakage.
3. Recovery evidence marked `EXECUTED` requires coherent disruption/restoration timestamps; scrape-only evidence leaves recovery **NOT_RUN**.
4. Kubeproxy evidence is wired through the existing non-test collector rather than only test helpers.

Earlier no-space and teardown attempts were not passes; the final focused integration run passed. Later independent verification resolved the earlier QA-local lint, shellcheck, chart-testing, and image-build limitations. Those superseded tool limitations are not current failures, while the live/RTO/backend limitations above remain unresolved.

### Cross-wave residual risk and evidence limits

- The W3 server QA waiver is scoped only to server #302 and release #264. Agent #125, W4, W5 extension work, and this documentation task do not inherit it.
- The [load report](load-test-v1.md) remains **NOT RUN — RELEASE BLOCKED**. The [live E2E evidence runbook](v1-live-e2e-evidence.md) remains **NOT EXECUTED — RELEASE BLOCKED** for S1–S5, event recovery, HA/disruption, authorization revocation, kubeproxy interruption, isolated PITR/DR, and the 200-agent diagnostic.
- External monitoring-backend evaluation and scheduled synthetic execution remain **NOT_RUN / not deployed**. Offline, unit, integration, mock-scrape, rendered-chart, dogfood, in-process E2E, and CI checks are not substitutes for those runs.
- **W5 extension status: MERGED.** SDK #66 and reference #153 have verified merge SHAs and final Review/QA/CI evidence, recorded above. The two extension metric definitions in Section 9 are now backed by merged implementation evidence, but extension telemetry remains disabled/no-op until deployed and configured. Live kind, deployed collector/Prometheus/backend, and production-readiness checks remain **NOT_RUN**.

Related evidence: [load test report](load-test-v1.md), [live E2E evidence](v1-live-e2e-evidence.md), [high availability](../operator-guide/high-availability.md), [backup and restore](../operator-guide/backup-restore.md), and [event and authorization maintenance](../operator-guide/event-and-authorization-maintenance.md).
