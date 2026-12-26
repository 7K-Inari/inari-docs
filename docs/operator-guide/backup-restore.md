# Backup & restore (DR runbook)

The selected production recovery objectives are **RPO ≤ 5 minutes** and **RTO ≤ 60 minutes**. Restorability is a release and onboarding gate: no production tenant onboards before the complete restore drill passes.

!!! warning "Evidence status"

    The required coordinated PITR/WAL and empty-OpenFGA recovery run is **NOT EXECUTED**. A logical fresh-kind drill is useful but does not prove the 5-minute RPO or the selected production claim.

!!! warning "DR is not clean-slate recreation"

    This runbook restores current desired state into an isolated target without destroying the source environment. The [pre-SaaS recreation runbook](recreate-pre-saas-iam.md) is a separate, explicitly authorized destructive procedure with no migration/backfill path. Never use environment recreation to shorten a DR drill, and never restore legacy IAM rows or tuples into the resource-oriented v1 schema/store.

## What must be backed up

| Component | Required contents and method |
| --- | --- |
| PostgreSQL | Base backup plus continuous WAL archiving for PITR, with scheduled logical backups as a supplement. Includes tenants, clusters, catalog, inventory, audit, outbox and per-handler delivery state. Verify backup readability and monitor failures. |
| OpenFGA | Authorization model and relationship tuples. **Backup is mandatory until an empty-store rebuild passes the complete permission/publication matrix.** The rebuild remains part of DR verification afterward. |
| Keycloak | `inari` realm configuration and its database, including runtime-managed Organizations, groups, IdP brokering and per-cluster clients. Realm export supplements, but does not replace, required database/runtime-state recovery. Rotatable secrets are handled through the credential recovery procedure. |
| Redis | No durable authorization state; restore the production service/configuration and let cache entries rebuild. Direct OpenFGA/PostgreSQL fail-open behavior applies during cache outage. |
| NATS / nats-box | Not v1 candidate dependencies. Backup and restore must succeed with both absent; no JetStream backup is part of the candidate procedure. |

## Objectives and verification boundary

- **RPO:** the isolated PITR target must be restored to a point no earlier than five minutes before the simulated incident and must contain the expected timestamped sentinel and pre-incident state.
- **RTO:** starts at incident declaration and ends only after every verification below passes. First-pod readiness is not recovery completion.
- **Isolation:** restore into an isolated cluster or namespace. Do not destroy the shared source environment merely to demonstrate deletion.

The full fault configuration, run IDs and sanitized artifacts are defined in the [v1 live E2E evidence runbook](../ops/v1-live-e2e-evidence.md).

## Restore procedure

1. **Declare and timestamp the incident.** Record the incident time, exact source SHAs/digests and restore topology. Verify continuous WAL archiving and take a fresh logical backup. Commit a timestamped DR sentinel and record its commit timestamp.
2. **Stand up an isolated target.** Use the same stable hostnames/OIDC issuer required by the candidate and a production-equivalent dependency profile. Do not start candidate writers against the source state.
3. **Restore PostgreSQL with PITR/WAL.** Choose a target no earlier than incident-minus-5-minutes. Verify the sentinel, tenants, audit, outbox and delivery state. Confirm the candidate does not require a legacy schema or automatic destructive reset.
4. **Restore Keycloak.** Restore its database and realm configuration, preserving runtime-managed Organizations, groups and per-cluster clients. Verify the stable issuer and required administrative/client authentication.
5. **Recover OpenFGA.** Restore the mandatory model/tuple backup and also prove the required rebuild path into an **empty** store from current PostgreSQL/Keycloak/domain state. Run the canonical permission/publication matrix: active and empty organizations, pure memberships, direct-user/team composition, default and explicit denies, every structural/publication parent edge, platform AND organization publication, exact-cluster paths, selector revisions, and confirmed cluster-access inputs. Deleting/deleted organizations and deactivated direct-user bindings remain retracted. Pending W2 default-policy mappings remain explicit blockers rather than skipped checks.
6. **Start the candidate without NATS or nats-box.** Restore production shared Redis invalidation and required secrets. Readiness must wait for PostgreSQL, OpenFGA model compatibility and successful critical reconciliation.
7. **Replay and reconnect.** Verify outbox/delivery replay without false completion or visible duplicate effects, canonical API/UI smoke and agent reconnection/checksum resync. Confirm no unintended command effects.
8. **Complete verification and stop the RTO clock.** Record actual RPO/RTO only after the entire checklist passes.

