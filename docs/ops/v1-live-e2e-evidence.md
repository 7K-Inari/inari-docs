# v1 live E2E evidence runbook

**Document type:** executable runbook and sanitized evidence index
**Current verdict:** **NOT EXECUTED — RELEASE BLOCKED**
**Scope:** coordinated v1 baseline/candidate scale, event recovery, HA, revocation, kubeproxy and DR evidence

!!! warning "No release credit yet"

    No scenario in this runbook has been executed for the selected candidate. Accepted ADRs, unit/integration CI and the ordinary non-HA release smoke do not satisfy these gates. W6 must attach sanitized run evidence and explicit verdicts before production sign-off.

Thresholds are fixed before execution. They cannot be relaxed silently to obtain a pass; any change requires plan/ADR review and a new run ID.

## Harness and ownership

### Component-owned harness

| Path | Responsibility |
| --- | --- |
| `inari-agent/test/load/agentfleet/` | Simulator, runner image, scenario CLI and protocol tests. Reuse real registration, OAuth2 token source, stream, generated ConnectRPC clients and command marshal/ack paths. Synthetic watchers produce deterministic capabilities/status and configurable apply latency. |
| `inari-server/test/load/agentfleet/` | Schema-valid dataset and expected resource-ref generator, server-side assertions, SQL/metric collection and live-scenario manifests. |
| Existing `inari-server/test/load/` k6 scenarios | S5 console/CLI/login/OpenFGA API load; do not recreate these scenarios in Go. |

Bulk simulator pods do not need Kubernetes API watchers. A small real-registration canary uses the existing ESO/Vault/agent golden path. For the 100/200-agent bulk fleet, setup may provision run-scoped Keycloak test clients and schema-valid fixtures, then measure real token issuance, ConnectRPC streams, server ingestion and PostgreSQL/OpenFGA behavior.

This bulk setup is **not** 100 or 200 independent tenant clusters. Registration provisioning is covered by the canary and must not be misrepresented as measured stream-load registration.

### Load shape and comparison rules

1. Capture representative capability counts, chunk sizes, schemas, status-update rates and addon report sizes from a real agent before fixing the load shape. Store these distributions in the run manifest; unspecified "production-like" rates are invalid.
2. Include unchanged reconnect snapshots, genuine status transitions, duplicate command ACKs, full/incremental syncs and empty/large batches.
3. Run baseline and candidate sequentially on the same node pool, dependency versions, fixture generator and load shape. Baseline records the current NATS implementation; candidate uses a fresh database/schema without NATS.
4. Never compare different datasets or run competing load generators concurrently. Preserve baseline failures rather than omitting them.

Before final measurement, add low-cardinality instrumentation for active/fenced sessions and renewal failures; command wakeups/fallback polls/dispatch/ack latency; listener reconnects; capability chunks/items/store statements/duration; and status changed/unchanged/unmatched results. Use result/reason labels only. Never put organization, cluster, user or command IDs on Prometheus labels; per-agent values belong only in sanitized simulator JSON.

## Preflight and safety gate

**Abort before any load or disruption unless every check passes.**

1. **Prove the target.** Confirm the intended disposable target is namespace `inari-e2e` and ingress `inari-e2e.7kgroup.org`, never production. Record Kubernetes nodes/capacity, Gateway controller, component image/chart digests, PostgreSQL version and current replica/resource profiles.
2. **Prove measurement sources.** Inventory Prometheus/CNPG metrics and check `pg_stat_statements`. If unavailable, enable it only through the approved disposable-E2E change or provide an approved equivalent query-fingerprint measurement. Do not claim query reduction without a trustworthy source.
3. **Coordinate reset and backup.** Verify the nightly-reset schedule and owner-approved suspend/resume mechanism. Take a backup and prove it is readable before suspending reset or applying the fresh schema. Run baseline and candidate outside any reset window and restore reset configuration afterward.
4. **Confirm capacity.** Confirm quotas and capacity for 100 agents first and 200 diagnostic agents afterward. If 200 would overload the shared cluster, use an expanded/dedicated equivalent topology and label the infrastructure difference; resource exhaustion is not a misleading application verdict.
5. **Scope identities and secrets.** Create only `e2e-<run-id>-load-*` identities/fixtures and tagged Keycloak clients. Reuse existing persona `secretKeyRef` delivery. Keep test credentials in runner memory or mounted secrets and redact them from logs, SQL dumps, command arguments and committed evidence. Grant no broad Vault/Kubernetes secret-read access to the simulator.
6. **Register cleanup first.** Record cleanup handlers before starting. A failed or interrupted run must still stop generators, remove run identities/fixtures, restore replica counts/node scheduling and nightly reset, and leave a cleanup report.

## Numeric release gates

