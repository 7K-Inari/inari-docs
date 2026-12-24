# Backend extensions

Backend extensions are plugins that run beside `inari-server` over a **versioned gRPC contract** (`inari-plugin-sdk`), in the hashicorp go-plugin style: handshake cookie, protocol version, checksum verification, crash isolation (plan §5.8). Use cases: ArgoCD actions, custom capability detectors, external inventory importers.

## The contract

- The protobuf contract lives in `inari-api` (`plugin/v1`). Server, SDK, and plugins pin its versions; contract CI guards compatibility.
- A plugin declares its **name, version, and protocol version** at handshake. Mismatched protocol versions are refused; the extension host runs plugins as sidecar containers/subprocesses so a crash never takes down the control plane.
- The SDK (`inari-plugin-sdk`, Go) handles the handshake, lifecycle (init/health/shutdown), and passes an **auth context** on every call: the authenticated user, their tenant, and their OpenFGA-checked permissions. You never see raw tokens.

## How requests reach your plugin

Plugin HTTP endpoints surface through the control plane's authenticated reverse-proxy path (the ArgoCD proxy-extension pattern):

```text
POST /api/extensions/<name>/<your-path>
       │  1. OIDC JWT validated (gateway)
       │  2. OpenFGA check: extensions, invoke, <name>
       │  3. Sensitive headers stripped (Authorization, cookies)
       ▼
   your plugin's gRPC/HTTP handler
```

Implications:

- **You do not do your own authn.** Treat the SDK-provided auth context as authoritative.
- Per-invoke RBAC (`extensions, invoke, <name>`) is enforced before traffic reaches you; finer-grained checks inside your plugin use the SDK's `Authorizer` helper.
- Your plugin runs with no cloud or cluster credentials. If it needs to act on a tenant cluster, it does so through the SDK's dispatch helpers (desired-state commands over the agent channel) — never via stored kubeconfigs.

## Building one

```bash
inari extension init --backend-only my-actions
```

The scaffold gives you a Go backend skeleton and an `extension.yaml` manifest. Implement the plugin with `github.com/7K-Inari/inari-plugin-sdk`, register actions, and add their names to `spec.backend.actions`. Follow the module's generated README for local Go checks and a dev control plane.

## Declaring and testing the backend contract

Every backend `extension.yaml` declares its implemented contract:

```yaml
spec:
  contracts:
    backend: ["inari.plugin.v1"]
```

Registration validates this declaration before identity or registry side effects. A missing declaration fails with 422 `contract_required`; an empty or malformed declaration fails with `contract_malformed`, and an unsupported declaration is `contract_unsupported`. There is no legacy acceptance path. The runtime handshake still verifies the actual `PluginInfo.api_version`; the declaration never selects or downgrades the runtime protocol.

Use `pluginsdk.ParseBackendDeclaration` in manifest tests and `testkit.RequireBackendContract` with the in-process client to verify runtime/declaration agreement independently. Neither helper infers a declaration from runtime state.

## Reference implementation

**`inari-ext-argocd`** is the first-party ArgoCD extension and the reference for everything above: sync/refresh/rollback plus custom Lua resource actions exposed as `InstanceAction`s, and status surfacing for the UI. If you are unsure how to structure a plugin, mirror its layout.

## Versioning

- Bump your plugin's semver independently; `spec.contracts.backend` declares the contract versions you support.
- The control plane refuses plugins whose protocol version it does not support — test upgrades against the dev harness before publishing.
- Distribute as a container image; checksums are verified at load time (see [packaging & governance](packaging-governance.md)).
