# UI extensions

The console is a **Module Federation host**: first-party pages are internal remotes on the same SDK offered to you, and third-party extensions register as runtime remotes via a manifest-driven registry (`remoteEntry.js` served via the backend/OCI) (plan §5.8, §8).

## The blueprint contract

You do not render free-form into the console. You register against **typed extension-point blueprints** (Backstage new-frontend style), declared in `inari-ui-plugin-sdk`:

| Slot | What you provide | Example |
| --- | --- | --- |
| `NavItemBlueprint` | Sidebar entry | "ArgoCD" nav item |
| `CatalogCardBlueprint` | Badges/actions on catalog items | Cost estimate badge |
| `ClusterTabBlueprint` | Extra tab on cluster detail | ArgoCD health tab, observability deep-links |
| `InstanceActionBlueprint` | Actions on resource instances | Sync / refresh / rollback, custom Lua actions |
| `FormWidgetBlueprint` | Custom field widgets for the deploy wizard | Secret picker, AWS resource picker |
| `PageBlueprint` | Full pages (behind extension RBAC) | Extension dashboard |

Shared React singletons mean your remote uses the host's React, router, and design system (Tailwind + shadcn/ui + design tokens from the SDK) — do not bundle your own React.

## Project layout

```bash
inari extension init --ui-only my-cards
```

```text
my-cards/
  index.tsx           # creates the extension and registers blueprint slots
  CatalogCard.tsx
  package.json        # module-federation config generated for you
  extension.yaml      # extension manifest, including required contracts.ui
```

## Required UI declaration

Every raw manifest and registry entry declares the UI host contract and supported SDK range:

```yaml
spec:
  contracts:
    ui:
      hostApi: inari.ui.v1
      sdk: ">=0.1.8 <2.0.0"
```

Authoring code normally uses `createExtension` from `@7k-inari/ui-plugin-sdk`, which stamps the compiling SDK's declaration before validating the emitted manifest. An explicit contradictory declaration is rejected. The console preflights the registry declaration before fetching the remote, then requires the registry and loaded remote declarations to match and intersect the supported host/SDK ranges. Missing, malformed, mismatched, or unsupported declarations are incompatible and expose no slots; there is no legacy warning-only mount.

## Dev harness

`inari-ui-plugin-sdk` ships a **dev harness** that runs your remote standalone against a mocked control plane:

```bash
inari extension dev    # serves remoteEntry.js + mock host with fixtures
```

Fixtures cover tenant context, cluster/resource shapes, and the host APIs (navigation, toast, current user, auth context). Test every blueprint slot you register against the harness before publishing.

## Backend pairing

A UI extension that needs data beyond host APIs pairs with a [backend extension](backend-extensions.md): the same `<name>` exposes `/api/extensions/<name>/*`, and the SDK's fetch helper calls it with the user's auth context applied. See `inari-ext-argocd`, which pairs its `InstanceAction`/`ClusterTab` remotes with a backend plugin that proxies tenant-local ArgoCD actions.

## Runtime registration

Installed extensions are registered at runtime from the extension registry (**Extensions** page in the console). Remotes load lazily; a failing remote is isolated to its slot and does not break the shell. A registry-list failure shows an error with **Retry**, distinct from a successfully empty registry, and incompatible remotes expose no slots.

The control plane serves `remoteEntry.js` itself: operators register your
extension's `remoteEntry` release URL (or OCI artifact) via
`POST /api/v1/tenants/{org}/extensions/ui`, and the registry hands the
console a server-relative URL back. Publish checksum-pinned or OCI-packaged
remotes so hubs can enforce integrity (cosign verification on OCI sources is
enabled hub-side via `INARI_UI_EXTENSION_VERIFY`). See the
[operator guide](../operator-guide/extensions.md) for the install flow.
