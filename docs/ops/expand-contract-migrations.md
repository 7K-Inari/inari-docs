# Expand/contract migrations

Use expand/contract for database, API, Helm, and GitOps changes so old and new versions can coexist during rollout. Never require an atomic stop-the-world cutover or a destructive down migration to recover.

## One-time pre-v1 exception

[ADR-0019](../adr/0019-pre-v1-clean-baseline.md) authorizes one bounded exception before the v1 baseline: an operator-approved fresh empty-database schema and coordinated contract reset for the findings in the [cleanup assessment](v1-cleanup-assessment.md). [ADR-0024](../adr/0024-resource-oriented-iam.md) applies the same boundary to resource-oriented IAM's pre-SaaS PostgreSQL/OpenFGA recreation. Existing development/staging environments may be recreated explicitly only through the [focused destructive runbook](../operator-guide/recreate-pre-saas-iam.md), after exact target identification, readable backups, writer shutdown, independent approval, and typed confirmation. There is no migration/backfill path for deleted pre-SaaS data.

This exception does not permit automatic database deletion or rewrite. An unrecognized goose state or legacy schema must fail safely with recreation instructions. It also does not waive agent N/N−1, security fallbacks or the other deliberately retained behavior.

The exception expires with the reset baseline. The narrow Buf exception covers only the approved tunnel-v1 deletion; it is removed after that baseline, and unmodified breaking and additive compatibility checks must pass immediately afterward.

## Sequence

1. **Expand:** add a backward-compatible schema, nullable/optional field, endpoint, or resource. Old clients must continue to work unchanged.
2. **Dual-read/write when needed:** write the new representation while retaining the old one, or backfill with a bounded, restartable job. Record counts and failures; never silently rewrite tenant data.
3. **Validate:** prove old-binary + new-schema and new-binary + old-data paths with the applicable compatibility, integration and smoke gates. The selected production HA/DR claims additionally require the [live E2E evidence](v1-live-e2e-evidence.md); ordinary non-HA smoke and optional targeted diagnostics cannot substitute for those release gates.
4. **Migrate readers:** move clients only after compatibility evidence is green. Remove fallback writes only when every supported reader understands the new representation.
5. **Contract:** remove the old field/path/resource in a later reviewed stable change after the compatibility window and a backup. Update OpenAPI, generated clients, chart values/schema, and runbooks together.
6. **Recover:** rollback means deploying the previous compatible code or a Git revert, not deleting new data or retagging an artifact.

## OpenFGA authorization models after SaaS GA

The clean-slate exception expires at the SaaS v1 baseline. Later changes to the canonical action/resource registry or OpenFGA model use additive expand-then-contract and never require a stop-the-world reset:

1. **Expand the model.** Add reviewed actions, resource kinds, or relations while retaining every relation still consumed by N replicas, projection writers, maintenance Jobs, and rebuild workers. Generate and pin the exact N+1 model/export. Document, template, and discovery CRUD never generates a model change.
2. **Deploy compatible writers before PEP consumers.** Writers produce the retained and additive relationships before any check depends on the new relation. Older replicas continue selecting their pinned N model while newer replicas select additive N+1; per-organization model routing is not used.
3. **Verify N/N+1 before advancement.** Exercise direct and inherited allows, default and explicit deny, publication/retraction, exact-cluster paths, dynamic selectors, and sensitive fresh checks across old, new, and mixed replicas. Run the canonical permission/publication matrix and exact empty-store/per-org rebuild/verify. Any missing relation, unexpected decision, readiness regression, or recovery failure stops the rollout.
4. **Contract in separate reviewed maintenance.** Only after all consumers and workers no longer require the old behavior may a separate change remove a relation or alter its semantics. Destructive relation removal is forbidden in an ordinary feature deployment. Approval and audit identify the exact model hashes and retired relation consumers.

Rollback means previous compatible code or a Git revert while retaining additive authorization data. It never means deleting new relationships, recreating PostgreSQL/OpenFGA, or running the pre-SaaS reset. The operational checklist is in [event and authorization maintenance](../operator-guide/event-and-authorization-maintenance.md#post-ga-authorization-model-rollout).

## Rules by surface

- **Database:** additive tables/columns first; transactional migrations; idempotent bounded backfills; no irreversible data deletion in the expand phase. Verify a fresh backup before contraction.
- **REST/OpenAPI:** optional request fields and additive response fields first. Regenerate the contract and clients; never hand-edit generated types. Keep old endpoints until all supported consumers have migrated.
- **Helm/GitOps:** preserve old values/defaults while introducing the new block. Validate rendered manifests and upgrade behavior. Keep immutable OCI versions; never repair a release by replacing it.
- **Event contracts:** additive event fields and new subjects first. Consumers must tolerate unknown fields and replay safely; do not change subject meaning in place. PostgreSQL outbox event IDs, idempotency and replay remain stable across any future transport/relay change.

## Example: rename a field

1. Add `newName` and keep `oldName` accepted/readable.
2. Write both and backfill in bounded batches with progress metrics.
3. Deploy readers using `newName`, retaining `oldName` fallback only while required.
4. Verify no supported reader depends on `oldName`, then remove it in a later stable release with a changelog and backup evidence.

Production OCI source conversion and stable deployment automation are separate, deferred migrations. Do not substitute RC artifacts or perform that conversion under the guise of a compatibility test.
