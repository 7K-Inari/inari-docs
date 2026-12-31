# 24. Resource-oriented IAM for SaaS

- Status: Proposed
- Date: 2026-12-26
- Deciders: Inari platform engineering
- Source: SaaS resource-oriented IAM architecture (Kandev task `c29e8231-fdef-4636-ad10-2c5d359bef99`)
- Extends: [ADR-0019](0019-pre-v1-clean-baseline.md) for the bounded pre-SaaS clean baseline
- Supersedes: [ADR-0021](0021-authorization-projection-and-recovery.md) only where that record names legacy role/resource-target projection inputs or Go `ModelV1` as canonical

> **Implementation status:** planned. This ADR records approved architecture decisions; it does not claim that the engine, schema, migration, or recovery evidence has shipped. It does not authorize an environment reset. The W1 registry inventory is complete, but the canonical matrix has explicitly named W2 default-policy mappings awaiting parent acceptance; no live acceptance evidence is implied by this decision.

## Context

Inari needs one authorization model for organization administration, catalog items, software templates, discovered capabilities, clusters, deployed resources, and the remaining platform domains. The legacy implementation divides this responsibility among role permission bundles, team role mappings, resource-target grants, catalog-visibility tables, and Kubernetes role materialization. Those paths make effective access and resource visibility difficult to explain, recover, and isolate between organizations.

The SaaS baseline has no production migration obligation. Continuing to adapt those pre-release models would create permanent compatibility paths without serving a released client. After SaaS GA, however, the same freedom cannot recur: authorization relations support running replicas and must evolve without stop-the-world resets.

We need a model that:

- keeps OpenFGA as the only runtime decision engine;
- makes identity permission and resource publication separate, explainable decisions;
- supports exact, whole-type, and dynamically discovered resources without a dynamic model;
- gives every organization an independent, recoverable desired-state document set;
- distinguishes Inari control-plane access from native Kubernetes authorization; and
- separates normal administration, delegated publication authoring, platform curation, and break glass.

## Decision

### Four organization-owned document kinds

We will implement four document kinds inside the existing Inari modular monolith:

1. **Policy** contains reusable identity statements with `Effect`, `Action`, and exact or selected resources.
2. **Role** contains only same-organization identity `policyRefs`. Roles do not contain statements, ResourcePolicies, or other Roles.
3. **RoleBinding** assigns a Role to active same-organization teams or direct users.
4. **ResourcePolicy** controls resource-side publication of catalog items and templates into an organization and, optionally, exact clusters. ResourcePolicies contain no subjects or `policyRefs` and cannot be attached to Roles.

Identity access follows one chain:

`subject → RoleBinding → Role → Policy → statement → action/resource`

There is no direct PolicyBinding in v1. Multiple RoleBindings and policyRefs union their allows. A matching explicit deny wins over every allow at the same evaluation layer. No matching identity allow means default deny.

### Exactly-one-organization invariant

Every Policy, Role, RoleBinding, ResourcePolicy, immutable version, reference, binding subject, resource selector, publication edge, plan/apply operation, ClusterAccessGrant, and projection status belongs to exactly one organization.

- `org_id` is mandatory, and composite references prove that linked documents, versions, teams, users, resources, and grants share that organization.
- Roles reference only same-org identity Policies. A compiler evaluates one organization snapshot at a time.
- Platform-owned ResourcePolicies are independent documents inside each target organization, not global shared records.
- Semantic authorization requires an explicit organization ID, typed subject/action/resource values, and canonical server-side resolution. Clients cannot supply raw OpenFGA object strings.
- Projection locks, selector resolution, work budgets, reconciliation status, and cache generations are organization-scoped.
- An active member may belong to multiple organizations, but this does not create a cross-tenant guest grant. Service accounts and cross-tenant guests are deferred.
- Platform break glass remains separate and is never represented as a shared tenant Policy, Role, RoleBinding, or ResourcePolicy.

### Static action/resource registry and canonical model

A reviewed server-owned registry defines stable action IDs, logical resource kinds, canonical OpenFGA object types, parent rules, selector capabilities, sensitive/fresh-check metadata, and high-risk approval metadata. The W1 inventory comprises the model child's “Initial W1 action/resource catalog” plus recorded parent adjudications; matrix action source references distinguish those origins.

