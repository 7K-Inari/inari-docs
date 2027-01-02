# Adoption analytics and RICE architecture

**Status:** M2 backend implementation; offline verification evidence is owned by the implementation PR<br>
**Scope:** organization and instance product adoption, reviewed monthly DORA presentation, and versioned RICE proposals

This document describes the audit-first product-analytics read model in `inari-server`. It is separate from the [service metrics and SLO catalog](../operator-guide/metrics-and-slos.md). It does not add organization, tenant, user, cluster, or resource labels to OTel/Prometheus, export tenant-agent telemetry, deploy an analytics backend, or make a production-readiness claim.

The console remains a separately reviewed UI/UX route. Backend implementation does not approve or implement `inari-ui` changes.

## 1. Source and ownership boundary

The read model uses authoritative server records first:

| Source | Analytics use | Important exclusion |
| --- | --- | --- |
| `audit_events` and `audit_archive` | Reviewed committed writes with explicit authenticated human provenance and explicitly registered managed operations | Generic machine-audit ingestion, automation impersonation, agents, health/status, unknown actions, and unknown actor provenance do not create active users |
| `outbox` | Terminal successful deployment, registration, rollout, and platform-resource operation payloads | Intermediate requests, PR merges, continuous status, and health checks are not terminal adoption |
| `organizations`, `clusters`, `agent_sessions` | Current lifecycle eligibility, registration, connectivity, and recent agent activity | Heartbeats never make a user or organization active |
| `tenant_git_repos`, `approval_config`, `cluster_sets` | Current feature configuration | Configuration is not successful use |
| Plan-limit evaluator | Current organization feature eligibility | Evaluation failure is `unknown`, never zero |
| Narrow server activity recorder | The six approved catalog/template reads | Every other GET is excluded |
| `login-event-v1` receipt | Login count only, with server actor/org/time and UUID idempotency | Login is not active-user activity and token refresh is not login |

Attribution uses event-time organization/workflow ownership and records source plus `adoption-rules-v1`. Names, membership, raw resource payloads, and heuristic organization inference are not used. A fact contains only the internal actor subject when required for exact distinct counting, optional bounded feature/cluster ownership, event and receipt times, and provenance.

Actor classification requires explicit authenticated human provenance. Subject-name patterns are never used to infer a human or automation actor. Unknown provenance quarantines the fact and makes affected values `unknown/actor_class_unknown`; it is neither counted as activity nor silently treated as inactivity. The curated HTTP activity sink implements this behavior and is covered by the PR2 validation status below; that PR remains draft and unmerged.

## 2. Read model and aggregation

Canonical `adoption_activity_facts` are inserted idempotently by stable source keys. Five-minute `adoption_activity_buckets` collapse repeated user/cluster presence while retaining exact login counts. Hot-to-archive audit movement and outbox redelivery therefore cannot double count activity.

The leader-leased refresh runner runs every minute by default:

1. Ingest bounded audit hot/archive and outbox batches using transactional cursors.
2. Incrementally add and expire canonical event-time bucket contributions, committing durable per-window checkpoints for organization and independent instance rolling membership.
3. Publish 24-hour, 7-day, and 30-day organization and instance snapshots.
4. Evaluate feature eligibility/configuration and publish feature snapshots.
5. Publish de-identified current UTC-day organization and feature aggregates.

Normal refresh is incremental; it does not rebuild rolling membership from all canonical buckets. Durable per-window checkpoints make interrupted add/expire processing resumable and idempotent.

A complete bounded source pass establishes `coverage_start`. APIs require source coverage, a successful refresh, no pending repair applicable to the requested scope/window, and last-success/source-watermark age no greater than five minutes. Late and out-of-order facts create repair records scoped to organization or instance and to the affected window. Only values in those scopes and overlapping windows become `unknown/repair_pending`; the late fact does not by itself invalidate unrelated organizations or non-overlapping windows. Deterministic repair rebuilds only the affected canonical projection.

Refresh errors set the refresh error state while preserving the last successful refresh and source watermark. They neither advance those timestamps nor erase the last-success metadata used for freshness decisions. Activity coverage gaps make every overlapping window `unknown`, never a fresh zero; non-overlapping windows are not invalidated by the gap. The curated HTTP activity sink and failure reporting implement this behavior and are covered by the PR2 validation status below; that PR remains draft and unmerged.

