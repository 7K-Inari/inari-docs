# Recreate pre-SaaS PostgreSQL and OpenFGA (destructive)

!!! danger "Irreversible pre-SaaS data deletion"
    This runbook intentionally recreates PostgreSQL and OpenFGA state for an explicitly identified **pre-SaaS development or staging** environment. Deleted pre-SaaS data has **no migration, backfill, legacy tuple import, or in-place upgrade path** into resource-oriented IAM v1.

    Do not use this runbook for production, GA, ordinary feature deployment, or routine DR. It does not authorize automatic deletion. Every destructive boundary requires exact environment identification, verified backups, writer shutdown, an approved change record, an independent approver, and a fresh typed confirmation.

!!! note "Execution status"
    The documentation tabletop at the end of this runbook was performed with synthetic values. **No reset, rebuild, scaling, deletion, SQL, OpenFGA write, or shared-infrastructure command was executed.** Live recreation and recovery evidence remains **NOT EXECUTED**.

## 1. Scope and required authority

Use this procedure only when all of these are true:

- [ ] [ADR-0019](../adr/0019-pre-v1-clean-baseline.md) and [ADR-0024](../adr/0024-resource-oriented-iam.md) cover the intended clean-slate baseline.
- [ ] The target is explicitly classified as pre-SaaS development or staging in the approved change record.
- [ ] The change record states that all existing PostgreSQL and OpenFGA tenant data will be abandoned or destroyed without migration/backfill.
- [ ] The operator and an independent authorized approver accept that consequence in writing.
- [ ] The exact target release, schema, canonical authorization model, and recovery verification build are identified by immutable digest/SHA.
- [ ] A complete environment inventory is filled in; no value is inferred from a current shell context or a default namespace.
- [ ] Required PostgreSQL, Keycloak, and OpenFGA backups are readable and verified. Backups are for separately approved historical-environment restoration only, not for v1 backfill.

Stop if any statement is false or ambiguous. Never use this procedure to repair an unrecognized production schema or to bypass a normal post-GA compatibility review.

## 2. Roles and evidence boundary

Two people are required:

| Role | Responsibility |
| --- | --- |
| Operator | Completes inventory, performs read-only preflight, presents evidence, and executes only the approved steps after each gate |
| Independent approver | Confirms the environment class, target identities, backup/readiness evidence, no-migration decision, writer shutdown, and typed destructive confirmation |

A documentation reviewer or automated check is not a substitute for either role. Record sanitized outputs, timestamps, command text, and artifact digests in the change record. Do not attach credentials, raw tokens, secret values, or unbounded failure logs.

## 3. Environment inventory record

Copy this table into the approved change record and complete every field before preflight. Values below are labels, not defaults.

| Field | Required value |
| --- | --- |
| Change/incident ID | Unique reviewed record |
| Environment class | `pre-saas-development` or `pre-saas-staging` |
| Environment name | Exact approved name |
| Kubernetes context | Exact context; never the implicit current context |
| Kubernetes namespace | Exact namespace; never a wildcard |
| PostgreSQL provider/topology | Exact provider, cluster, database, and connection Secret names |
| Replacement PostgreSQL target | Exact approved provider, cluster, database, and connection Secret names; record created identifiers before cutover |
| OpenFGA API endpoint | Exact endpoint for the approved environment |
| Existing OpenFGA store/model IDs | Exact IDs, verified by read-only lookup |
| Replacement OpenFGA store name/ID | Exact approved new store name; ID empty until the new empty store is created and recorded |
| Empty-store verification OpenFGA store name/ID | Exact approved separate verification-store name; ID empty until that empty store is created and recorded |
| Keycloak realm/database | Exact realm and recovery references |
| Server/kubeproxy/worker writers | Exact Deployment/Job names and current replica counts |
| Reconciliation inputs | Exact ArgoCD/Application or other writer-suspension targets |
| Redis invalidation scope | Exact approved service/configuration; no durable authorization state |
| Target server release/image | Immutable SHA/digest |
| Canonical model/schema digest | Exact reviewed digest |
| Backup references | Readable PostgreSQL, Keycloak, and OpenFGA backup evidence |
| Maintenance window | Start/end and owner |
| Operator / independent approver | Two distinct authorized identities |
| Desired final topology | Exact replicas, writers, reconcilers, selected runtime store, and cleanup expectations |