The registry generates one deterministic, content-pinned canonical OpenFGA model. For each applicable identity action, the model contains direct/inherited allows, direct/inherited denies, and an effective allow-minus-deny relation. Organization → cluster → resource-instance carrier relations are structural and are not independent PEP actions.

Document CRUD, template synchronization, and capability discovery never create an OpenFGA type, relation, condition, action, or model version. Templates and discovered capabilities may share the canonical `catalog_item` OpenFGA type while retaining distinct logical resource kinds and actions.

Action patterns accept only:

- an exact action ID;
- a terminal bounded prefix wildcard such as `catalog.items.*`; or
- `*`, expanded only to applicable identity actions for the statement's one resource kind.

Publication actions `catalog.items.publish` and `templates.templates.publish` are compiler-only. They are rejected in identity Policies, identity wildcard expansion, BatchCheck, and domain identity PEPs.

### Identity composition and versions

Every apply creates immutable document versions. RoleBindings follow the active Role version, and policyRefs follow the active Policy version. Plan output includes dependent Roles, RoleBindings, principals, resources, publication changes, and selector revisions. Restoring an earlier version is an explicit reviewed plan/apply operation, not an in-place rewrite of history.

Default definitions are templates, not shared runtime records. Tenant creation instantiates independent resource-oriented Policies, the four compositional Roles (`admin`, `operator`, `editor`, and `viewer`), their four team RoleBindings, organization ResourcePolicies, and reusable ClusterAccessGrant proposal definitions.

Default documents are read-only and deletion-protected through ordinary apply. Administrators clone a Policy to change statements or clone a Role to change policyRefs. New default-definition versions never silently change an existing organization; adoption requires an explicit diff, plan, review, and apply.

The machine-readable default policy/action and persona expectations are recorded in `7K-Inari-inari-tests/scripts/e2e/stack/suite/testdata/iam/acceptance_matrix.json`. Any registry or default-policy mapping marked pending there remains a completion blocker rather than an implied decision.

### ResourcePolicy-owned publication and visibility

IAM ResourcePolicies replace legacy catalog-visibility tables and routes. Publication controls whether a catalog item or template enters an organization's resource graph; it does not grant a user identity access.

For an organization-owned item, the matching organization ResourcePolicy decides. For a platform-global item:

`published = platform ResourcePolicy allows AND organization ResourcePolicy allows AND neither layer has a matching explicit Deny`

A missing required allow leaves the item unpublished. A deny at either ownership layer wins. Organization-wide and exact-cluster publication paths may coexist, and each path retracts independently. Publication through cluster A cannot answer a query for cluster B or masquerade as organization-wide publication.

Domain get/list flows apply ownership, lifecycle, publication, trust, cluster, and candidate filters before bounded identity Check/BatchCheck. An unpublished item is not a candidate even if a stale or direct identity allow exists. Raw OpenFGA Check/BatchCheck alone is therefore not the complete domain authorization contract for publishable resources.

Artifact trust, signature verification, admission policy, provider readiness, compatibility, and domain approval remain independent safety controls. An IAM allow never converts their failure into an allow, and trust/signature success neither publishes an item nor grants identity access.

### Delegated authoring and inspection

Identity document mutation is full tenant security administration. The default admin Role receives `iam.apply`; the default operator Role does not.

Organization admins can mutate identity documents. Operators with `catalog-admin` or `template-admin` can plan/apply only organization-owned ResourcePolicies in their matching domain using `catalog.resource_policies.apply` or `templates.resource_policies.apply` on the organization. The shared plan/apply endpoint authorizes every document in an atomic bundle, preventing identity-document, cross-domain, or platform-owned-document smuggling.

Only the dedicated **platform catalog curator** permission/group can mutate platform-owned ResourcePolicies. Curator writes use fresh identity checks and are audited. Tenant administrators, an operator in a designated platform organization, and ordinary break-glass-only flows cannot impersonate curator authority.

IAM inspection has two scopes:

- `iam.self.read` permits members to inspect only their own current RoleBindings/effective access and simulate only their own current access.
- `iam.read` permits admin/operator security readers to inspect all IAM documents, other users' effective access, proposed-bundle simulations, and reconciliation status.

Both preserve the underlying domain's resource-existence non-disclosure behavior.

### Typed dynamic selectors

A statement uses either exact/whole-type `resources` or a typed `resourceSelector`, never both. Each statement targets one logical resource kind and only actions applicable to that kind.

