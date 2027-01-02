# Validate adoption scale and lifecycle offline

Use this runbook for the separately runnable, synthetic adoption/RICE scale harness in `inari-server`. It validates the fixed audit-first read model and RICE persistence; it is not a deployment, production load test, HA/DR exercise, or production-readiness assessment.

!!! warning "Dataset- and environment-specific evidence only"

    A PASS applies only to the recorded synthetic shape, source revision, PostgreSQL image, resource limits, and host environment. Do not extrapolate to billion-fact or linear scalability. Live server/UI/OIDC/OpenFGA integration, production deployment, HA, DR, RTO, backup/restore, and actual reviewed DORA values remain separate and `NOT_RUN` unless independently authorized and executed.

## Profiles

- `million-v1`: acceptance-eligible only after at least 1,000,000 unique canonical facts are produced through the real `audit_hot`/`audit_archive`/`outbox` bounded backfill path, every semantic check passes, evidence validates, and cleanup succeeds.
- `smoke-v1`: reduced mechanics check. It sets `acceptanceEligible=false` and can never satisfy million-fact acceptance even if its status is `PASS`.

The million-v1 fixture is deterministic under seed `4d335731`:

| Dimension | Shape |
| --- | --- |
| Audit-first facts | 1,000,000: 600,000 general human writes, 100,000 approval decisions, 200,000 terminal deployment operations, and 100,000 completed fleet rollouts |
| Arrival | 950,000 initial, 30,000 late closed-window facts, and 20,000 arrivals across ten five-minute buckets |
| Organization skew | 20 high-volume, 60 medium, 16 low-volume, and four semantic-cohort organizations; two additional non-active lifecycle sentinels |
| Actors | 10,000 current distinct actors; current organization-actor pairs sum to 13,000, so organization counts cannot be summed into the instance distinct total |
| Cohorts | Exact 0/1/4/5 active-user sentinels; 1 and 4 remain visible with `smallCohort=true` |
| Clusters | 200 registered plus pending/decommissioned exclusions; expected registered/connected/recent/managed values are 200/140/160/200 before fault injection |
| Narrow facts | Separate 50,000 curated reads and 50,000 logins. Reads cover all six approved operations with 40,000 current/10,000 previous; logins never activate users |
| Duplicates | 50,000 audit hot/archive duplicates plus 20,000 bounded outbox replay attempts; zero new facts on replay |
| Unknown attribution | 10,000 unknown-actor-class rows create gaps, not facts or zeros; affected organization and instance values become `unknown/actor_class_unknown` |
| Negative controls | 10,000 excluded attempts/source rows across unapproved reads/polling, token refresh, machine reads, impersonated writes, and heartbeat/status/generic audit |

Synthetic identifiers stay inside the disposable database. Evidence records aggregate counts and hashes, not actor subjects, user timelines, raw audit payloads, or credentials.

## Prerequisites

- Linux x86_64, Bash, Docker with cgroup CPU/memory limits, standard coreutils/awk/sed/grep, and the Go toolchain selected by `inari-server/go.mod`.
- At least four available vCPUs, 8 GiB available RAM, and 20 GiB free SSD-class storage. Avoid unrelated load during the run.
- Network access only for cold Go-module or PostgreSQL-image downloads. No Keycloak, OpenFGA, Redis, UI, Kubernetes cluster, cloud credential, jq, or GNU time is required.
- Permission to create and remove the exact disposable Docker container owned by the run.

The runner uses PostgreSQL 16-alpine, records its resolved digest, limits the container to 2 CPUs and 3 GiB, and runs Go with `GOMAXPROCS=2` and `GOMEMLIMIT=1536MiB`. Shared/virtualized storage is disclosed in evidence.

## Run

From a clean, committed `inari-server` checkout:

```sh
ADOPTION_SCALE_PROFILE=million-v1 \
ADOPTION_SCALE_OUTPUT_DIR=/absolute/disposable/evidence/path \
scripts/adoption-scale.sh
```

For mechanics only:

```sh
ADOPTION_SCALE_PROFILE=smoke-v1 scripts/adoption-scale.sh
```

The script creates a unique run-labelled container and generated DSN with database prefix `inari_adoption_scale_`. It never reads `INARI_DATABASE_URL`, accepts an arbitrary external DSN, drops an existing database, or runs Docker prune. Direct `go test` without the generated DSN, confirmation, output directory, and database-prefix guard fails closed.

