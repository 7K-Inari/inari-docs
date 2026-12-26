# Event and authorization maintenance

Inari v1 uses the PostgreSQL transactional outbox and 13 per-handler delivery workers. There is no NATS or nats-box dependency. Delivery is at-least-once; handlers must remain idempotent. PostgreSQL is the replay source of truth, and `audit.Publisher` is only a future external-relay seam, not a second internal delivery mode.

The target resource-oriented IAM projection removes the legacy role/tuple and resource-target-grant side channels. Org-fenced IAM compiler/projection workers own identity and publication relationships, while confirmed ClusterAccessGrants remain a separate native-RBAC materialization input. Other registered outbox handlers continue to own notifications, orchestration, policy distribution, tenant-zone/tenant deletion, fleet/scaffold/addon reconciliation, identity reconciliation, Git finalization, and native RBAC materialization; the server registry is the authoritative exact handler inventory.

!!! warning "Live evidence remains separate"
    The commands below are implemented for operator use, but production scale, HA, issued-token and PITR/RPO/RTO evidence remains **NOT EXECUTED** until the coordinated W6 run. Offline tests are not a production verdict.

## Connection and listener budget

Each normal server pod reserves exactly two long-lived PostgreSQL LISTEN connections: one for outbox wakeups and one combined agentgateway listener for both session and command channels. There is no listener per handler or per agent. The remaining 18 connections of the default 20-connection server pool serve queries and transactions.

The approved component defaults are:

| Component | MaxConns | MinConns | LISTEN reservations |
| --- | ---: | ---: | ---: |
| Server pod | 20 | 2 | 2 |
| Kubeproxy pod | 8 | 1 | 0 |
| Replay/prune/authz maintenance Job | 4 | 0 | 0 |
| Library/test/load tool | 4 | 0 | 0 |

For `S` server replicas, `K` kubeproxy replicas, `J` concurrent maintenance Jobs and `H` operator/CNPG/backup headroom, require:

```text
database max_connections >= 20S + 8K + 4J + H
```

The selected two-server/one-kubeproxy/one-maintenance profile needs `52 + H`; with `H=16`, the validation floor is 68. The production fixture configures 200. These are configuration limits, not measured capacity or saturation evidence. Pool metrics and timeout/recovery tests must be evaluated before changing them.

## Outbox replay

Replay requeues retained outbox history without changing event IDs or envelopes. It does not deliver events in the maintenance process; healthy normal server workers perform delivery. Active unexpired claims are skipped and counted. Redelivery after a crash or explicit replay still depends on the handler's idempotency contract.

Run a bounded selector through the same image used by the server:

```sh
inari-server outbox replay \
  --event-id 42 \
  --handler notifications \
  --limit 100
```

Selectors may combine repeated `--event-id`, `--org-id`, `--event-type`, inclusive RFC3339 `--after`/`--before`, and comma-separated or repeated handler selection. The page limit defaults to `INARI_OUTBOX_REPLAY_BATCH` and may not exceed it; that configured batch is 100 by default and has a hard maximum of 1000. The chart exposes the same bound as `outbox.replayBatch`. Its optional `maintenance.replay.limit` override uses the configured batch when null and fails rendering when the override exceeds it. A replay without a selector is rejected unless the operator explicitly supplies `--all`; do not combine `--all` with other selectors.

The command prints a JSON result containing selected, requeued, active-skipped and failed counts. A nonzero exit means the result cannot be trusted as a successful replay. Requeued is not the same as delivered; verify worker lag and handler outcomes afterward.

For recovery after complete `outbox_deliveries` loss, first restore/verify PostgreSQL, then use an explicit bounded replay or `--all` in bounded pages. Normal worker provisioning also recreates missing current-handler rows without resetting surviving terminal state.

## Recovery-aware pruning

Normal retention uses the existing `Worker.Prune` algorithm. It provisions every current handler, selects only rows older than the cutoff, and atomically deletes an outbox row with its cascaded deliveries only when every relevant delivery is terminal. Pending, retry, claimed and missing-handler state is preserved.