The committed documentation must not contain real environment identifiers or credentials. Synthetic documentation examples use only the prefix `doc-example-` and are never valid approval evidence.

## 4. Read-only preflight and target proof

### 4.1 Resolve the exact target

Use explicit context, namespace, resource, database, and store arguments in every operational command. The following are **templates for the later approved run**, not commands executed during documentation work:

```sh
kubectl config get-contexts "<APPROVED_CONTEXT>"
kubectl --context "<APPROVED_CONTEXT>" --namespace "<APPROVED_NAMESPACE>" get deployment
kubectl --context "<APPROVED_CONTEXT>" --namespace "<APPROVED_NAMESPACE>" get jobs
```

Verify the returned names against the inventory. Do not substitute `kubectl config use-context`, a namespace-wide selector, or an unscoped `kubectl` command for target identification.

Read and record, without mutation:

- [ ] PostgreSQL schema/table/column inventory, database identity, organization counts, IAM document counts, outbox/delivery status, and backup status.
- [ ] OpenFGA store name/ID, authorization model ID/digest, relationship counts by owned relation, and backup status.
- [ ] Keycloak realm and organization/group/client recovery status.
- [ ] Every server, kubeproxy, projection, outbox, maintenance, and reconciliation writer.
- [ ] Current desired replica counts and reconciliation state needed for later restoration.
- [ ] Current authorization verification result, if the legacy environment supports it; failure is diagnostic, not permission to skip backup or authorization gates.

### 4.2 Independent target comparison

The independent approver compares the change record with the live read-only inventory. The following identities must match exactly:

- environment name and pre-SaaS class;
- Kubernetes context and namespace;
- PostgreSQL provider/cluster/database/Secret;
- OpenFGA endpoint/store/model;
- writer and reconciliation-target names;
- target release/schema/model digests; and
- backup references and maintenance window.

Stop on a missing, additional, mismatched, or unrecognized target. Do not proceed with a partially matching environment.

## 5. Authorization Gate A — approve the data-destroying change

Before any mutation, both authorized people must confirm:

- [ ] There is no production/GA data and no supported client requiring compatibility.
- [ ] No tenant data will be migrated, backfilled, replayed into legacy relations, or imported from old OpenFGA tuples.
- [ ] All stakeholders understand that deleted pre-SaaS data cannot be reconstructed in v1.
- [ ] Backups have completed successfully and a read/restore verification is recorded.
- [ ] The exact target and replacement identities are unambiguous.
- [ ] Live verification capacity is available for fresh schema, defaults, empty-store rebuild, per-org rebuild, and cleanup.

Record Gate A approval in the change record. Approval of a parent architecture, ADR, PR, or documentation tabletop is not Gate A.

## 6. Freeze change and stop writers

1. Stop new tenant/cluster registrations and other admissions covered by the change.
2. Record and suspend only the explicitly approved reconciliation inputs so they cannot recreate writers or desired state.
3. Scale the exact server/kubeproxy/projection/outbox writer Deployments to zero using the recorded context, namespace, and resource names. A scale template must name one approved Deployment at a time:

   ```sh
   kubectl --context "<APPROVED_CONTEXT>" --namespace "<APPROVED_NAMESPACE>" scale deployment "<APPROVED_WRITER_DEPLOYMENT>" --replicas=0
   ```

4. Verify that no REST, agent, outbox, projection, replay/prune, or maintenance writer remains. Terminating Pods, active Jobs, and external reconcilers all count.
5. Confirm no new write arrived during shutdown and record the final outbox/delivery state.
6. Recheck PostgreSQL/OpenFGA target identities immediately before the next gate.

If writer shutdown cannot be proven, stop and restore only the recorded services if needed. Do not recreate state while a writer can still touch it.

