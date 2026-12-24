# Tutorial: Write your first extension

Scaffold, build, and install a minimal Inari extension with a backend plugin and a UI remote. ~45 minutes.

**Prerequisites:** Go, Node.js, and the `inari` CLI; access to a dev control plane (or the bundled mock harness); a platform engineer to install your finished extension. Read [backend extensions](../extension-authors/backend-extensions.md) and [UI extensions](../extension-authors/ui-extensions.md) first, and keep **`inari-ext-argocd`** open as the reference.

## 1. Scaffold both halves

```bash
mkdir hello-ext
cd hello-ext
inari extension init hello-ext --type backend --dir backend
inari extension init hello-ext --type ui --dir ui
```

The CLI creates a Go backend skeleton in `backend/hello-ext` and a TypeScript UI skeleton in `ui/hello-ext`. Each directory has its own `extension.yaml`. The generated declarations are required at registration:

```yaml
# backend/hello-ext/extension.yaml
spec:
  contracts:
    backend: ["inari.plugin.v1"]
```

```yaml
# ui/hello-ext/extension.yaml
spec:
  contracts:
    ui:
      hostApi: inari.ui.v1
      sdk: ">=0.1.8 <2.0.0"
```

Keep the UI range aligned with the SDK you install. Missing declarations are rejected; there is no legacy acceptance mode.

## 2. Add a backend action

Implement the plugin with `github.com/7K-Inari/inari-plugin-sdk`. The SDK supplies an authenticated identity and tenant on every call — use those values, never raw tokens:

```go
package main

import (
  "context"
  "fmt"
  "log"

  pluginsdk "github.com/7K-Inari/inari-plugin-sdk"
)

func main() {
  p := pluginsdk.New(pluginsdk.Info{Name: "hello-ext", Version: "0.1.0"})
  if err := p.RegisterAction(pluginsdk.Action{
    Name: "hello",
    Handler: func(ctx context.Context, req *pluginsdk.Request) (*pluginsdk.Response, error) {
      ac, _ := pluginsdk.AuthContextFrom(ctx)
      return &pluginsdk.Response{
        Result: []byte(fmt.Sprintf("hello %s from %s", ac.PrincipalID, ac.TenantID)),
      }, nil
    },
  }); err != nil {
    log.Fatal(err)
  }
  if err := p.Serve(context.Background()); err != nil {
    log.Fatal(err)
  }
}
```

Declare the action and contract in `backend/hello-ext/extension.yaml`:

```yaml
spec:
  backend:
    actions: [hello]
  contracts:
    backend: ["inari.plugin.v1"]
```

Use `pluginsdk.ParseBackendDeclaration` for manifest tests and the SDK testkit for in-process runtime checks. The declaration and runtime handshake are independent checks.

## 3. Add a UI slot

Register a `CatalogCardBlueprint` through `createExtension` in `ui/hello-ext/index.tsx`:

```tsx
import { CatalogCardBlueprint, createExtension } from '@7k-inari/ui-plugin-sdk';

export default createExtension({
  manifest: { name: 'hello-ext', version: '0.1.0', kind: 'ui' },
  slots: [
    CatalogCardBlueprint({
      name: 'hello-card',
      component: HelloCard, // calls the backend through the SDK helper
    }),
  ],
});
```

`createExtension` derives the emitted slot list and stamps the compiling SDK's `contracts.ui` declaration before validation. The registry's `extension.yaml` must still contain its declaration. The console rejects missing, malformed, mismatched, or unsupported registry/remote declarations without exposing slots.

## 4. Run local checks

Use each module's native toolchain:

```bash
(cd backend/hello-ext && go test ./...)
(cd ui/hello-ext && npm install && npm run build)
```

For host/slot development, use the SDK harness and mocked fixtures described in the [UI extension guide](../extension-authors/ui-extensions.md). Test every slot and the backend action before publishing.

## 5. Package

Build the backend image and UI remote with their module toolchains, publish checksums, and sign the OCI artifacts with cosign. Follow [packaging & governance](../extension-authors/packaging-governance.md) for digest pinning, trust tiers, and signature policy. The released CLI scaffolds extensions; packaging remains the module/release pipeline's responsibility.

## 6. Install

A platform engineer registers the backend with `manifest.spec.contracts.backend` and the UI descriptor with top-level `contracts.ui`. The console's **Extensions → Add remote** flow submits the declaration from its installed UI SDK. Registration rejects missing or invalid declarations before registry side effects.

After the backend handshake and strict registry/remote compatibility checks succeed, the card appears on catalog items and `/api/extensions/hello-ext/*` answers only for users with `extensions:invoke:hello-ext`. A registry-list failure appears as an error with **Retry**, not as a false empty installation list.

## Where next

- Realistic backend: actions on tenant clusters via the SDK's dispatch helpers — mirror how `inari-ext-argocd` tunnels ArgoCD actions over the agent stream.
- More slots: `ClusterTab`, `InstanceAction`, `FormWidget`, `Page` ([blueprint reference](../extension-authors/ui-extensions.md)).
- Governance: [packaging & trust tiers](../extension-authors/packaging-governance.md).