The evidence directory must be new or empty; the runner refuses stale or mixed artifacts without deleting them. Docker stats, cleanup metadata, and finalization are bound to the current run ID and profile. One outer watchdog allows 179 minutes for setup/work and reserves one final minute for trapped cleanup, giving a hard 180-minute setup-through-cleanup cap; inner phase budgets still apply. Other running scale containers are recorded in `environment.workloadIsolation`, and million-v1 rejects them rather than presenting a controlled-result PASS.

Default output is `inari-server/artifacts/adoption-scale/<run-id>/`, which is ignored by Git. The full profile executes the equivalent of:

```sh
go test -tags='integration adoption_scale' -count=1 -run '^TestAdoptionMillionFactLifecycle$' ./internal/adoption
go test -tags='integration adoption_scale' -count=1 -run '^TestRiceReachSnapshotScaleLifecycle$' ./internal/rice
```

Ordinary `go test ./...`, `go test -tags=integration ./...`, and required PR CI do not include `adoption_scale`.

## Lifecycle gates

1. Validate the empty disposable database and canonical migration.
2. Seed current state/configuration, initial audit/outbox sources, archive duplicates, narrow facts/receipts, and negative controls.
3. Resume bounded backfill with batch 500 and explicit per-invocation/global batch limits.
4. Publish previous/current rolling, feature, daily, and freshness rows.
5. Check exact distinct users, organization pairs, cluster states, features, trends, cohorts, DORA null/unknown behavior, response privacy, and no source-table scans from fixed reads.
6. Measure real Service/Huma/SQL reads with deterministic offline authorization test doubles. Network/TLS/OIDC/OpenFGA latency is excluded.
7. Verify exact stale/unknown current and previous metric/trend semantics, late repair, an explicit bounded 20,000-row outbox replay with zero new facts (200 for smoke), ten incremental add/expire passes, and sanitized unknown-response hashes.
8. Require read-only `Verify` to report zero mismatches and leave row counts and deterministic ordered content hashes unchanged for all 14 mutable adoption tables: event receipts, activity facts/buckets, window members/presence/state, repair windows, coverage gaps, rolling/feature aggregates, org/feature daily rows, ingest cursors, and refresh state.
9. Only after unknown verification, reset exactly the manifest-listed synthetic unknown source/gap rows. This is disposable-fixture reset, not production recovery or an attribution heuristic.
10. Establish fresh `C_RICE` with complete coverage and independently derive all six organization/instance Reach values from canonical facts.
11. Create six real RICE drafts, prove stale/evaluator failures cannot mutate Reach/revision/audit state, score/finalize them, then run retention and compare all Reach/revision bytes before/after.
12. Derive and assert survival of every fixture key for the current and previous 12 complete months: 1,300 organization daily rows, 3,939 organization/instance feature daily rows, and 403 exact-month-cutoff rows. Any missing retained row or surviving expired row is FAIL.
13. Validate the complete 21-phase catalog and evidence schema, hash every required artifact, remove the exact container, and apply resource/cleanup budgets.

RICE's 18 post-verification audit rows remain un-ingested because no subsequent backfill runs; they cannot alter the verified million-fact count.

## Offline acceptance budgets

These are M3W1 test gates, not production SLOs.

| Measure | Budget |
| --- | --- |
| Initial bounded backfill / full read-only verify | Each ≤30 minutes; batch=500; no unbounded selector |
| Initial previous/current refresh | Each ≤5 minutes |
| Ten incremental passes | p95 ≤60s, p99/max ≤120s, every pass <5 minutes |
| Organization and instance adoption reads | p95 ≤250ms, p99 ≤500ms |
| Admin organization page at limit=100 | p95 ≤500ms, p99 ≤750ms |
| DORA/RICE fixed reads | p95 ≤250ms, p99 ≤500ms |
| Go process | Peak RSS ≤2 GiB; no OOM |
| PostgreSQL | One-second sampled peak ≤2.5 GiB; 3 GiB hard limit; no OOM/restart |
| Combined measured memory | Go peak plus PostgreSQL sampled peak ≤4.5 GiB |
| Database storage | `pg_database_size` ≤8 GiB at every checkpoint; ≥20 GiB free at preflight |
| Product retention | ≤5 minutes for the seeded cleanup set; exact boundaries and RICE retained |
| Environment teardown | ≤60 seconds and zero residual run-labelled containers |

