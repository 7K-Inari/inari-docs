# Cluster access & authorization model (kubectl)

How a developer's `kubectl` request is authenticated and authorized end to end, and how native cluster access is proposed, reviewed, granted, and revoked. Code references point into `inari-server` unless noted.

!!! warning "Resource-oriented IAM target state"
    [ADR-0024](../adr/0024-resource-oriented-iam.md) is Proposed and implementation is planned. This document distinguishes the target resource-oriented control plane and ClusterAccessGrant data plane from legacy role/team materialization; it does not claim that migration or live CRD/revocation evidence is complete.

## Identity

- Tenancy is built on **Keycloak Organizations** in one `inari` realm. Users belong to groups `tenant-<slug>/<team>` through active organization/team membership.
- Kubectl login uses the per-tenant public client **`org-<slug>-kubectl`**, provisioned idempotently at tenant creation by `tenancy.EnsureKubectlClient` (`internal/tenancy/identity.go`). It allows the standard and device flows, mints tokens with audience **`kubernetes`** and a `groups` claim carrying **full group paths with a leading slash** (`/tenant-<slug>/<team>`) — the exact strings the cluster-side RBAC bindings use as Group subjects.
- Kubeconfigs are secret-free exec-credential configs rendered by `kubeproxy.RenderKubeconfig`, served at `GET /api/v1/tenants/{org}/clusters/{id}/kubeconfig` (or the CLI). The hub never learns the tenant API-server URL (pull-only).
- Organization membership and team membership are independent of IAM RoleBindings. A user can hold a direct-user identity RoleBinding without acquiring a Kubernetes group grant; native ClusterAccessGrants remain team-based.

## Two authorization planes

| Plane | Input and decision | What it does not imply |
| --- | --- | --- |
| Inari control plane | Fresh OpenFGA check of `clusters.kubectl` on the exact target cluster, using the authenticated user and that organization's active RoleBinding → Role → Policy composition | Does not create a native ClusterRoleBinding or prove permission for a particular Kubernetes API verb/resource |
| Kubernetes data plane | Confirmed ClusterAccessGrant assigning an exact team an admin/operator/editor/viewer access profile on an exact cluster, materialized as native RBAC for the Keycloak group claim | Does not bypass the kubeproxy control-plane check or grant Inari resource-deployment permission |
| Inari resource deployment | Independently checked `resource_instances.create/update/rollback/delete` on the applicable target plus publication and domain safety controls where required | Is not a native Kubernetes CRD permission and never creates a per-CRD IAM action |

A fresh control-plane allow with no confirmed native grant can open only the control-plane path; the Kubernetes API still denies unauthorized operations. A native grant with a control-plane denial does not permit a proxied session. Matrix scenarios `IAM-K8S-*` pin both directions and the independent control-plane deployment decision.

## Hub-side control-plane authorization

- The reviewed server action/resource registry owns `clusters.kubectl` and its sensitive/fresh-check metadata. The static content-pinned OpenFGA model derives the canonical effective allow-minus-deny relation for the exact cluster through the organization/cluster parent chain.
- The kubeproxy PEP uses the typed organization + user + action + exact cluster contract and performs a **fresh direct OpenFGA check on every proxied request**. It does not accept a raw object string, organization-wide wildcard resource, or client-supplied relation.
- Default `admin` and `operator` Roles include the `cluster-kubectl` Policy through their independent per-org RoleBindings; default `editor` and `viewer` Roles do not. Direct users receive access only through an active same-org RoleBinding to a Role whose active Policy version allows the action on that exact cluster or an approved whole-type selection.
- Explicit deny wins over direct and inherited allows. Team deletion/member removal and direct-user binding deactivation retract identity access through the org-fenced projection; fresh checks do not wait for a cache TTL.
- Legacy role CRUD, team-role mapping, role-permission catalog, and role-backfill routes are removed from the target surface. The four IAM document kinds and the reviewed action registry replace them.

## ClusterAccessGrant review and materialization

Cluster registration produces a **reviewable default grant proposal** pre-filled for the four default teams and profiles:

| Default team | Proposed native profile |
| --- | --- |
| org-admins | admin |
| platform-team | operator |
| developers | editor |
| viewers | viewer |