Current registration/connectivity/recent-agent activity is queried at request time and carries a separate `observedAt`. Request handling does not scan audit history.

## 3. Exact adoption definitions

- Windows are elapsed UTC durations with half-open `[start,end)` boundaries: 24 hours, 168 hours, and 720 hours. Rolling `asOf` is a five-minute UTC boundary.
- An active user is a distinct authenticated subject with a reviewed successful write or one of `listCatalog`, `getCatalogItem`, `getSourceCatalogItem`, `listTemplates`, `getTemplate`, and `getSourceTemplate`. Token refresh, polling, automation, denied/failed actions, and logins do not count.
- A multi-organization user counts once in each organization where active and once in the independent instance total. Organization counts are never summed into instance unique users.
- An active organization has an active user or a successful attributed managed operation. Continuous reconciliation and health checks do not count.
- Registered, currently connected, recently active, and actively managed clusters are separate states. Actively managed requires a successful managed operation in the selected window.
- `smallCohort` is exactly `0 < activeUsers < 5`. Values remain visible; the flag is false at zero or five and above.
- Trends compare the immediately preceding equivalent UTC window for both counts and feature rates. Count `absoluteChange` is a count delta; feature-rate `absoluteChangePercentagePoints` is expressed in percentage points, not as a relative percentage. Relative change is unavailable for a zero baseline. A previous snapshot is eligible only when its provenance is complete and its source coverage, freshness, and repair state are valid; a coverage gap in either the current or previous equivalent window also makes the comparison `unknown`. Missing, stale, or incomplete history makes the comparison `unknown`.

The initial feature registry is deliberately limited to sources with reliable semantics:

| Feature | Eligible organizations | Configured | Successful use |
| --- | --- | --- | --- |
| `deployments` | Every lifecycle-active organization | Tenant Git repository exists | Terminal healthy `Succeeded` deployment with operation ID and finish time |
| `approvals` | Lifecycle-active and plan gate enabled | Approval configuration exists | Committed approval or rejection decision |
| `fleet_rollouts` | Lifecycle-active and plan gate enabled | Cluster set exists | Committed completed rollout |

For each feature, `rate = using eligible organizations / eligible organizations`. Eligible organizations with no use produce 0%; zero eligible organizations produces `not_applicable`; stale, missing, or unevaluable sources produce `unknown`. Enabled, configured, and used remain separate fields.

## 4. Authorized API contracts