## Current NATS-free script and evidence contract

The bundle's `backup.sh` and `restore.sh` use direct CNPG `kubectl exec` for PostgreSQL and a restricted, digest-pinned one-shot curl Job for Keycloak/OpenFGA HTTP. No step resolves or executes `nats-box`, and format-v2 manifests set `natsRequired: false`. Legacy JetStream archives are rejected rather than silently losing history. The Job mounts no Kubernetes service-account token, adds no RBAC, and uses named `secretKeyRef` credentials only.

A logical `make dr-drill` run ends with `LOGICAL RESTORE PASSED — RPO/RTO NOT PROVEN`. For the coordinated full run, supply `DR_INCIDENT_EPOCH`, `DR_RECOVERY_EVIDENCE`, an executable `DR_VERIFY_HOOK`, `--evidence-dir`, and `--require-full-recovery`. The recovery input uses `inari.dr-recovery-input/v1` with passed PITR/sentinel/WAL checks and coherent epochs: target within incident-minus-300 through incident, sentinel no later than target, and WAL/archive covering target. Numeric flags alone cannot pass. The hook receives `<cluster> <evidence-dir> <recovery-evidence>`, is bounded by `DR_VERIFY_TIMEOUT_SECONDS` (default 900), and must write `inari.dr-full-verification/v1` with passed `openfgaRebuild`, `permissionMatrix`, `outboxReplay`, `canonicalSmoke`, and `agentReconnect` checks. RPO must be 0–300 seconds and RTO 0–3600 seconds; malformed evidence, hook failure/timeout, and cleanup failure produce failed evidence rather than a pass. `scripts/restore.sh --skip-postgres` prevents the logical supplement from overwriting an externally completed PITR result.

## Post-restore verification checklist

- [ ] Expected DR sentinel and pre-incident tenant/audit/outbox state are present within RPO.
- [ ] OIDC login and stable issuer work; Organizations, groups and per-cluster clients are preserved.
- [ ] Empty-store OpenFGA rebuild passes the canonical allow/deny/publication matrix, including active/empty orgs, deactivated/deleted references, all IAM document kinds, dynamic selectors, exact publication paths, and cluster-access inputs.
- [ ] Startup reconciliation failure blocks readiness; healthy candidate readiness requires all critical dependencies.
- [ ] Outbox/delivery replay completes with no false completion or visible duplicate effects.
- [ ] Audit history is queryable; audit remains application-level append-only, not a WORM/compliance claim.
- [ ] All agents reconnect and resync within the required evidence gate, with no unintended command effects.
- [ ] Canonical API/UI smoke and a no-op tenant-Git deploy render pass.
- [ ] Backup/WAL archiving resumes against the recovered target and a readable verification backup is produced.
- [ ] Run-scoped resources and the isolated target are cleaned up according to the evidence runbook, and the source environment is restored to its intended schedule/topology.

## Drill cadence and evidence

Run the complete drill before production onboarding, at least once per milestone, and after changes to backup, schema, event delivery, authorization projection or recovery tooling. Record backup/restore logs, timestamps, row/tuple counts, permission results, agent/event verification and cleanup proof.

Sanitized results are indexed by the [live E2E evidence runbook](../ops/v1-live-e2e-evidence.md), appended to the [v1 foundation review](../architecture/v1-foundation-review.md) and linked from the [cleanup assessment](../ops/v1-cleanup-assessment.md). Failed required checks block release and must be fixed and rerun.

!!! note "Tenant-side state"

    Tenant clusters keep reconciling autonomously through a control-plane outage. A control-plane restore does not touch tenant workloads; agent resync reconciles any status gap on reconnect.