| Scenario | Required load/fault | v1 pass condition |
| --- | --- | --- |
| S1 steady state | 100 agents, 5,000 instances, representative status/capability rates for 1 hour | Zero unexpected stream drops; planned token rotations all reconnect within 30s with no visible duplicate command effects; API read p95 ≤ 500ms and p99 ≤ 2s; no OOM, panic or unexpected pod restart. |
| S2 sync peak | 50 concurrent active full syncs, remaining agents idle-connected | Every sync completes within 120s per agent; no send-queue overflow; command ack p95 ≤ 2s and p99 ≤ 5s; SQL/CPU/WAL results recorded with baseline comparison. |
| S3 churn | 10% of agents cycle every 5 minutes, including checksum resync and duplicate commands | 100% resync within 120s per agent; zero lost commands and zero visible duplicate effects; S1 API latency remains within budget. |
| S4 cold start | All 100 agents connect after a control-plane restart | All streams established within 120s; fleet-wide resync within 5 minutes; Keycloak token p95 ≤ 2s and failures < 2%. |
| S5 API under load | Existing k6 console/CLI/login/OpenFGA scenarios concurrent with S1 | API/token thresholds above hold; record OpenFGA Check/ListObjects p99 and investigate any > 20% regression against baseline even when absolute thresholds pass. |
| Event recovery | Worker/relay process loss after side effect and before outcome recording, leased-claim expiry, listener loss and dependency outage | No event falsely marked complete; at-least-once redelivery has no visible duplicate effects; steady oldest-event lag p95 ≤ 10s/max ≤ 30s and post-outage backlog drains within 5 minutes. |
| HA disruption | Two-replica server/Keycloak/OpenFGA/console and HA PostgreSQL profile; server pod kill, controlled node drain, dependency pod/failover and rolling deploy during S1 + commands | Zero failed REST user requests; one fencing generation converges within the documented lease SLO and agents reconnect within 30s; readiness removes failed reconciliation; PDB/anti-affinity and N/N−1 mixed-agent behavior pass. |
| Authorization revocation | Two server replicas with shared Redis; remove team membership and exercise sensitive fresh-check paths | Cross-pod cached denial converges within 5s after reconciliation/tuple deletion; Keycloak group-removal fresh-check path converges within 60s; JWT-only bound remains ≤ 5 minutes and is explicitly reported. |
| Kubeproxy scope drill | Kill/restart the single kubeproxy replica during control-plane load | REST/API and agent control paths remain healthy; kubectl interruption and self-healing RTO are measured and documented without counting kubeproxy as HA-covered. |
| DR/PITR | Restore the live backup/WAL stream into an isolated cluster/namespace after a timestamped incident simulation | RPO ≤ 5 minutes and RTO ≤ 60 minutes from incident declaration to full verification; PostgreSQL/Keycloak state, empty-store OpenFGA rebuild, permission matrix, audit/outbox replay and agent reconnection all pass. |
| 200 diagnostic | 200 agents, 10,000 instances, 100 active syncs, plus a separate 2× orchestration-event benchmark | Record achieved rates, first bottleneck and capacity limit. This is diagnostic headroom, not a hidden v1 gate; any result that also invalidates a 100-cluster gate still blocks release. |

### Directed fault procedures

For ownership/fencing, connect duplicate streams directly to two selected server pods, for example through independent port-forwards, instead of hoping load balancing produces the condition. Repeat while issuing commands and status/capability updates, then verify stale release/renewal cannot remove the new generation.

For LISTEN/NOTIFY recovery, terminate the listener connection or suppress wakeups and prove bounded fallback still dispatches and completes ACKs. Include no busy loop when no session is local and redelivery after retry expiry.

For the ownership lease SLO, record the exact candidate TTL/renewal/jitter configuration in the manifest before the run. Do not invent a numeric bound after observing results.

## Recovery evidence procedure

1. Enable or verify continuous WAL archiving and take a fresh logical backup. Write a timestamped DR sentinel transaction and record its commit timestamp and the simulated incident time.
2. Restore/PITR into an isolated target to a point no earlier than incident-minus-5-minutes. Prove the expected sentinel and pre-incident tenant/audit/outbox state. Do not destroy the shared source environment merely to demonstrate deletion.
3. Restore Keycloak configuration and runtime-managed Organizations/groups/clients. Rebuild an **empty** OpenFGA store from current PostgreSQL/Keycloak state and run the complete allow/deny matrix, including empty organizations, deleted teams, every parent edge and resource-target grants.
4. Start the candidate with NATS absent and no nats-box dependency. Verify readiness, outbox/delivery replay, canonical API/UI smoke, agent reconnect/resync and no unintended command effects. RTO ends only when all checks pass, not when the first pod becomes ready.
5. Record actual RPO/RTO, backup/restore logs, row/tuple counts, timestamps and verification output. A logical fresh-kind DR drill remains useful but does not substitute for the PITR/WAL evidence required by the 5-minute RPO.