Development uses a 30-day replay horizon. Production must set an explicit horizon; the supplied production fixture uses 720 hours. This is an operator replay window, not the five-minute PITR RPO. Size it against expected outages, the approved PITR/replay window and measured growth before reducing it. Audit archive retention is independent and must be at least the outbox replay horizon; the fixture uses 2160 hours.

The leader-leased scheduler runs every 15 minutes with at most four batches of 500 rows per pass in the supplied profile. Terminal tenant-approval triggers and the final tenant-deleted outbox history eventually prune after terminal delivery and the horizon; the independent audit archive is not deleted by this worker.

A manual bounded prune is available for an operator-approved maintenance action:

```sh
inari-server outbox prune --older-than 720h --batch 500
```

The JSON result reports deleted and skipped-active counts. Never reduce the horizon to make an urgent storage problem disappear without reviewing replay and recovery obligations.

## OpenFGA rebuild and verify

The full projection is rebuilt from current PostgreSQL, Keycloak, and domain-inventory state: every active and empty organization; pure organization/team memberships; all identity Policies, Roles, RoleBindings, and ResourcePolicies with active immutable versions; identity allow/deny relations; structural and organization/exact-cluster publication edges; selector/source/publication revisions; and confirmed ClusterAccessGrant inputs. Legacy role bundles, role IDs, resource-target grants, and catalog-visibility tables are not recovery inputs. Deleting/deleted organizations and deactivated direct-user bindings remain retracted.

Incremental handlers, dynamic reprojection, full rebuild, and per-org rebuild use the same pure compiler, organization projection lock, and revision fencing. Workers re-read desired state rather than trusting event payloads, recheck policy/selector/publication hashes before and after writes, retract before granting, and record desired/applied revisions only while their lock and snapshots remain valid. Initial startup readiness requires critical reconciliation to succeed; liveness remains process-only.

Use `authz verify` for a read-only comparison of the desired projection with the selected content-pinned OpenFGA model's relationships:

```sh
inari-server authz verify
```

A rebuild requires both a readable backup and verified writer shutdown:

1. Take and verify the required PostgreSQL/Keycloak/OpenFGA backups.
2. Scale every normal inari-server Deployment to zero and verify no REST/agent/worker writer endpoints remain. This writer shutdown is an operational gate, not authorization for the pre-SaaS destructive reset.
3. Run a uniquely named maintenance Job with `maintenance.operation=authz-rebuild`, `maintenance.confirmBackup=true`, and `maintenance.confirmWritersStopped=true` against the exact approved target.
4. Require `Verified=true` and a zero exit status. Any source, Keycloak, OpenFGA, selector, publication, membership, or managed-relationship mismatch fails the Job.
5. Verify a second organization is byte/equivalence unchanged during a per-org rebuild. Restore the desired replica count and verify composite readiness, fresh checks, agents, and idempotent event replay before ending recovery.

The Job uses the same pinned server image, external database/Keycloak/Redis secret references, restricted non-root security context, and no mounted service-account token. It starts no REST, agent, worker, or retention runtime.

Projection verification alone is not the complete live allow/deny/publication matrix. Run the canonical scenarios in `7K-Inari-inari-tests/scripts/e2e/stack/suite/testdata/iam/` after an empty-store rebuild and per-org rebuild, and prove agent reconnection and full RPO/RTO. Pending W2 default-policy mappings remain blockers, not skipped scenarios. The [pre-SaaS recreation runbook](recreate-pre-saas-iam.md) is a separate intentionally destructive procedure and is never an ordinary recovery shortcut.

## Post-GA authorization-model rollout

The pre-SaaS clean-slate exception expires at SaaS v1. Later model changes follow [expand/contract migrations](../ops/expand-contract-migrations.md) and do not use the recreation runbook.

