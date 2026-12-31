# Resource-oriented IAM operations

This guide covers organization-owned IAM documents, reviewed plan/apply, bounded inspection, optional high-risk four-eyes approval, and recovery. It does not authorize a deployment, data migration, store reset, or manual OpenFGA write.

!!! note "Evidence boundary"
    The workflow below describes the integrated server behavior and its automated regression coverage. It is not live-environment acceptance evidence and does not instruct an operator to run a reset or bypass normal change review.

## 1. Authorization model and data ownership

- **OpenFGA is the only runtime decision engine.** Do not enable a second evaluator, legacy fallback, translator, or shadow projection.
- **PostgreSQL is desired-state truth.** Identity Policies, Roles, RoleBindings, ResourcePolicies, immutable versions, policy-set revisions, and approval requests live there.
- The pinned ModelV2 projector materializes relationships into the shared OpenFGA store. Rebuild and reprojection are recovery operations, not alternate runtime evaluators.
- Membership is independent of authorization. Teams contain members; access is assigned separately by IAM RoleBindings.
- Publication and identity are independent. A ResourcePolicy can publish an item without granting a user access, and an identity allow cannot publish it.
- Git is not an IAM source of truth. Do not create Git-managed IAM bundles, arbitrary conditions, V1/V2 translations, or per-organization OpenFGA models.

Every document and decision is organization-scoped. A plan or apply for org A cannot read or mutate org B documents, memberships, publication, cache generations, or projection status.

## 2. Normal plan/apply workflow

Use the console, CLI, or the integrated REST client for one complete bundle. Do not submit raw OpenFGA objects or partial relationship edits.

1. Build the desired `Policy`, `Role`, `RoleBinding`, and organization-owned `ResourcePolicy` documents, plus any explicit deletions.
2. Review the plan before applying it:
   - `orgId` and `expectedPolicySetRevision`;
   - document/dependency/publication changes;
   - grant/retract relationship hashes;
   - resource, selector, source-generation, and plan hashes;
   - high-risk and last-effective-admin metadata.
3. Confirm that at least one active organization member retains effective `organization.admin` and `iam.apply`. An empty administrator team does not satisfy this guardrail.
4. Apply with the reviewed plan and a bounded, non-empty idempotency key. Apply revalidates the plan, actor, organization, revision, resource selections, publication, and guardrail before any write.
5. Read reconciliation status until desired and applied revisions converge. An accepted apply reports `pending`; it does not mean projection has already converged.

Retries must reuse the **same plan and idempotency key**. A different plan with that key returns `idempotency_conflict`. A changed current revision or real inventory/publication drift requires a new plan rather than a forced apply.

The server rejects default-document deletion, cross-tenant references, nested Roles, direct PolicyBindings, service-account or cross-tenant guest subjects, arbitrary conditions, and unapproved selector/wildcard grammar.

## 3. Inspection and non-disclosure

- `iam.self.read` allows a member to inspect only their own RoleBindings, effective access, and current simulation.
- `iam.read` allows security readers to inspect all documents, other users' effective access, proposed plans, and reconciliation status.
- Effective-access pages are bounded to 1–200 entries and use opaque cursors. Simulation requires one exact canonical resource IRN; whole-type simulation is rejected.
- Missing, inactive, and other-organization resources return non-disclosing not-found behavior. Do not add error messages that reveal resource existence across organizations.
- Native ClusterAccessGrants remain separate. A control-plane kubectl allow does not create Kubernetes RBAC, and a native grant cannot bypass the fresh control-plane check.

### 3.1 Native grants and scaffolded teams

Scaffolded component maintainers are pure teams, not legacy role assignments. The scaffold `binding-rbac` step proposes a native ClusterAccessGrant for the exact target cluster and records its ID and `proposed` state. It never confirms that grant itself. A different authorized reviewer must confirm it through the normal cluster access-grant flow before ClusterDex or native Kubernetes RBAC materialization gives the team access. Proposed and deactivated grants render no access, and a retry returns the existing grant without duplicate audit or outbox events.

Legacy organization-role mappings are not translated into ArgoCD groups or Kubernetes RBAC. ClusterDex and native materialization each evaluate only confirmed grants for the exact cluster.

## 4. Optional per-organization four-eyes approval

High-risk classification covers global/whole-type wildcards, explicit denies affecting IAM/admin actions, default-admin RoleBinding changes, broad ResourcePolicy publication changes, and high-privilege ClusterAccessGrants. Sensitive/fresh-check metadata is separate from this approval metadata.