The fixed routes below, curated HTTP activity sink, and strict login/concurrent-rate-limit behavior are implemented in [server PR #326](https://github.com/7K-Inari/inari-server/pull/326) at `0aa933f859a0417e5574e9f06e9f6e9ad7a081ea`. Independent Review and QA are green. All eight required CI jobs pass: lint/actionlint, unit tests, race-enabled critical integration, core-services/modules-a/modules-b integration, image build/entrypoint checks, and OpenAPI/ModelV2 export. CI JUnit records 90 adoption and 14 RICE integration tests with zero failures.

PR #326 remains **DRAFT and unmerged**. This validation status does not claim that the API is merged, deployed, production-ready, or scale-ready. The million-fact benchmark remains **NOT_RUN**, and all DORA/UI/evidence limits below remain unchanged.

Organization routes:

- `GET /api/v1/tenants/{org}/adoption?window=24h|7d|30d`
- `GET /api/v1/tenants/{org}/adoption/dora?month=YYYY-MM`
- `POST /api/v1/tenants/{org}/adoption/activity-events/login`
- Organization RICE collection/item, Reach, scores, finalize, and revisions routes under `/api/v1/tenants/{org}/rice-proposals`.

Inari-admin routes:

- `GET /api/v1/platform/adoption?window=...`
- `GET /api/v1/platform/adoption/organizations?window=...&cursor=...&limit=...`
- `GET /api/v1/platform/adoption/dora?month=YYYY-MM`
- Instance and global RICE administration under `/api/v1/platform/rice-proposals`.

Organization calls require membership and the appropriate ModelV2 semantic action: `analytics.read`, `analytics.rice.draft`, or `analytics.rice.finalize`. The built-in Org Admin and Platform Engineer bundles receive read/draft; only Org Admin receives finalize by default. Inari admins use the separate `platform:inari` `org_creator` override. Organization permission never grants platform scope.

Responses expose fixed aggregates, exact windows, numerator/denominator, rule/query version, and freshness. They never expose actor subjects, user identifiers, user activity timelines, raw audit payloads, or arbitrary BI queries. Lists use bounded deterministic keyset pagination.

## 5. RICE records and immutable Reach

A proposal is organization- or instance-scoped and has a complete immutable revision for every create, metadata edit, Reach refresh, manual-score edit, and finalization. Each successful mutation updates the current head with `expectedRevision` compare-and-swap and writes the existing audit event in the same PostgreSQL transaction. A concurrent writer at the same revision receives `409 revision_conflict`; failed mutations append neither a revision nor an audit event.

Proposal-list and revision-list storage use bounded deterministic SQL keyset pagination and exact organization/instance ownership predicates on every page. Revision queries bind both proposal identity and its exact owner, so a cursor or proposal ID cannot cross ownership scope. The RICE HTTP API and these query contracts are implemented and included in the PR2 validation status above; PR #326 remains draft and unmerged.

Reach populations are active users, active organizations, or actively managed clusters in a selected rolling UTC window. Every snapshot stores population, scope, exact boundaries, value, source query/version, aggregate `asOf`, evaluation time, and rule version. Stale or incomplete aggregates cannot refresh Reach to zero.

Manual values are:

- Impact: `0.25`, `0.5`, `1`, `2`, or `3`.
- Confidence: integer percentage 0–100.
- Effort: 0.01–1000 person-months, at most two decimals.

`score = Reach * Impact * (Confidence/100) / Effort`, rounded half-up to six decimals. Finalization requires Reach and all manual scores. Finalized records are immutable, have no reopen/delete API, and corrections require a new proposal. History responses contain no actor identity.

## 6. Backfill, verification, and retention

`adoption backfill` requires explicit RFC3339 bounds, a batch of 1–500, and bounded batch count. Its maximum range is 13 calendar months. Facts and source checkpoints commit atomically; replay is idempotent. `adoption verify` is read-only and ignores durable write cursors. It detects missing, altered, and extra canonical facts; missing represented aggregate rows; rolling-snapshot and de-identified daily organization/feature aggregate drift; and `complete`/`coverage_start` provenance drift. Detail older than the persisted retention floor is excluded from fact expectations and numeric recomputation rather than reported as corruption; completeness/provenance checks still apply. Historical organization expectations use represented rows, with creation-time-filtered lifecycle checks at current checkpoints, and instance active organizations are compared with same-window organization rows. Verification reports mismatches without restoring facts or aggregates, advancing checkpoints, or publishing coverage.

Actor/login/detail facts, five-minute buckets, internal membership, and rolling snapshots retain at least 35 days. The exact cutoff boundary is retained. The persisted detail-retention floor marks any rolling/feature window whose start precedes retained detail as incomplete, so a historical repair cannot mark a truncated recomputation complete. Live bucket-presence/membership checkpoints are preserved during bounded retention. De-identified daily organization/feature aggregates retain the current UTC month plus the preceding 12 calendar months. RICE revisions and Reach snapshots live for record lifetime; organization deletion ends organization record lifetime through approved cascades.

Audit hot/archive/outbox retention remains independently operator-owned. Backfill cannot reconstruct missing source history and reports it as `unknown` rather than inventing zeros.

## 7. DORA and evidence limits

The five existing [DORA definitions](../ops/dora-metrics.md) and UTC calendar-month windows are unchanged. There is no persisted reviewed machine-readable DORA result source in the current workspace. Both organization and instance APIs therefore return `unknown/no_reviewed_result` with null metric values. No deployment/adoption fact is repurposed as DORA evidence, no organization attribution is inferred, and no collector or real-time recomputation exists.

Offline unit, integration, race, OpenAPI, and migration checks do not resolve the M1 limitations: W3 server QA remains explicitly waived, and live load/fleet/HA/RTO/backend/production/DR evidence remains owned by the existing evidence documents. This architecture grants no production, HA, scale, or recovery verdict.

For the deterministic synthetic million-fact harness, environment-specific budgets, executed-versus-`NOT_RUN` evidence, and cleanup procedure, see [Validate adoption scale and lifecycle offline](../ops/adoption-scale-validation.md). Its smoke and scale profiles do not change these limits.