The bundle full-recovery entrypoint requires a machine-readable `inari.dr-recovery-input/v1` document through `DR_RECOVERY_EVIDENCE`; numeric environment flags alone cannot pass. It validates that the PITR target is within incident-minus-300 through incident, the recovered sentinel commit is no later than that target, and WAL/archive evidence covers it. `DR_VERIFY_HOOK` receives `<cluster> <evidence-dir> <recovery-evidence>`, is bounded by `DR_VERIFY_TIMEOUT_SECONDS`, and must emit `inari.dr-full-verification/v1` with all five fixed checks passed: `openfgaRebuild`, `permissionMatrix`, `outboxReplay`, `canonicalSmoke`, and `agentReconnect`. The final `inari.dr-evidence/v1` records recovery epochs, RPO/RTO, and fixed pass/fail/not-proven checks, including hook timeout/failure and cleanup failure.

## Sanitized artifact manifest

Use run IDs `v1-baseline-<utc>-<sha>` and `v1-candidate-<utc>-<sha>`. Each run produces a small sanitized manifest with:

- exact repository SHAs, image/chart digests, schema/migration version, sanitized values, dependency topology, node/resource profile and any infrastructure differences;
- fixture distributions, scenario configuration, thresholds, start/end timestamps, simulator JSON summaries and k6 JUnit/results;
- Prometheus snapshots/deltas, `pg_stat_statements` deltas or the approved equivalent, `pg_stat_database`/WAL/lock/pool evidence, hot-query EXPLAIN plans and audit/outbox/delivery counts;
- pod restarts/events, rollout/fencing/failover timelines, Keycloak token rates, OpenFGA latency/rebuild results, command idempotency assertions and RPO/RTO measurements;
- cleanup/restoration proof and links to raw CI artifacts or object storage.

Commit only small sanitized manifests and summaries under `docs/ops/evidence/v1/`. Never commit JWTs, client secrets, Vault values, raw authorization headers or sensitive payload dumps. Raw artifacts remain in access-controlled CI/object storage.

### Manifest index — NOT EXECUTED

| Run | Scenario set | Sanitized manifest | Cleanup proof | Verdict |
| --- | --- | --- | --- | --- |
| Baseline | S1–S5 and current NATS baseline metrics | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Candidate | S1–S5 and event recovery | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Candidate HA | Ownership, disruption, rolling N/N−1 and kubeproxy | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Candidate revocation | Two-pod shared-Redis revocation | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Candidate DR | Isolated PITR and empty-OpenFGA rebuild | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |
| Diagnostic | 200-agent and separate 2× event runs | NOT EXECUTED | NOT EXECUTED | NOT EXECUTED |

## Execution order

1. Run preflight, the real-registration canary and representative load-shape capture.
2. Deploy the current baseline and execute the same 100-cluster S1–S5 scenarios and metrics before the fresh reset. Preserve its complete report, including failures.
3. Land candidate PRs through unit/integration/CI gates. Back up E2E, coordinate the reset window, deploy the fresh-schema candidate and repeat identical S1–S5 scenarios.
4. Run two-pod ownership, dependency/listener failure, rolling N/N−1 and single-node disruption scenarios. Run kubeproxy's separately scoped interruption drill.
5. Run isolated PITR/DR and empty-OpenFGA rebuild verification. Execute the 200/2× diagnostics only after the 100-cluster candidate is healthy and capacity is confirmed.
6. Stop generators and remove run-scoped Keycloak clients, fixtures and pods. Uncordon/restore nodes and desired replica counts, resume nightly reset, verify no run residue and record final environment state.
7. Publish baseline/candidate comparisons and explicit pass/fail verdicts in the load, HA, DR, foundation and ADR documents. Link every failure to a fix and rerun the affected gate. Do not close the assessment from CI-only or historical evidence.

## Cleanup and restoration checklist

Cleanup is mandatory after success, failure, cancellation or interruption:

- [ ] All load generators and simulator pods stopped and deleted.
- [ ] Every `e2e-<run-id>-load-*` identity, Keycloak client and fixture removed.
- [ ] Original replica counts, node scheduling/cordon state and desired topology restored.
- [ ] Nightly reset resumed with its original schedule and verified next-run configuration.
- [ ] Temporary port-forwards, listeners and run-scoped credentials removed.
- [ ] No run-scoped secrets, payloads or authorization material appears in logs or committed artifacts.
- [ ] Final API/agent health checked after restoration without treating that check as release evidence.
- [ ] Cleanup report, residual-resource check and final environment state attached to the run manifest.

Reusable shared-workflow changes belong in `inari-tests` and require separate review. The first execution uses the component-owned harness and this runbook; do not edit that repository as an implicit side effect.