Four-eyes is **disabled by default**. In that state, a valid high-risk plan follows normal apply semantics and no approval request is created.

### 4.1 Enable it for one organization

Use the existing approval-config endpoint, not a new IAM endpoint:

```text
PUT /api/v1/tenants/{org}/approval-config
Content-Type: application/json

{
  "config": {
    "defaultPolicy": "peer",
    "approvalTtl": "168h",
    "iamFourEyes": true
  }
}
```

The endpoint replaces the whole record. Preserve the organization's existing `defaultPolicy`, `approvalTtl`, `thresholds`, `approverGroups`, and `autoApprove` values as applicable. Omitting `iamFourEyes` leaves it disabled. `approvalTtl` must be a positive Go duration.

Configuration changes are audited. Apply-time reads use PostgreSQL, not a process-local flag.

### 4.2 Request and approval lifecycle

With four-eyes enabled, a high-risk apply behaves as follows:

1. The server revalidates the reviewed plan and last-effective-admin guardrail.
2. Before any document or projection write, it creates an immutable `approval_requests` row containing the exact plan, actor, and idempotency key. The outcome is `pending_approval` with an `approvalId`.
3. A retry with the same key returns the same approval request; it does not create a duplicate. A different plan hash with that key is rejected.
4. The requester cannot approve their own request, including when they also hold platform privileges.
5. An independent approver uses the existing approval decision endpoint. At decision and release time, the server freshly requires both `approvals.requests.decide` and `iam.apply` on the approval request/organization. Lifecycle-only `clusters.register` and the platform-admin break-glass path do not substitute for these checks.
6. Approval expires according to the organization's `approvalTtl`. An expired decision cannot authorize apply, even if the row was later marked approved.
7. The `approval.decided` outbox event invokes `iam-approval-resume`. The normal Apply path runs again, rechecking the plan, requester, approver, expiry, revision, and resource selection before writing.
8. Successful resume returns the desired state to normal `pending` projection behavior and records the same `approvalId` in apply audit provenance.

Low-risk plans are not misclassified and do not create approval requests. Disabling four-eyes affects only new requests: it never bypasses an existing request's approval or audit history.

An approver losing `iam.apply` after deciding blocks release with `approval_revoked`. A rejected, cancelled, expired, stale, or otherwise invalid request cannot be used as a permanent bypass. Re-plan after addressing the cause; do not edit the request or relationships manually.

## 5. Recovery and maintenance

- Startup and full rebuild use the W4 rebuilder and the PostgreSQL global maintenance fence. Apply and projection writers acquire the shared side; full cleanup takes the exclusive side with renewable lease metadata.
- Confirmation flags are advisory only; they are not the maintenance lock or authorization mechanism.
- The reprojection handler consumes document and resource events with bounded, org-scoped candidates. Approval resume consumes only `approval.decided` and re-enters the same Apply path.
- Stale plans, revoked eligibility, expired approvals, and invalid payloads are terminal review failures, not instructions to retry forever or delete state. Inspect the dead-letter/error class and create a corrected plan where appropriate.
- Use [Event and authorization maintenance](event-and-authorization-maintenance.md) for replay, rebuild, and post-GA additive rollout. Never clear OpenFGA to prove recovery; use a separately approved empty verification store where required.

Do not run SQL to force approval, delete a pending request, rewrite a plan hash, retract relationships, or reset a shared environment. Those actions bypass the audit and safety invariants above.

## 6. Operator checklist

- [ ] The plan's canonical `orgId`, expected revision, hashes, changes, and high-risk metadata have been reviewed.
- [ ] At least one active administrator remains after the proposed change.
- [ ] The idempotency key is unchanged across retries and is not reused for a different plan.
- [ ] Four-eyes is enabled only in organizations that explicitly require it, with the existing config preserved.
- [ ] The approver is independent and currently holds both `approvals.requests.decide` and `iam.apply`.
- [ ] Pending approvals are unexpired and have not been edited outside the normal decide flow.
- [ ] Reconciliation has converged after accepted apply/resume; `pending` and `pending_approval` have not been mistaken for completion.
- [ ] Recovery uses the enforced maintenance fence and current W4 recovery path, with no V1 fallback, dual writer, shadow projection, Git IAM bundle, or manual OpenFGA mutation.