## 7. Authorization Gate B — typed destructive confirmation

Immediately before recreation or deletion, the operator and independent approver must each re-read the target inventory and approve a confirmation containing all of:

```text
I AUTHORIZE PRE-SAAS RECREATION
environment=<EXACT_ENVIRONMENT>
context=<EXACT_CONTEXT>
namespace=<EXACT_NAMESPACE>
postgres=<EXACT_EXISTING_PROVIDER_CLUSTER_DATABASE>
openfga_store=<EXACT_EXISTING_STORE_ID>
replacement_postgres=<EXACT_APPROVED_REPLACEMENT_PROVIDER_CLUSTER_DATABASE>
replacement_openfga_store_name=<EXACT_APPROVED_REPLACEMENT_STORE_NAME>
change=<EXACT_CHANGE_ID>
data_migration=NONE
data_backfill=NONE
```

A pasted generic phrase, an empty variable, a wildcard, a shell default, or approval for a different environment is invalid. Repeat Gate B before a separate final deletion of retained old targets. Do not encode this confirmation in automation or a scheduled Job.

## 8. Recreate empty PostgreSQL and OpenFGA targets

Prefer **replacement empty targets followed by verification** where the environment supports them. This avoids an ambiguous in-place drop and keeps the old targets inaccessible from the new candidate until final authorized disposal.

1. Create a new empty PostgreSQL target using the environment's reviewed provider/chart procedure and the exact replacement names from the change record.
   - Do not initialize it from a backup, snapshot, dump, WAL stream, or legacy schema.
   - Do not run a SQL/data migration, tenant backfill, or role/resource-grant conversion.
2. Create the separately named empty replacement OpenFGA store using the approved endpoint and record its exact store ID.
   - Do not import an old store, model, or relationship backup into the v1 candidate.
   - The new canonical model must come only from the reviewed target release.
3. Before cutover, have the independent approver compare the created replacement PostgreSQL and OpenFGA identities with Gate B and the inventory. Prove both targets empty and verify that no other environment or writer shares their references.
4. Point only the intended candidate's explicit Secret/configuration references at those verified empty targets.
5. If an in-place recreation is unavoidable, use a separately reviewed provider-specific procedure bound to the Gate B inventory. Never issue an unscoped `DROP`, delete a database by a computed name, or reuse a command from another environment.
6. Immediately before starting candidate writers, recheck that the selected replacement PostgreSQL database is empty and the selected replacement OpenFGA store contains no relationship tuples or preexisting model selected for the candidate.

Old backups are not input to any step above.

## 9. Fresh-schema and readiness verification

Start only the intended target release against the empty targets. Startup must fail rather than mutate an unrecognized legacy schema. Readiness requires PostgreSQL health, OpenFGA reachability/model compatibility, and successful initial critical reconciliation; process liveness alone is insufficient.

### 9.1 Required fresh tables and inputs

Verify that the baseline contains the approved organization/membership/IAM structures, including:

- `organizations`, `organization_members`, `teams`, and `team_memberships` without legacy role joins;
- `iam_policies` and `iam_policy_versions`;
- `iam_roles` and `iam_role_versions`;
- `iam_role_bindings`;
- `iam_resource_policies` and `iam_resource_policy_versions`;
- `iam_policy_sets` and `iam_projection_status`; and
- `cluster_access_grants` for separately confirmed native access.

Use the target release's read-only schema verification rather than assuming table existence proves correct columns, foreign keys, or organization invariants.

### 9.2 Forbidden legacy and deferred surfaces

Verify absence of:

- the legacy roles table and `teams.role_id` / membership `role_id` columns;
- `resource_target_grants`, `catalog_visibility`, and `catalog_org_visibility`;
- `iam_git_sources` or any Git-owned IAM bundle table;
- legacy role/RBAC/resource-target-grant/catalog-visibility routes;
- legacy side-channel tuple writes or dual model projection; and
- migration/backfill code presented as a supported v1 path.

