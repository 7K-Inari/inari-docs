# Expand/contract migrations

Use expand/contract for database, API, Helm, and GitOps changes so old and new versions can coexist during rollout. Never require an atomic stop-the-world cutover or a destructive down migration to recover.

## One-time pre-v1 exception

[ADR-0019](../adr/0019-pre-v1-clean-baseline.md) authorizes one bounded exception before the v1 baseline: an operator-approved fresh empty-database schema and coordinated contract reset for the findings in the [cleanup assessment](v1-cleanup-assessment.md). Existing development/staging environments may be recreated explicitly after backup and coordination.

This exception does not permit automatic database deletion or rewrite. An unrecognized goose state or legacy schema must fail safely with recreation instructions. It also does not waive agent N/N−1, security fallbacks or the other deliberately retained behavior.

The exception expires with the reset baseline. The narrow Buf exception covers only the approved tunnel-v1 deletion; it is removed after that baseline, and unmodified breaking and additive compatibility checks must pass immediately afterward.

## Sequence

1. **Expand:** add a backward-compatible schema, nullable/optional field, endpoint, or resource. Old clients must continue to work unchanged.
2. **Dual-read/write when needed:** write the new representation while retaining the old one, or backfill with a bounded, restartable job. Record counts and failures; never silently rewrite tenant data.
3. **Validate:** prove old-binary + new-schema and new-binary + old-data paths with the applicable compatibility, integration and smoke gates. The selected production HA/DR claims additionally require the [live E2E evidence](v1-live-e2e-evidence.md); ordinary non-HA smoke and optional targeted diagnostics cannot substitute for those release gates.
4. **Migrate readers:** move clients only after compatibility evidence is green. Remove fallback writes only when every supported reader understands the new representation.
5. **Contract:** remove the old field/path/resource in a later reviewed stable change after the compatibility window and a backup. Update OpenAPI, generated clients, chart values/schema, and runbooks together.
6. **Recover:** rollback means deploying the previous compatible code or a Git revert, not deleting new data or retagging an artifact.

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