A correctness/privacy failure is FAIL even when latency budgets pass. A missing required measurement is INCOMPLETE/NOT_RUN, not PASS. PostgreSQL deletion does not guarantee immediate OS space return, so logical row/boundary checks are authoritative rather than requiring `pg_database_size` to shrink.

## Evidence

`run.json` validates against `internal/adoption/scaletest/adoption-scale-evidence-v1.schema.json`. All 21 required phases are present from the start; skipped phases are `NOT_RUN`, and every attempted phase records real bounds plus `metricsRecorded`, batches/max-batches, input/output rows, and duplicate rows. `PASS` requires every phase and semantic check to pass, including measured archive/outbox duplicate totals and retained daily boundaries.

The required artifact catalog is `run.json`, `adoption.log`, `rice.log`, `docker-stats.jsonl`, `cleanup.json`, `postgres.log`, `postgres-inspect.json`, and `storage-checkpoints.json`. `run.json` indexes and hashes the seven supporting artifacts; `SHA256SUMS` covers those seven plus `run.json` itself. Finalization fails on any missing, additional, malformed, unreadable, or mismatched required entry. `container.id` and `finalizer.log` are auxiliary diagnostics, not substitutes for the required catalog.

Required evidence sections also cover source revision/clean state, environment/image digest/limits and concurrent workload, dataset/manifest hashes, sanitized unknown-response hashes, semantic checks, latency distributions, memory/storage/WAL measurements, retention and container cleanup, limitations, and artifact hashes. A smoke result is labelled `SMOKE` by profile and `acceptanceEligible=false`; its actual curated-read totals are 400 current plus 100 previous (500 total), and its duplicate totals are 500 archive plus 200 outbox attempts.

## Failure cleanup

The runner traps `EXIT`, `INT`, and `TERM`, stops its own stats process, saves PostgreSQL diagnostics, removes only the exact container ID it created, and checks the unique run label has zero residual containers. Product-retention failure does not skip environment cleanup.

`ADOPTION_SCALE_KEEP_CONTAINER=1` is an explicit debugging exception. A retained container leaves a residual run-labelled resource, so cleanup and the overall run are `FAIL`/non-passing; the runner prints the exact ID and `docker rm -f <id>` command. Do not use wildcard container deletion, `docker system prune`, or volume prune. Remove any retained debug container before starting a clean evidence run.

Do not retry until a correctness mismatch disappears. Preserve the failing manifest/log/measurement and use a new run ID for each attempt.

## Operational QA

Run `scripts/adoption-scale-qa.sh` from `inari-server` for focused smoke-only failure injection. It first proves that any nondefault million-v1 watchdog duration is rejected before container creation, including a longer 180-minute override. For smoke, it uses a 45-second `ADOPTION_SCALE_WATCHDOG_WORK` expiry with a 30-second `ADOPTION_SCALE_WATCHDOG_KILL_AFTER` grace period and requires GNU timeout status `124`, watchdog-consistent incomplete phases, non-passing evidence, and exact-ID trapped cleanup. It then runs a complete smoke with `ADOPTION_SCALE_KEEP_CONTAINER=1`, requires all 20 functional product phases to pass with only `cleanup-container-budget` failing, checks residual `1` plus the exact retained-container ID/removal instructions, validates artifact hashes, and removes that exact container during teardown. Any unrelated adoption/RICE failure fails the QA script. Every run uses a unique disposable container and output directory; no million-v1 run or 179-minute wait is involved. The default 179-minute work plus 60-second cleanup watchdog is unchanged and recorded in evidence, and test-only duration overrides must not be used for acceptance evidence.

## Recorded M3W1 evidence