Record static source/API evidence separately from the live fresh-start check. Matrix scenarios `IAM-SEED-001`, `IAM-REBUILD-004`, and `IAM-EXCLUDE-GIT-001` define the expected checks; their presence is not evidence of execution.

## 10. Default-seed verification

Create only the approved synthetic canary organizations in the fresh candidate. For each canary organization, verify:

- [ ] Every reviewed default resource-oriented identity Policy is instantiated independently with its expected action set.
- [ ] Exactly four compositional default Roles exist with the approved policyRefs; no Role contains statements or another Role.
- [ ] Exactly four default team RoleBindings bind admin/operator/editor/viewer to org-admins/platform-team/developers/viewers.
- [ ] Default organization-owned catalog/template ResourcePolicies exist and publication still requires identity access.
- [ ] Platform-owned ResourcePolicies are read-only to tenant Roles and use per-target-organization documents.
- [ ] All default documents have origin/default-definition metadata and are read-only/deletion-protected through ordinary apply.
- [ ] Reusable admin/operator/editor/viewer ClusterAccessGrant proposal definitions exist.
- [ ] No ClusterAccessGrant or Kubernetes binding becomes active before authorized review and confirmation.
- [ ] Creating or modifying org-a leaves org-b documents, memberships, publication, cache generation, and projection status unchanged.

Use the default-library and `IAM-SEED-*`, `IAM-ORG-*`, `IAM-PEP-*`, and `IAM-K8S-REG-*` scenario definitions in the canonical matrix. Record actual results by scenario ID in the change evidence. The offline Go fixture test is not a substitute for these live checks.

Pending rows in the matrix must remain visibly unresolved. The W1 registry inventory is complete, including organization-scoped verification actions, but all expanded-domain default-policy assignments still require W2 proposals and parent acceptance. Do not invent a default Policy name or default-persona grant to make a fresh-seed checklist appear complete.

## 11. Empty-store rebuild and exact verification

This step proves the new projection can be reconstructed from current fresh PostgreSQL/Keycloak desired state. It is a verification of the newly recreated candidate, not a method to recover deleted legacy data. Fresh startup and canary seeding have already populated the replacement store, so **never clear or delete that store to make this precondition true**. Use the separate empty verification store named in the approved inventory.

1. Confirm the required PostgreSQL/Keycloak/OpenFGA backups again. Repeat the exact candidate writer/reconciler shutdown and zero-writer proof from §6 because startup and canary seeding required writers. The independent approver records authorization for the verification-store cutover.
2. Create the separately named empty verification OpenFGA store on the approved endpoint and record its exact ID in the inventory. Creating this additional empty store is non-destructive; deleting any retained store still requires a fresh Gate B.
3. Prove that the selected verification store is empty and matches the exact verification-store name/ID just recorded. Do not select the populated replacement store, another organization's store, or a shared non-target store.
4. Point only the uniquely named reviewed maintenance Job's explicit PostgreSQL, Keycloak, and OpenFGA configuration at the canary desired state and that empty verification store. Run the Job from the same pinned server image with:

   ```text
   maintenance.operation=authz-rebuild
   maintenance.confirmBackup=true
   maintenance.confirmWritersStopped=true
   ```

5. Require a zero exit and `Verified=true`. Any PostgreSQL, Keycloak, canonical model, source, selector, publication, membership, or relationship mismatch fails the run.
6. Run the read-only exact comparison with the same explicit target configuration, without inherited shell defaults:

   ```sh
   inari-server authz verify
   ```

7. Verify all current documents, immutable active versions, pure organization/team memberships, identity allow/deny relations, organization/cluster publication edges, selector/publication revisions, and cluster-access inputs. Historical outbox deltas alone are not a rebuild.
8. Record the verification-store ID, desired/applied revisions, model digest, relation counts by managed class, verification output, and reconciliation age.

The maintenance Job must start no REST, agent, outbox, or retention runtime. Candidate writers remain stopped throughout the rebuild and exact comparison.

## 12. Per-organization rebuild verification