1. **Expand additively.** Add the reviewed action/resource/relations while retaining every relation consumed by N replicas, maintenance Jobs, and rebuild workers. Generate, review, and pin the exact N+1 model/export before deployment.
2. **Deploy writers first.** Roll out projection/rebuild writers that can produce both the retained N relationships and the additive N+1 relationships. Verify desired/applied revisions and exact rebuild/verify before any consumer requires the new relation.
3. **Deploy PEP consumers second.** Older replicas continue using their pinned N model while newer replicas select N+1. Do not route models per organization; mixed availability is provided by compatible pinned release selection.
4. **Verify mixed N/N+1 behavior.** Run direct/inherited allow, default/explicit deny, publication/retraction, exact-cluster, selector, and sensitive fresh-check scenarios on both versions and across mixed replicas. A correlation error, missing relation, unexpected decision, or readiness regression stops the rollout.
5. **Verify recovery before advancing.** Run the canonical permission/publication matrix plus exact empty-store and per-org rebuild/verify. Record model digests, replica versions, scenario results, and reconciliation age. Failure stops advancement; compatible code/Git revert is the rollback mechanism.
6. **Contract separately.** Remove an old relation or change its semantics only in a separate reviewed maintenance change after every consumer, writer, maintenance Job, and rebuild path has stopped using it. Destructive relation removal is forbidden in an ordinary feature deployment.

The tabletop evidence for writer ordering, N/N+1 failure, recovery gates, and destructive-change rejection is documented in the [recreation runbook](recreate-pre-saas-iam.md#17-additive-rollout-tabletop-review-documentation-only) without claiming a live rollout.

## Production Keycloak and token checks

The production chart sets `keycloak.accessTokenLifespanSeconds: 300`, projects `accessTokenLifespan: 300` and explicit `access.token.lifespan: "300"` attributes for chart-managed clients, and preserves runtime-managed Organizations, groups and per-cluster clients during synchronization.

The server invokes recovery-owned `KeycloakAdmin.ValidateRealmSecurity(ctx, expectedSeconds)` with the configured value during production initial reconciliation and readiness. Missing, invalid or excessive realm/per-client values fail readiness. Actual JWT validation separately requires valid `iat`/`exp` with `exp-iat <= 300s`; exact issuer and audience checks remain unchanged. W6 must inspect actual issued server and kubeproxy tokens because configuration inspection alone does not prove issued-token behavior.

The ordinary inari-realm admin client uses the reviewed reduced-role set rather than blanket `realm-admin`. The pinned Keycloak 26.8.1 endpoint matrix showed that granular organization/user/client/group roles cover group administration; `manage-realm` is the minimum additional role only for backup partial-export, not blanket group administration. Forbidden `realm-admin`, impersonation, event-management and authorization-management grants are rejected.

The separate master-realm provisioner retains exactly `create-realm`. The production setup Job revokes Keycloak's default realm-role mappings and read-back fails if any other mapping remains. The recovery matrix proves writes to realms created by that provisioner succeed, while writes to the existing inari realm and master realm fail. Its administrative power over realms it creates is an explicit exception, not a grant to the normal server client. Exact issuer/audience checks and the configured/issued token bound of at most 300 seconds remain unchanged.

## Readiness and shutdown

Readiness requires PostgreSQL, OpenFGA reachability/model compatibility, successful initial critical reconciliation and, in production, realm security. `/healthz` remains process-only and never performs dependency or reconciliation work.

On termination the server stops agent admission, observes endpoint drain, cancels supervised background work, closes local agent streams/listeners, releases only still-owned fencing generations, waits for the outbox worker/runtime, then closes HTTP and database resources in that order. No new worker or listener may start after shutdown begins.

## Metrics and alerts

Production enables a PrometheusRule for oldest undelivered age, dead letters, failed replay, listener/session-renewal failures, stale authorization reconciliation and database-pool saturation. Metric labels are limited to registered handler names and fixed operation/result/reason/sync/component enums. Organization, cluster, user, command and event identifiers are never labels.

Useful families include `inari_outbox_delivery_*`, `inari_outbox_replay_events_total`, `inari_outbox_retention_events_total`, `inari_agent_session_*`, `inari_agent_command_*`, `inari_capability_*`, `inari_status_reports_total`, and `inari_authz_*`. Record replay output, delivery lag and recovery verification in the incident evidence rather than relying on a backlog gauge alone.