| Check | Disposition | Evidence |
| --- | --- | --- |
| Exact generator, six-read schedule, negative controls, evidence schema/privacy | PASS | Fast `internal/adoption/scaletest` tests; full generator proves 1,000,000 facts, 10,000 current actors versus 13,000 pairs, exact cohorts, and 200 managed clusters |
| Late historical feature repair, before fix | FAIL reproduced | `artifacts/adoption-scale/smoke-debug/`; run.json SHA-256 `b61c7f19458a97a6335ce2595105d1776fce7301e0c1c5d22d3c84746736be04`; 450 verify mismatches from historical feature rows |
| Late historical feature repair, after fix | PASS | Production-fix commit `3cad68f`; focused organization/instance, three-feature, multi-checkpoint, trend/daily/replay/isolation regression plus full adoption unit/integration/race suites |
| RICE real HTTP success status, before fix | FAIL reproduced | `artifacts/adoption-scale/smoke-prod-fix/`; run.json SHA-256 `1ac750eb47106a154d750b5999d5f1d15a027f32f0a54eb68b2a3e39fb10bb46`; `failedPhase=rice-fixed-read-latency`, `WriteHeader(0)` |
| RICE real HTTP success status, after fix | PASS | Production-fix commit `86053fb`; all ten affected operations return 200, creates remain 201, list/revisions controls pass, RICE unit/integration/race suites pass |
| Complete smoke lifecycle | PASS, smoke only | `artifacts/adoption-scale/smoke-green3/run.json`; SHA-256 `62ce21563a99b4f11768918d6a42bea7d7c78be9e3430c4b7c57fcff8ed50f59`; 10,000 audit-first facts, resource/cleanup gates green, zero residual containers |
| Million-v1 first attempt (`million-da93278`) | INCOMPLETE | External tool limit sent SIGKILL after 600 seconds during initial backfill; only seed phases had completed. This is not a correctness or budget verdict. The exact run-labelled residual container was removed after label verification. |
| Million-v1 retry (`million-retry1`) | INCOMPLETE | Go's default 10-minute test alarm stopped initial backfill because the wrapper omitted `-timeout`; cleanup removed the container. This is not a correctness verdict. The harness was corrected to use explicit 170m/60m Go timeouts. |
| Revised-harness smoke (`smoke-budgets`) | PASS, smoke only | Full lifecycle passed after timeout/phase-budget corrections; corresponding harness revision committed as `051b080` |
| Review-remediation smoke (`smoke-review-closure2`) | PASS, smoke only | `run.json` SHA-256 `01997eed03c324a2fd750779e0f60277ae47f55838ca0cc3559b334dc3796b87`; all 21 phases measured and passing, 500+200 actual duplicate attempts, 403 retained daily boundary rows, complete artifact index, zero residual containers. The evidence records `cleanTree=false` and one pre-existing scale container, so this is concurrent-workload mechanics evidence only. |
| Clean-head remediation smoke attempt (`smoke-review-closure3`) | INCOMPLETE | `run.json` SHA-256 `94b26f236aba17cfb8bc57f1613f61fd576acc1801ab6378b61314f1785b2d1a`; clean source `7a7b23f`. Adoption through `clean-rice-checkpoint` passed before external interruption; RICE, retention, finalization, and acceptance were not completed. The exact residual container was removed; no PASS was inferred and no rerun was started. |
| Million-v1 acceptance run (`million-051b080`) | **FAIL — backfill budget; later phases NOT_RUN** | `artifacts/adoption-scale/million-051b080/run.json`; SHA-256 `eff22d281ac389e5442fe370995a178025538c6d069885eafafda6c6f2dc07eb`; committed source `051b0800bfb14a23bcb2df5f4a625d60665be2e7`, clean at start. Bounded initial backfill produced 950,000 facts but took 6,952,740ms (1h55m52.740), exceeding the 30-minute gate. Aggregation/read/RICE/retention acceptance did not execute. `cleanup.json` reports PASS in 2,456ms with zero residual containers. Final resource/artifact indexing is incomplete; no memory/storage PASS is inferred. |
| Live integrated UI/OIDC/OpenFGA | NOT_RUN | Separate M3W2 authorization and topology required |
| Production/deployment/HA/DR/RTO/backup/restore | NOT_RUN | No environment or authorization; no claim made |
| Actual reviewed DORA values | NOT_RUN / unavailable | No reviewed machine-readable source; APIs remain `unknown/no_reviewed_result` with five null metrics |

M3W1 million acceptance is **NOT_PASSED**. M3W2 remains blocked on acceptable M3W1 scale evidence even if a task dependency or task state appears completed; task state alone does not activate it. Any backfill performance optimization requires a new production performance specification, explicit user/coordinator scope approval, and separately authorized implementation. The failed budget is preserved rather than relabelled, and no scale, resource, production, HA/DR/RTO, or readiness verdict follows from smoke or the failed million run.