1. Use the at least two synthetic canary organizations already seeded in §10, with distinct users, teams, direct-user/team RoleBindings, denies, dynamic selectors, publication paths, and reviewed cluster-access inputs. Do not seed new data while writers are stopped.
2. Capture org-b's desired and actual hashes, relation counts, publication paths, cache generation, and canonical matrix results.
3. With candidate writers still stopped, rebuild **only org-a** in the exact verification store using the same compiler, org projection lock, and revision fencing as incremental projection.
4. Require exact org-a verification and byte/equivalence evidence that org-b is unchanged.
5. Repeat after a stale revision, duplicate outbox delivery, discovery change, and publication retraction. A stale worker must not resurrect org-a access or flush org-b authorization cache entries. Every rebuild iteration requires a fresh zero-writer proof.
6. Run the mapped authorization/publication scenarios, including `IAM-REBUILD-001` through `IAM-REBUILD-004`, `IAM-PROJ-*`, `IAM-CACHE-*`, and the exact-cluster/multiple-publication-path cases, against the exact verified candidate. If the reviewed scenario runner requires REST writers, start only the recorded candidate verification replicas after the rebuild, run the scenarios, and stop them again before any subsequent rebuild iteration.

No reset of org-b or the whole environment is permitted as a shortcut for per-org proof. The separate empty verification store required by §11 is not a substitute for preserving org-b during this check.

## 13. Restore service and close the change

After every required verification passes:

1. Point only the intended candidate's runtime configuration at the exact verified verification store from §11. The independent approver compares that store name/ID with the inventory and confirms no other environment or writer shares it. Do not resume writers against the populated replacement store that has not passed empty-store rebuild verification.
2. Restore only the recorded candidate replicas, admissions, writers, and reconcilers.
3. Verify composite readiness, fresh sensitive checks, ordinary cached checks, outbox idempotence, agent reconnection/resync, and no unintended grants/resources.
4. Verify backup/WAL archiving resumes against the new target and produce a readable verification backup.
5. Confirm the retired and non-selected targets, including the original targets and unselected replacement store, are not referenced by any candidate configuration or writer.
6. Record the final topology, selected runtime store ID, target IDs, model/schema digest, before/after counts, matrix results, failures/retries, audit references, and cleanup status.
7. Keep or dispose of retired and non-selected targets only as stated in the approved change. Final deletion requires a fresh Gate B naming those exact targets.

A green first Pod, a successful migration log, or an empty backlog does not close the change.

## 14. Abort and rollback-of-change

### Before the destructive boundary

Abort leaves PostgreSQL/OpenFGA data untouched. Remove only temporary replacement resources authorized for cleanup, resume the recorded original writers/reconcilers, verify readiness, and record why Gate A or Gate B failed.

### After recreation or deletion

There is **no v1 data rollback, migration, or backfill**. Do not restore old rows or tuples into the v1 database/store.

If a separately approved incident decision requires historical recovery, restore the entire retired pre-SaaS environment into an isolated target using compatible historical artifacts and its verified backups. That restoration is not a v1 rollback and must not share writers or state with the new candidate. Any later movement of data into v1 is prohibited by this baseline.

A defect in the fresh v1 candidate is fixed by rolling forward compatible code or, after GA, reverting compatible code/Git state. Never use this recreation runbook as an ordinary rollback mechanism.

## 15. Audit record

Attach sanitized evidence for:

- [ ] Change ID, environment class, exact target identities, operator, independent approver, Gate A approval, and every required Gate B confirmation.
- [ ] Source/target release, image, schema, and canonical model digests.
- [ ] Backup readability, writer shutdown, reconciliation suspension, and final restoration.
- [ ] Fresh-schema/default-seed results and every explicit default-policy-pending limitation.
- [ ] Empty-store and per-org rebuild outputs, desired/applied revisions, relation counts, and matrix scenario results.
- [ ] Audit events for IAM/publication/lifecycle/cluster-access changes and any approvals.
- [ ] Failures, retries, abort point, rollback-of-change decision, final cleanup, and backup resumption.