Selectors use registry-allowlisted fields: `source`, `sourceId`, `capabilityRef` (`apiGroup`, `kind`, and optional `version`), `clusterId`, `category`, and `trustTier`, only where the resource supports them. They are not arbitrary labels, CEL, or IAM conditions.

Every plan records policy-set, selector, and publication revisions/hashes. Apply revalidates them; a material selection change returns `409 resource_selection_changed`. After apply, source sync, catalog, capability, cluster lifecycle, and snapshot-absence events trigger bounded org-scoped reprojection. Audit records aggregated additions/removals and source generations. Inventory removal retracts stale access and publication.

Direct Kubernetes access does not use per-CRD IAM verbs. Reviewed broad native profiles automatically cover newly discovered CRDs without changing the OpenFGA model.

### Separate ClusterAccessGrants

Control-plane and Kubernetes data-plane authorization are separate:

1. Fresh `clusters.kubectl` on an exact cluster controls the kubeproxy request.
2. A confirmed ClusterAccessGrant assigns a team an `admin`, `operator`, `editor`, or `viewer` native access profile on an exact cluster.

ClusterAccessGrants are not generic Policy statements. Cluster registration pre-fills proposals for the four default teams/profiles, but no grant or Kubernetes binding becomes active before an authorized `cluster-access-admin` reviews, adjusts, and confirms it. A user with only `clusters.register` cannot confirm the proposal. Confirmations and high-privilege adjustments are audited and use optional high-risk approval when enabled.

A control-plane kubectl allow does not create native Kubernetes RBAC, and a native grant does not bypass the fresh control-plane check. Control-plane resource deployment permission and native permission to call a CRD API are independently verified. The end-to-end identity and kill-switch behavior remains in the [cluster access model](../architecture/cluster-access-model.md).

### Administrator and binding lifecycle guardrails

Every organization mutation must leave at least one active organization member with effective `organization.admin` and `iam.apply` through a non-empty team or an active direct-user RoleBinding. An empty admin team does not satisfy this guardrail.

The guardrail runs before external Keycloak mutation and is rechecked in the database transaction. Last-active-admin removal or binding deactivation is rejected before access is revoked.

Team deletion returns `409` while active RoleBindings or ClusterAccessGrants reference the team. Administrators explicitly detach or replace those references; there is no silent cascade.

Organization-member removal automatically deactivates that user's direct RoleBindings after the guardrail passes, retains history, and emits audit/projection events. Rejoining does not reactivate those bindings. An authorized administrator must explicitly restore them.

### Optional four-eyes approval

The existing approvals gate supports an optional per-organization four-eyes setting for high-risk IAM changes through `approval_config.iamFourEyes`. It is not globally enabled by default; omission leaves it disabled.

High-risk classification covers global wildcards, explicit denies affecting IAM/admin actions, default-admin RoleBinding changes, broad ResourcePolicy publication changes, and high-privilege ClusterAccessGrants. High-risk approval metadata is distinct from sensitive/fresh-check metadata.

When enabled, apply creates an immutable approval request before any document or projection write and returns `pending_approval` with an `approvalId`. The requester cannot self-approve. An independent approver must freshly hold `approvals.requests.decide` and `iam.apply` at decision and release time. The normal Apply path rechecks the exact plan and approval on outbox resume, preserving idempotency, expiry, pending-projection behavior, and audit provenance. Low-risk plans do not create requests, and disabling the setting does not bypass an existing request's history.

### Clean-slate pre-SaaS v1

Before SaaS v1, the affected development/staging PostgreSQL and OpenFGA environments and their pre-SaaS data may be deliberately recreated from the new baseline under [ADR-0019](0019-pre-v1-clean-baseline.md) and the focused [pre-SaaS recreation runbook](../operator-guide/recreate-pre-saas-iam.md).

This is a clean replacement, not an upgrade:

- legacy role, RBAC mapping, resource-target grant, and catalog-visibility REST/UI surfaces are removed;
- the legacy roles table, `role_id` columns, resource-target grants, and catalog-visibility tables are absent from the fresh schema;
- there are no legacy relations, dual tuple writes, shadow projections, old-replica compatibility shims, SQL/data migrations, tenant backfills, or legacy tuple imports; and
- deleted pre-SaaS data has no migration or backfill path into v1.

