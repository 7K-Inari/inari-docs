# Operate adoption analytics

Use this guide for the organization and instance adoption read model, RICE records, and their fixed APIs. For service-health telemetry, see [Metrics, SLIs, and SLOs](metrics-and-slos.md). The two systems have different data, privacy, retention, and freshness contracts.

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
| `fresh` and `ok` | The complete source window and five-minute refresh are valid | Use the displayed value and numerator/denominator |
| Fresh zero | No qualifying activity in a fully covered population | Do not convert it into an SLI failure |
| `not_applicable` | Feature denominator is zero eligible organizations | Check lifecycle/plan eligibility, not activity |
| `unknown/source_history_unavailable` | Retained sources do not cover the requested window | Run only a bounded source-supported backfill; never invent history |
| `unknown/stale` | Last success or source watermark exceeds five minutes | Check the leader-leased runner, database, source cursors, and plan-limit evaluator |
| `unknown/repair_pending` | A late fact requires deterministic projection repair | Allow the bounded refresh to finish; do not manually edit aggregate rows |

`smallCohort=true` means one through four active users. The exact value is intentionally still visible. A zero or five-plus value has the flag false.

Trend fields refer to the immediately preceding equivalent UTC window. `zero_baseline` leaves relative percentage change null while preserving absolute change. Missing or stale previous history makes the comparison unknown.

## Feature rates

The initial feature keys are `deployments`, `approvals`, and `fleet_rollouts`. Enabled/eligible, configured, and used are independent:

- Eligible organizations with no successful use produce numerator zero and 0%.
- Zero eligible organizations produces `not_applicable`.
- Plan-limit/source errors produce `unknown`, not zero.
- A deployment request or merged PR is not terminal successful use; the operation must be healthy, `Succeeded`, and carry operation identity and finish time.
- Approval rejection is still successful product use when the decision commits.
- Agent heartbeat, capability ingestion, status folding, and reconciliation do not activate an organization.

## RICE operation

Platform engineers create/edit drafts and refresh Reach with `analytics.rice.draft`. Organization managers edit Impact/Confidence/Effort and finalize with `analytics.rice.finalize`. Inari admins can administer organization and instance records through platform routes.

Always send the current `expectedRevision`. On `409 revision_conflict`, read the proposal again and review the other writer's revision before retrying. Do not retry blindly with the same expected revision.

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

Backfill output reports batches, newly inserted canonical facts, mismatches, and completion. `verify` does not write facts/buckets, advance source cursors, publish coverage, or restore a mismatch. A nonzero `Mismatches` value means the retained sources and canonical projection differ; investigate before running backfill.

If retained audit/outbox history begins after the requested start, the corresponding API window remains `source_history_unavailable`. Backfill does not create older DORA or adoption history.

## Retention and recovery

- User/login/detail facts, event-time buckets, membership detail, and rolling snapshots: at least 35 days.
- De-identified daily organization and feature aggregates: current UTC month plus the preceding 12 calendar months.
- RICE proposals, revisions, and Reach snapshots: record lifetime; organization deletion ends organization record lifetime.
- DORA: existing policy and reviewed evidence only.

`INARI_ADOPTION_REFRESH_INTERVAL` defaults to one minute and cannot exceed five minutes. `INARI_ADOPTION_BATCH` defaults to 500 and must be 1–500. `INARI_ADOPTION_DETAIL_RETENTION` defaults to 35 days and cannot be lower.

RICE tables are authoritative backup data. Adoption facts and aggregates are projections rebuildable only from retained source history. Offline migration/rebuild tests do not replace backup/restore, HA, scale, RTO, or production evidence.

## DORA presentation

`GET .../adoption/dora?month=YYYY-MM` uses exact UTC calendar-month boundaries and the existing five definitions. The current implementation has no reviewed machine-readable result source and returns `unknown/no_reviewed_result` with null values. Do not treat this as zero deployments, zero failures, an estimate, or a real-time calculation. A real reviewed source or manual-import contract requires separate approval.