Do not upload raw failure logs or secret-bearing output. Failed required checks block completion; they are not documented as successful recovery.

## 16. Documentation tabletop review — performed without infrastructure execution

- **Review date:** 2026-12-26
- **Reviewer:** implementation agent, with documentation-logic review follow-up
- **Synthetic inventory:** `doc-example-pre-saas`, `doc-example-context`, `doc-example-namespace`, `doc-example-postgres`, and `doc-example-openfga-store`
- **Independent operator authorization:** **NOT PERFORMED**
- **Live reset/recovery:** **NOT EXECUTED**

The review walked the runbook in order and checked only whether the documented decision logic reaches the required safe outcome.

| Tabletop case | Documentation result | Required runbook behavior verified |
| --- | --- | --- |
| Wrong or ambiguous context | PASS — document review | Exact inventory comparison and independent target proof stop before mutation |
| Missing Gate A/B or mismatched typed values | PASS — document review | No recreation/deletion is authorized; empty/default/wildcard confirmations are invalid |
| Missing or unreadable backup | PASS — document review | Gate A fails; backup cannot be replaced by the no-backfill decision |
| Writer or reconciler remains active | PASS — document review | Recreation stops until all admission, server, worker, Job, and reconciliation writers are proven stopped |
| Writers were restarted for startup or canary seeding | PASS — document review | Repeat exact writer shutdown and independent verification-cutover approval before any rebuild |
| Fresh schema contains a legacy table/column | PASS — document review | Fresh-schema verification fails and the change cannot close |
| Default library or grant proposal seed is incomplete | PASS — document review | Default Policies/Roles/RoleBindings/ResourcePolicies/proposals are checked; active grants before confirmation fail |
| Empty store contains unexpected state | PASS — document review | The selected store is rejected; old tuples cannot be imported as a shortcut |
| Replacement store is no longer empty after canary seeding | PASS — document review | Create and verify the separately approved empty verification store; never clear the populated replacement store as a shortcut |
| Per-org rebuild changes org-b | PASS — document review | Org-b equivalence failure blocks completion; a full reset is not an accepted workaround |
| Abort before Gate B | PASS — document review | Original data remains untouched and only recorded services are resumed |
| Failure after deletion | PASS — document review | No v1 data rollback/backfill is claimed; historical restoration requires a separate isolated approved change |
| Audit or cleanup evidence is missing | PASS — document review | The change remains open and raw/secret-bearing logs are not accepted as a shortcut |

These PASS values mean the written procedure contains the expected gate or check. They are not live operational results and do not satisfy production recovery, RPO/RTO, or independent sign-off requirements.

## 17. Additive-rollout tabletop review — documentation only

The related [post-GA expand/contract procedure](../ops/expand-contract-migrations.md) was reviewed against the same synthetic model labels `N` and `N+1`, without deploying either label.

| Tabletop case | Documentation result | Required rollout behavior verified |
| --- | --- | --- |
| N+1 removes a relation still used by N | PASS — document review | The model is rejected; additive expansion must retain every N relation |
| PEP consumer starts before its writer | PASS — document review | Writer-before-PEP ordering fails the sequence before consumer advancement |
| Mixed N/N+1 checks disagree unexpectedly | PASS — document review | Rollout stops; a successful single-replica check cannot advance the fleet |
| Empty-store/per-org rebuild or matrix fails | PASS — document review | Exact recovery and canonical matrix evidence block rollout |
| Feature deployment removes an old relation | PASS — document review | The change is rejected and requires separate reviewed destructive maintenance |
| Compatible rollback is required | PASS — document review | Previous compatible code/Git revert is used; the pre-SaaS recreation runbook is forbidden |

Again, these are documentation-tabletop results only. No N/N+1 deployment, model write, recovery, benchmark, or destructive maintenance was executed.

## Related guidance

- [Event and authorization maintenance](event-and-authorization-maintenance.md)
- [Backup and restore](backup-restore.md)
- [Expand/contract migrations](../ops/expand-contract-migrations.md)
- [Cluster access model](../architecture/cluster-access-model.md)
