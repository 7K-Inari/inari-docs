# Extensions and export health

## Scope and current status

Use this runbook for extension invocation RED and for deciding whether missing telemetry is a collection problem, an expected exposure boundary, or insufficient real traffic.

!!! note "Extension implementation merged"

    At the 2026-12-29 evidence refresh, the extension SDK and ArgoCD reference implementations were merged with final Review/QA/CI evidence. The two extension metrics below remain canonical contracts, and their presence still depends on deployment and configuration. A merge is not a live health claim. See the [assessment register](../../ops/metrics-assessment.md#14-current-merged-implementation-and-execution-evidence) for exact PRs, SHAs, and residual limits.

## Extension RED contract

| Catalog ID | Prometheus name | Semantics |
| --- | --- | --- |
| `inari.extension.invocation.duration` | `inari_extension_invocation_duration_seconds` | Declared action histogram in seconds with `command_ack_seconds_v1` buckets |
| `inari.extension.invocations` | `inari_extension_invocations_total` | Monotonic declared-action counter |

Both use only `extension`, `action`, `result`, and `code`, plus the four standard resource labels. The initial reference producer uses `service_name="inari-ext-argocd"`. Extension/action values have a declared `other` fallback; result/code pairings remain finite, and `code="other"` is not valid.

Exposure is extension-local, private, deployer-configured, and no-op/disabled by default. There is no fixed global port, public application `/metrics` route, collector discovery, or third-party ArgoCD dependency instrumentation.

There are no canonical extension query IDs or extension SLO targets. The main guide provides clearly labelled [external diagnostic RED examples](../metrics-and-slos.md#9-extension-red-examples-and-implementation-status); do not assign them a canonical query ID or readiness badge.

## Expected exposure before diagnosis

| Producer | Expected observation point | Absence interpretation |
| --- | --- | --- |
| Server | Central-private `:9090/metrics`, optional deployer-configured OTLP | `unknown` if the intended scrape/receive path is absent or invalid |
| Kubeproxy | Central-private `:9090/metrics`, optional deployer-configured OTLP | `unknown`; still measurement-only for kubectl |
| Agent | Tenant-local `:8080/metrics` only | Central absence is expected; tenant-local target absence is `unknown` for that consumer |
| Tunnel-agent | Tenant-local `:8083/metrics` only | Central absence is expected; tenant-local target absence is `unknown` |
| Extension | Deployer-configured private extension-local listener | Disabled/no-op or `unknown`; never healthy by default |

## Bounded interpretation

1. **Confirm the expected producer and path.** Select `service_name` and verify that the external consumer is authorized and configured for central, tenant-local, or extension-local telemetry. Do not centralize agent/tunnel series to simplify collection.
2. **Use external collection evidence.** Inspect the monitoring consumer's own target/scrape/receiver/exporter health. No Inari export-health metric ID is invented. A failed optional OTLP export can coexist with successful application requests because export is fail-open.
3. **Distinguish unknown from insufficient data.** Failed/absent collection is `unknown`. Working collection with fewer than 30 valid events in a gated short real-request window or 1,000 over 30 days is `insufficient_data`. An idle extension with no invocations has no healthy RED ratio to display.
4. **Check private integration boundaries.** For server/kubeproxy, verify external ServiceMonitor/NetworkPolicy selection and that public application routes do not reference the metrics Service. Optional templates do not install or prove a monitoring backend.
5. **Interpret extension RED only after implementation/configuration is established.** Inspect declared extension/action and normalized result/code. Use invocation counter rates for throughput/outcomes and duration buckets grouped by `le,extension,action` for latency; never average extension-pod percentiles.
6. **Preserve privacy.** Auth context, tenant/user/cluster identity, command/request/resource identity, repository/application/resource names, raw URLs/remote entries, payloads, tokens, error details, and unbounded Kubernetes names are forbidden labels.
7. **Keep browser observations independent.** RUM remains disabled. An external owner may run synthetic browser journeys every 60 seconds, but Inari deploys no runner and synthetic browser outcomes never enter real-request ratios.

## Symptom guide

| Observation | Bounded next checks | What not to conclude |
| --- | --- | --- |
| Server/kubeproxy scrape fails | Inspect external target discovery, private metrics Service/port, and optional NetworkPolicy selection | Application readiness does not prove scrape delivery |
| OTLP data is absent while requests succeed | Inspect the deployer-supplied endpoint and external receiver/exporter evidence | Fail-open application success is not export success |
| Agent/tunnel series are absent centrally | Confirm the tenant-local-only contract and use an authorized tenant-local consumer | Do not enable central export or call the central path healthy |
| Extension has no listener/series | Confirm that the deployment includes the merged W5 implementation, telemetry is configured, and the deployer-supplied private listener is selected | No-op default is not a healthy extension signal |
| Extension errors rise | Inspect bounded action/result/code and correlate authorized extension logs | Do not instrument ArgoCD itself or expose payload/repository/resource identity |
| Real traffic is below a gate | Report `insufficient_data` and consider an independent external synthetic journey | Never mix synthetic successes into the real ratio |

Alert delivery, on-call, external probe operation, and production verdicts belong to their external owners. The [extensions guide](../extensions.md) owns installation behavior, while the [assessment register](../../ops/metrics-assessment.md#14-current-merged-implementation-and-execution-evidence) owns merged/NOT_RUN status. This runbook does not enable an exporter, open a listener, deploy a probe, or change an extension.
