# Operate adoption analytics

Use this guide for the organization and instance adoption read model and their implemented adoption/RICE APIs. [Server PR #326](https://github.com/7K-Inari/inari-server/pull/326) at `0aa933f` has Review/QA/CI green but remains **DRAFT and unmerged**; this guide does not claim a merged, deployed, or production-ready API. For service-health telemetry, see [Metrics, SLIs, and SLOs](metrics-and-slos.md). The two systems have different data, privacy, retention, and freshness contracts.

!!! warning "Aggregate product analytics only"

    Adoption APIs do not expose user identifiers, user activity timelines, raw audit payloads, or arbitrary queries. Do not add organization or user labels to OTel/Prometheus to imitate these views. No analytics backend or deployment is installed by this feature.

## Read organization and instance views

Select a rolling UTC window with `window=24h`, `7d`, or `30d`:

```text
GET /api/v1/tenants/{org}/adoption?window=24h
GET /api/v1/platform/adoption?window=24h
GET /api/v1/platform/adoption/organizations?window=24h&limit=25
```

Organization callers need `analytics.read` in an authorized organization. Inari-admin endpoints additionally accept only the platform `org_creator` permission. Admin per-organization pages use `nextCursor` and never provide a user drilldown.

Every rolling response includes exact start/end/asOf timestamps, last successful refresh, source watermark, coverage start, rule version, and refresh status. Current cluster registration/connectivity has a separate `observedAt`; recent agent activity also has its own exact window start.

Interpret states as follows:

| State | Meaning | Operator action |
| --- | --- | --- |
| `fresh` and `ok` | The complete source window and five-minute refresh are valid, with no repair applicable to the requested scope/window | Use the displayed value and numerator/denominator |
| Fresh zero | No qualifying activity in a fully covered population | Do not convert it into an SLI failure |
| `not_applicable` | Feature denominator is zero eligible organizations | Check lifecycle/plan eligibility, not activity |
| `unknown/source_history_unavailable` | Retained sources do not cover the requested window | Run only a bounded source-supported backfill; never invent history |
| `unknown/stale` | Last success or source watermark exceeds five minutes | Check the leader-leased runner, database, source cursors, and plan-limit evaluator |
| `unknown/actor_class_unknown` | Actor provenance is unknown for a qualifying source row affecting the requested window | Investigate authenticated actor provenance; never infer a human from a subject name or convert the gap to zero |
| `unknown/activity_recording_failed` | A recorded activity-coverage gap affects the requested window | Investigate the activity recorder and source coverage; do not treat the incomplete count as zero |
| `unknown/repair_pending` | A late fact created a repair scoped to an organization or instance and affected window | Allow the bounded repair to finish; unrelated organizations and non-overlapping windows are not invalidated by that repair |
| Refresh `error` | The latest refresh failed; last successful refresh and source watermark are preserved | Check the runner and database; do not treat the failed attempt as a new watermark or as zero activity |

Normal refresh incrementally adds and expires event-time bucket contributions and commits durable per-window checkpoints. It does not rebuild all rolling membership. A late fact triggers deterministic repair only for its recorded organization/instance/window scope, so only affected values become unknown. Do not manually edit aggregate rows.

A refresh error sets error state without advancing or clearing the last-success and source-watermark timestamps. Activity coverage gaps affect every overlapping window and leave non-overlapping windows unaffected. The curated HTTP activity sink and failure reporting implement this behavior and are validated in PR #326; that PR remains draft and unmerged.

`smallCohort=true` means one through four active users. The exact value is intentionally still visible. A zero or five-plus value has the flag false.

Active-user classification requires explicit authenticated human provenance. Unknown-provenance facts are quarantined and produce `unknown/actor_class_unknown`; operators must not reclassify them from subject names.

Trend fields compare both counts and feature rates with the immediately preceding equivalent UTC window. Count `absoluteChange` is a count delta; feature-rate `absoluteChangePercentagePoints` is expressed in percentage points. `zero_baseline` leaves relative percentage change null while preserving absolute change. Previous snapshots must have complete provenance and valid coverage, freshness, and repair state; a coverage gap in either the current or previous equivalent window also suppresses the trend. Missing, stale, or incomplete previous history makes the comparison unknown.

## Feature rates

The initial feature keys are `deployments`, `approvals`, and `fleet_rollouts`. Enabled/eligible, configured, and used are independent:

- Eligible organizations with no successful use produce numerator zero and 0%.
- Zero eligible organizations produces `not_applicable`.
- Plan-limit/source errors produce `unknown`, not zero.
- A deployment request or merged PR is not terminal successful use; the operation must be healthy, `Succeeded`, and carry operation identity and finish time.
- Approval rejection is still successful product use when the decision commits.
- Agent heartbeat, capability ingestion, status folding, and reconciliation do not activate an organization.

## RICE operation

The RICE HTTP APIs and the operations/authorization below are implemented and validated in PR #326 with bounded exact-owner queries and filter-bound cursors. PR #326 remains draft and unmerged; no merged or production-ready API is claimed.

Platform engineers create/edit drafts and refresh Reach with `analytics.rice.draft`. Organization managers edit Impact/Confidence/Effort and finalize with `analytics.rice.finalize`. Inari admins can administer organization and instance records through platform routes.

Always send the current `expectedRevision`. On `409 revision_conflict`, read the proposal again and review the other writer's revision before retrying. Do not retry blindly with the same expected revision.

Proposal-list and revision-list storage use bounded deterministic SQL keyset pagination with exact organization/instance ownership on every page. Revision queries bind both proposal identity and exact owner, preventing cursors or proposal IDs from crossing ownership scope.

Reach refresh uses the same fresh aggregate snapshots as adoption and records an immutable source query/version and evaluation time. If the aggregate is stale or incomplete, refresh fails; it never replaces a good snapshot with zero. Finalized proposals cannot be edited or reopened. Create a new proposal for corrections.

Revision history contains full values and Reach snapshots but no actor identity. Authorized audit-log readers can use the existing audit evidence for accountability.

## Bounded backfill and read-only verification

Run maintenance against an explicitly selected environment. Both commands require RFC3339 event-time bounds:

```sh
inari-server adoption backfill \
  --from 2026-01-01T00:00:00Z \
  --to 2026-02-01T00:00:00Z \
  --batch 100 --max-batches 20

inari-server adoption verify \
  --from 2026-01-01T00:00:00Z \
  --to 2026-02-01T00:00:00Z \
  --batch 100 --max-batches 20
```

Optional `--org` accepts a stable organization ID for a bounded organization backfill. Batch must be 1–500; the range cannot exceed 13 calendar months. Resume an incomplete bounded run rather than using an unbounded selector.

Backfill output reports batches, newly inserted canonical facts, mismatches, and completion. Read-only `verify` detects missing, altered, and extra canonical facts; missing represented aggregate rows; rolling-snapshot and de-identified daily organization/feature aggregate drift; and `complete`/`coverage_start` provenance drift. Detail older than the retention floor is not treated as missing corruption and is not used to recompute incomplete numeric windows; provenance checks still run. Historical organization checks use represented rows, while current checkpoints also account for organization creation time. It does not write facts, buckets, or aggregates; advance source cursors; publish coverage; or restore a mismatch. A nonzero `Mismatches` value means one or more of those source/canonical/projection comparisons differ; investigate before running backfill.

If retained audit/outbox history begins after the requested start, the corresponding API window remains `source_history_unavailable`. Backfill does not create older DORA or adoption history.

## Retention and recovery

- User/login/detail facts, event-time buckets, membership detail, and rolling snapshots: at least 35 days. The persisted detail floor invalidates rolling/feature windows whose start precedes retained detail; live membership checkpoints are not discarded by bounded retention.
- De-identified daily organization and feature aggregates: current UTC month plus the preceding 12 calendar months.
- RICE proposals, revisions, and Reach snapshots: record lifetime; organization deletion ends organization record lifetime.
- DORA: existing policy and reviewed evidence only.

`INARI_ADOPTION_REFRESH_INTERVAL` defaults to one minute and cannot exceed five minutes. `INARI_ADOPTION_BATCH` defaults to 500 and must be 1–500. `INARI_ADOPTION_DETAIL_RETENTION` defaults to 35 days and cannot be lower.

RICE tables are authoritative backup data. Adoption facts and aggregates are projections rebuildable only from retained source history. Offline migration/rebuild tests do not replace backup/restore, HA, scale, RTO, or production evidence.

## Offline scale validation

The separately runnable synthetic harness checks bounded audit/outbox backfill, five-minute aggregation, fixed reads, late/duplicate/unknown handling, retention, and immutable RICE Reach against a documented dataset and environment:

```sh
ADOPTION_SCALE_PROFILE=smoke-v1 scripts/adoption-scale.sh
ADOPTION_SCALE_PROFILE=million-v1 scripts/adoption-scale.sh
```

Run it only from `inari-server` in a disposable Docker environment. It never reuses the application database and removes only its own run-labelled container. See [Validate adoption scale and lifecycle offline](../ops/adoption-scale-validation.md) for prerequisites, budgets, evidence schema, failure cleanup, and actual results. Smoke is not scale acceptance; neither profile is live, production, HA, DR, or RTO evidence.

## DORA presentation

`GET .../adoption/dora?month=YYYY-MM` uses exact UTC calendar-month boundaries and the existing five definitions. The current implementation has no reviewed machine-readable result source and returns `unknown/no_reviewed_result` with null values. Do not treat this as zero deployments, zero failures, an estimate, or a real-time calculation. A real reviewed source or manual-import contract requires separate approval.