This ADR and runbook do not execute or authorize an automatic reset. Every destructive operation requires exact environment identification, verified backups, writer shutdown, independent approval, and typed confirmation. Ordinary DR restoration remains a separate non-destructive-to-source procedure.

### Post-GA model rollout

The clean-slate exception expires at SaaS v1. After GA, authorization models follow additive expand-then-contract delivery:

1. Prefer additive actions/resources/relations, and retain every relation still consumed by N replicas and maintenance workers.
2. Deploy compatible projection writers before PEP consumers so relationships exist before checks depend on them.
3. Verify mixed N/N+1 replicas on their pinned models, the permission/publication matrix, and exact empty-store/per-org rebuild before advancing.
4. Remove relations or change relation semantics only in a separate reviewed maintenance change after all consumers and workers no longer require the old behavior.

Per-organization model-version routing is not used. Destructive relation removal never rides an ordinary feature deployment. Rollback uses compatible code or Git revert, not deletion of new authorization data. The general compatibility procedure is in [expand/contract migrations](../ops/expand-contract-migrations.md).

### Explicit v1 exclusions

The following are not part of SaaS v1:

- SQL/data migration or backfill from pre-SaaS IAM state;
- Git-managed IAM bundles or Git-owned IAM sources;
- arbitrary IAM conditions;
- service-account principals or cross-tenant guests;
- nested Roles;
- direct PolicyBindings;
- per-CRD custom Kubernetes verb documents;
- a second runtime authorization evaluator;
- dynamically discovered OpenFGA model definitions; and
- per-organization model routing or immediate per-organization OpenFGA stores.

Git-managed bundles, arbitrary conditions, and fine-grained Kubernetes policy documents require separate post-v1 designs.

## Consequences

### Easier

- Effective access has one inspectable composition chain with complete RoleBinding/Role/Policy/statement provenance.
- Catalog/template visibility becomes an IAM decision without giving tenant identity Policies the power to widen platform curation.
- Templates and CRDs gain future-resource coverage without model churn or agent-controlled relations.
- PostgreSQL desired state and the shared compiler support deterministic incremental projection, empty-store recovery, and per-org rebuild/verify.
- Organization-scoped invalidation, locking, and work budgets reduce cross-tenant interference.
- Native Kubernetes access has an explicit, separately reviewable grant and materialization contract.
- Pre-SaaS implementation avoids permanent legacy migration and compatibility machinery.

### Harder and operationally significant

- A Policy update can affect many Roles and principals, making dependency-aware plans, immutable versions, and explicit rollback mandatory.
- Publication adds a second required decision layer for global resources, exact-cluster paths, retraction, and candidate-first list behavior.
- Dynamic selectors require live-inventory revisions, bounded resolution, source-generation audit, and stale-plan rejection.
- OpenFGA readiness and recovery depend on complete current-state projection rather than historical deltas alone.
- Clean-slate recreation deliberately destroys pre-SaaS data. A backup can restore a retired historical environment under separate approval, but it cannot be imported or backfilled into v1.
- After GA, model changes require mixed-version evidence and disciplined writer/consumer sequencing; destructive contraction is a separate maintenance review.
- Verification uses `verification.suites.read` and sensitive/high-risk `verification.suites.manage` on the organization. There is no verification_suite object type, catalog-item target, or `catalog.items.manage` action; target/environment/grant and instance verification retain their separately approved resource-target/resource-instance actions. The W1 registry inventory is complete, but default-policy assignments for verification and the other expanded domains remain W2 dependencies. The future W2 clean-schema/default-library child owns those proposals under the one-resource-family rule; parent acceptance remains required before canonical completion.

### Required verification and retained recovery controls

The canonical matrix and checklist cover default seeding, organization isolation, identity composition, publication, dynamic selectors, delegated authoring, read privacy, platform curation, lifecycle guardrails, optional approvals, all mapped domain PEPs, native Kubernetes separation, quotas, cache/projection behavior, recovery, rollout, and named W7 evidence dependencies. Passing fixture validation is not runtime evidence.

ADR-0021's compatible controls remain in force: complete current-state rebuild and verification, content-pinned models, readiness gated on critical reconciliation, mandatory OpenFGA backup until empty-store proof, defense-in-depth backup afterward, shared production invalidation, fresh sensitive checks, and the documented revocation objectives. The focused recreation runbook and ordinary DR runbook are not interchangeable.