These are proposals only:

1. The registering user may hold `clusters.register` on the organization without holding cluster-access administration.
2. An authorized cluster-access-admin must use the exact-cluster review action, inspect the team/profile effects, and make any intended adjustments.
3. `clusters.access_grants.confirm` activates only the reviewed grants. Before confirmation, no ClusterAccessGrant is active and no binding is materialized.
4. `clusters.access_grants.manage` handles subsequent reviewed changes. Confirmation/management use fresh checks and audit; high-privilege changes use the optional per-organization four-eyes approval flow when enabled.
5. Team deletion is blocked with `409` while an active ClusterAccessGrant or RoleBinding references the team. There is no silent cascade.

The renderer consumes active teams, **confirmed** ClusterAccessGrants, and reviewed profile definitions rather than legacy role rows or team role names. `GroupSubjectName` remains the single Keycloak group-claim mapping, and role/profile-qualified binding names support safe replacement and pruning.

The v1 profiles retain reviewed broad wildcard API-group/resource rules. They automatically cover newly discovered CRDs without adding an OpenFGA action, relation, model version, ResourcePolicy, or per-CRD custom verb document. Agent-discovered metadata cannot create a grant or mutate the profile registry.

## Proxy and tenant-cluster enforcement

- The kubeproxy strips any client-supplied `Impersonate-*` headers and **mints its own** from the validated JWT identity and `/tenant-<slug>/...` group claims.
- The tunnel agent runs with an **impersonate-only** ServiceAccount and forwards the hub-minted headers (`inari-agent`, `internal/tunnelagent/relay.go`); the inbound `Authorization` never reaches the cluster.
- Tenant-cluster RBAC binds only confirmed grant groups to the reviewed profile ClusterRoles and team/profile-qualified bindings in `baseline/rbac/` of the tenant's `<slug>-inari-state` repo, synced by tenant-local ArgoCD.
- Confirmation, adjustment, materialization, revocation, and high-risk approvals emit audit/projection events. Matrix scenarios `IAM-K8S-REG-*` and `IAM-K8S-PROFILE-*` define registration and newly discovered CRD acceptance; definition alone is not live evidence.

## Revocation and lifecycle

- Member removal deactivates direct-user RoleBindings after the active-admin guardrail passes; rejoining does not reactivate them automatically.
- Team membership changes remain anchored in Keycloak and are projected into both identity and native-grant evaluation. Fresh control-plane checks and native reconciliation serve different revocation paths and are measured separately.
- Cluster decommission/revocation and tenant deletion retract the relevant projection and native desired state under organization fencing. One organization's revocation does not flush another organization's authorization cache.
- The five-second cross-pod cached denial objective applies after reconciliation/tuple deletion; kubectl itself uses fresh checks. Existing Keycloak group-removal and short-token bounds remain as documented in ADR-0021.

## Kill switches

Two distinct mechanisms remain:

1. **`kubectl_access.enabled` runtime flag (kill-switch v2, [ADR-0016](../adr/0016-runtime-feature-flags-openfeature.md))** — reversible, platform- or cluster-scoped, set via the feature-flags REST API. Off → 410 on proxy/kubeconfig and tunnel-stream rejection, plus `FlagWatcher` closing live sessions. An explicitly set `INARI_KUBECTL_ACCESS_ENABLED` environment variable overrides runtime state. Exact-cluster reads/writes use the parent-approved `clusters.feature_flags.read` and `clusters.feature_flags.manage` actions; their default-policy assignment remains a W2 dependency. Platform break-glass and platform-flag controls remain separate and are not tenant Policy actions.
2. **Tunnel-client identity controls** — `tenancy.DisableTunnelClient`/`RevokeTunnelClient` (internal Keycloak client disable/delete) and the terminal cluster lifecycle endpoints `POST /clusters/{id}/revoke` and `/decommission`.

The UI connect tab reflects the flag via access-info (`kubectlAccessEnabled`, `tunnelAvailable`, `tunnelUnavailableReason`) and shows a read-only "disabled by administrator" notice. Feature-flag and tunnel controls are independent of IAM publication and do not convert a denied identity check into an allow.
