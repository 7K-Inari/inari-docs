# v1 cleanup assessment

**Document type:** living assessment ledger
**Source assessment:** Kandev task `e4ca7633-5c19-4b21-9c79-6801253532ff`
**Initial ledger:** 2026-12-18
**Current release state:** W5 contract implementation merged; PR F offline closeout is under review; agent 0.7.2 publication is **BLOCKED**; live evidence **NOT EXECUTED**

This ledger is the finding-level index for the coordinated pre-v1 cleanup. It records target disposition separately from current state so planned work is never presented as completed. Owning children update PR links and verification as their work lands; W6 supplies final live verdicts.

## Status and close rules

- **planned:** approved work with an owner, but no merged implementation or verified result yet.
- **in progress:** an owning change is under review or partial verification exists.
- **removed / verified:** the obsolete behavior is gone and the linked verification passes on the coordinated candidate.
- **retained:** behavior is deliberate and protected by the stated rationale and regression checks.
- **deferred:** not v1 implementation scope; an owner and evidence-based or user-approved revisit trigger are mandatory.
- **blocked:** a dependency or failed required gate prevents completion.

P0 architecture findings cannot move to deferred to preserve a release date. A deferred P1 requires an explicit owner and reason. No row closes from a keyword search or CI-only result when live evidence is required. Newly discovered candidates are appended with a stable ID rather than silently discarded.

## Confirmed cleanup findings

All implementation PRs are pending unless linked by the owning child.

| ID | Finding / source | Target disposition | Current state | Owner / wave | Verification, rationale and PR/follow-up |
| --- | --- | --- | --- | --- | --- |
| F01 | Seventeen duplicate `authorizeOrg` implementations and nine unique-violation helpers in `inari-server/internal/`. | Remove duplication through shared tested helpers. | planned | Server dedupe / W1 | Focused authz/error tests. Audit and tenancy variants remain specialized; approvals fallback preserved. PR pending. |
| F02 | Duplicate scaffold, singular identity-provider and audit REST surfaces in `internal/scaffold`, `internal/tenancy` and `internal/auditapi`. | Remove compatibility surfaces and use canonical generated contracts. | planned | REST/UI / W4 | Route parity and generated-client tests. Canonical scaffold behavior and specialized audit machine authorization retained. PR pending. |
| F03 | Optional extension declarations across API, server, both SDKs and console. | Require valid supported declarations. | removed / verified offline | Contract reset / W5 | Server A/D [#270](https://github.com/7K-Inari/inari-server/pull/270)/[#272](https://github.com/7K-Inari/inari-server/pull/272), API C [#112](https://github.com/7K-Inari/inari-api/pull/112), SDK B/D [#114](https://github.com/7K-Inari/inari-ui-plugin-sdk/pull/114)/[#62](https://github.com/7K-Inari/inari-plugin-sdk/pull/62), console E/U [#285](https://github.com/7K-Inari/inari-ui/pull/285)/[#286](https://github.com/7K-Inari/inari-ui/pull/286). Missing declarations fail `contract_required`; malformed/unsupported/mismatch stay distinct. Runtime handshake and support intersection retained. Public tags and offline evidence are indexed below. |
| F04 | Tunnel v1 source/generated/test/docs residue; v2 lacks several v1-only cases. | Remove v1 after porting relevant coverage. | removed / verified offline; gate restoration blocked on W6 | Contract reset / W5 | API C [#112](https://github.com/7K-Inari/inari-api/pull/112) deleted tunnel v1 and ported the six cases plus repeated-header smoke coverage. Generated Go/TS/OpenAPI checks passed at public v0.9.0. The path-scoped Buf exception remains at v0.9.0; W6 must remove it and run the unmodified gate. |
| F05 | Forty-six legacy migrations, dual Git stores/backfills, retired FGA relation sweep and legacy verification exception. | Fresh current-only baseline and current stores/evidence. | planned | Schema / W2; authz recovery / W3 | Fresh/idempotent/concurrent boot and safe old-schema rejection. Missing runtime eligibility fails closed; desired-vs-actual FGA convergence retained. PR pending. |
| F06 | Deprecated GitHub installation ID/cache seed and unused `ErrClusterSetNotFound` alias. | Remove deprecated seed and alias. | planned | Schema / W2; server dedupe / W1 | Runtime per-org installation discovery and direct `fleetmanager.ErrNotFound` behavior verified. PR pending. |
| F07 | Agent `registrationReset` Job, legacy kubectl image and reset-only pod-delete RBAC. | Remove reset path and unnecessary RBAC. | planned | Build hygiene / W1 | Rendered chart has no reset Job or reset-only pod deletion. Tunnel impersonation RBAC stays separate. PR pending. |
| F08 | UI `Wire*`/inline response drift, stale activity fallback and `config.repo` used for scaffold Git organization. | Use generated OpenAPI types and dedicated field. | removed / verified offline; narrow mirror gaps owned by W6 | REST/UI / W4; contract dependencies / W5 | Console E [#285](https://github.com/7K-Inari/inari-ui/pull/285) synced released server 4.2.0 with no generated drift and removed the audit shim; semantic U [#286](https://github.com/7K-Inari/inari-ui/pull/286) landed separately. Adapter/MSW/UI tests pass. W6 retains only the documented TemplateSummary/TemplateDetail/ItemView `scope` and RunView `commitIdentity`/`usedFallback`/`fallbackPolicy` forward mirrors until released schemas expose them. Genuine view models and activity merge limits are retained. |
| F09 | Unused UI federation/autoprefixer dependencies and 21 downgraded React hook findings. | Remove unused dependencies; restore hook rules as errors. | planned | Build hygiene / W1 | Zero-warning lint, typecheck and tests. No unrelated dependency upgrade. PR pending. |
| F10 | Documentation/build drift, including duplicate server ADR 0010 and stale NATS/tunnel/release/budget text. | Correct current documentation while preserving historical decisions. | in progress; agent publication blocked | Architecture/docs / W1; build hygiene / W1; integration / W4; contract reset / W5 | W5 PR F aligns operator/author/tutorial declarations and records the actual merged/released evidence below. ADR-0019 and expand/contract history are preserved. The agent 0.7.2 publication fault is explicitly open, not documented as released. Other-wave rows remain with their owners. |
| F11 | Unpinned lint/Go selection and irrelevant copied Renovate rules. | Align CI configuration with owning toolchains. | planned | Build hygiene / W1 | CI lint uses the approved pinned version/go.mod; no dependency changes solely for numerical parity. PR pending. |

## Architecture findings and release gates

| ID | Finding / decision | Target disposition | Current state | Owner / wave | Verification, rationale and follow-up |
| --- | --- | --- | --- | --- | --- |
| AR01 | NATS relay recovery, terminal-state and replay defects. | Replace with PostgreSQL per-handler workers, bounded retention and replay. | planned | Schema / W2; event workers / W3; integration / W4; evidence / W6 | Extended outage, crash-before-outcome and total delivery-state-loss tests plus live lag/drain evidence. [ADR-0020](../adr/0020-v1-event-delivery-and-replay.md). |
| AR02 | Missing protocol-faithful fleet harness and completed baseline. | Build harness and capture identical-shape baseline/candidate results. | planned | Fleet baseline / W1; evidence / W6 | Real registration canary, recorded distributions and S1–S5 manifests. Live runs **NOT EXECUTED**. |
| AR03 | Process-local agent session registry prevents safe multi-replica HA. | Add cluster-wide fencing directory and bounded ownership convergence. | planned | Schema / W2; agent scaling / W3; integration / W4; evidence / W6 | Two-pod duplicate-stream, stale release/renewal, owner death and rolling-drain tests. [ADR-0023](../adr/0023-agent-gateway-ownership-and-ingestion.md). |
| AR04 | Per-session command and ack-waiter polling plus repeated ID lookups. | Add commit wakeups, durable fallback, one-query resolution and batch marking. | planned | Schema / W2; agent scaling / W3; integration / W4; evidence / W6 | Notify/rollback/reconnect/fallback/idempotency tests and measured query reduction. Durable queue semantics retained. |
| AR05 | Per-item capability ingestion and delete-missing work. | Use bounded set-based statements. | planned | Agent scaling / W3; evidence / W6 | Mixed batch, duplicate, ordering, resurrection, empty-sync and replay tests. Agent chunking and 100ms/64-item coalescing retained; addon batching measurement-gated. |
| AR06 | Reconnect snapshots create no-op status writes. | Suppress material no-ops without losing genuine transitions. | planned | Agent scaling / W3; evidence / W6 | Duplicate reconnect, unmatched/cross-cluster, every material field and concurrent duplicate tests; no additional audit/outbox/notification side effects. No lossy latest-state queue. |
| AR07 | Planned token-expiry rotations reconnect synchronously. | Add bounded validity-aware jitter. | planned | Agent scaling / W3; evidence / W6 | TTL distribution/bounds, one token per session, no double rotation, cancellation and live token-rate evidence. |
| AR08 | Potential heartbeat batching, global command claims and gateway extraction. | Defer until measurements show a bottleneck. | deferred | Evidence / W6; future architecture owner | Current v1 rates do not justify these changes. W6 records query/write shares and revisit triggers. |
| AR09 | Future JetStream value for independent consumers or decoupled workers. | Retain seam; defer relay until its own triggers are met. | deferred | Evidence / W6; future ADR owner | Trigger: sustained lag/WAL/lock pressure after relational optimization, committed external consumers or failure-domain decoupling. No dual internal runtime. |
| AR10 | Direct outbound h2c agent protocol. | Retain. | retained | Agent scaling / W3; contract reset / W5; evidence / W6 | Pull-only identity, resync, backpressure, durable ACK and N/N−1 tests. No direct agent-to-NATS substitution. |
| AR11 | Incomplete OpenFGA current-state rebuild, including empty/deleted organizations. | Implement complete projection and retraction. | planned | Authz recovery / W3; integration / W4; evidence / W6 | Empty-store full allow/deny matrix with every parent and resource-target grant. [ADR-0021](../adr/0021-authorization-projection-and-recovery.md). |
| AR12 | Failed startup reconciliation can still become ready. | Composite readiness; process-only liveness. | planned | Authz recovery / W3; integration / W4; evidence / W6 | Failed critical reconciliation removes readiness without dependency-driven restart loops. |
| AR13 | Uncontrolled model creation and unverified model mirror. | Content-hash/release-pin canonical Go model and export drift check. | planned | Authz recovery / W3; integration / W4 | Unexpected drift fails; reviewed migration changes the model; generated JSON has no drift. |
| AR14 | Multi-replica cache invalidation and revocation bounds are not proven. | Require shared Redis and numeric revocation SLOs. | planned | Authz recovery / W3; integration / W4; evidence / W6 | 5s cross-pod denial, 60s Keycloak fresh-check and ≤5m JWT-only bound. Cache-outage direct checks remain fail-open. |
| AR15 | Development defaults can masquerade as production topology. | Add fail-closed production profiles and negative validation fixtures. | planned | Integration / W4; evidence / W6 | Known credentials, missing TLS/secrets, unstable issuer, disabled backups and invalid single-replica HA fail rendering. |
| AR16 | Availability claim needs production HA dependencies and a kubeproxy boundary. | Scope 99.9% to REST/API and agent control; keep kubeproxy single-replica outside it. | planned | Architecture/docs / W1; integration / W4; evidence / W6 | Zero failed REST requests for one pod/node loss, healthy agent control and separately measured kubectl interruption. [ADR-0022](../adr/0022-production-dependency-baseline.md). |
| AR17 | Recovery lacks PITR/WAL-backed numeric objectives and complete verification. | Require RPO ≤5m/RTO ≤60m and isolated full recovery. | planned | Recovery / W4; evidence / W6 | Sentinel/PITR, Keycloak runtime state, empty-FGA rebuild, event replay and agent reconnect. **NOT EXECUTED**. |
| AR18 | Schema allows cross-tenant relationships and sentinel addon scope. | Add composite tenant constraints, explicit scope and partial uniqueness; no default RLS. | planned | Schema / W2; evidence / W6 | Foundation invariant matrix and adversarial SQL/API rejection. Deliberate audit/outbox exceptions require written rationale. |
| AR19 | Audit access path and offset pagination can degrade with growth. | Add `(org_id, created_at DESC, id)` index and stable keyset pagination. | planned | Schema / W2; REST/UI / W4 | Representative EXPLAIN plans, bounded limits and canonical filter/export tests. |
| AR20 | Outbox/delivery, notification, verification and audit data lack bounded retention/archival policies. | Define measurement- and recovery-aware retention/archival. | planned | Schema / W2; event workers / W3; recovery / W4 | Replay-safe retention tests. Audit retention remains operator-owned; RPO requirements are not weakened. |
| AR21 | Notification webhook HMAC plaintext storage is sensitive. | Envelope-encrypt or use secret references. | planned | Recovery / W4 | Secret remains write-only/`json:"-"`; cryptoenvelope behavior and credential failure tests pass. |
| AR22 | PostgreSQL pool behavior relies on implicit defaults. | Set connection budgets, lifetime/idle limits, health checks and metrics. | planned | Recovery / W4; shared wiring / W4 integration | Per-component budget accounting includes listener connections and load-run saturation evidence. |
| AR23 | External Keycloak side effects can be non-resumable after DB commit. | Add durable lifecycle intents/tombstones and idempotent reconciliation. | planned | Recovery / W4 | Failure-after-commit tests prove team/member/client operations resume without orphan state. |
| AR24 | Standing Keycloak privilege and static/runtime configuration boundaries are too broad. | Reduce privilege and preserve runtime-managed resources during realm sync. | planned | Recovery / W4; integration / W4 | Least-privilege capability tests, stable issuer and Organizations/groups/cluster-client preservation evidence. Break-glass remains. |
| AR25 | Grant/revocation convergence lacks complete fresh-check and alerting evidence. | Publish SLOs and alerts; use fresh checks for sensitive paths. | planned | Authz recovery / W3; recovery / W4; evidence / W6 | Tenant deletion, credential rotation and kubectl checks meet revocation bounds; alerts fire on excessive reconciliation age. |
| AR26 | Backup/restore HTTP work depends on nats-box. | Use dedicated restricted operations tooling and remove NATS coupling. | planned | Recovery / W4; integration / W4; evidence / W6 | Backup and full restore succeed with NATS/nats-box absent. |
| AR27 | Dependency, FGA, rebuild, event, pool, backup and restore SLOs/alerts are incomplete. | Add owned SLOs, metrics and alerts as release evidence. | planned | Integration and recovery / W4; evidence / W6 | Low-cardinality series and alert tests plus live run timelines; no tenant/user/command IDs in Prometheus. |
| AR28 | “Immutable” audit wording can imply WORM/compliance storage. | Describe append-only application behavior and exportability only. | in progress | Architecture/docs / W1; evidence / W6 review | Threat model and plan state superusers can alter rows and no immutable-compliance claim is made. Documentation PR pending. |
| AR29 | Microservices, SPIFFE/mTLS, universal RLS, multi-region active-active, extra brokers and CDC/Debezium. | Defer from v1. | deferred | Future architecture owner; evidence / W6 records triggers | Requires measured need and separate user-approved decision; not a fix for the current correctness findings. |

## Deliberately retained behavior

| ID | Retained behavior | State | Owner / wave | Rationale and verification |
| --- | --- | --- | --- | --- |
| R01 | N/N−1 agents, supported/recommended ranges and unknown-event drop-and-log. | retained | Contract reset / W5; evidence / W6 | API C [#112](https://github.com/7K-Inari/inari-api/pull/112) and agent D [#110](https://github.com/7K-Inari/inari-agent/pull/110) preserve the behavior and offline contract tests. Mixed-version rolling and live evidence remain mandatory W6 gates; agent publication is separately blocked below. |
| R02 | Additive Buf breaking checks and `inari.agent.v1`, `inari.plugin.v1`, `inari.ui.v1` names. | retained; restoration gate pending W6 | Contract reset / W5; evidence / W6 | API C [#112](https://github.com/7K-Inari/inari-api/pull/112)/v0.9.0 contains only the path-scoped `proto/inari/tunnel/v1` deletion exception. W6 removes it and must prove the unmodified breaking/additive gate against the new baseline. |
| R03 | Security break-glass, cache fail-open, webhook missed-delivery fallback, per-user Git fallback and fail-closed credential behavior. | retained | Authz recovery / W3; integration/recovery / W4; evidence / W6 | Deliberate security/operations behavior; outage and credential tests prove no weakening. |
| R04 | Generated protobuf deprecation annotations. | retained | Contract reset / W5 | API C [#112](https://github.com/7K-Inari/inari-api/pull/112) regenerated through the owning tools; annotations are intentional generated output, not application copy/paste residue. No generated hand edits; generated drift checks remain. |
| R05 | CLI 256-combination Hiroba matrix and golden files. | retained | Contract reset / W5 verification | CLI D [#72](https://github.com/7K-Inari/inari-cli/pull/72) and public v0.5.3 preserve the canonical 256-combination matrix and golden files. Focused/race/build/golden checks pass; no hand deduplication or golden regeneration occurred. |
| R06 | Nine byte-identical `resolve-edge-version.sh` copies. | retained | Evidence / W6 | ADR-0015 accepts this duplication. Verify identity; centralization needs shared workflow/inari-tests ownership and separate review. |
| R07 | Both Deploys and Resources console views. | retained | REST/UI / W4 | IA consolidation is a product/design task, not a compatibility deletion. |
| R08 | Local-development modes and operational auth options, including static Vault auth. | retained | Integration/recovery / W4 | Replacement is not proven. Production validation must not remove supported local development behavior. |

## W5 merged and released evidence

The following PRs are merged and form the actual W5 source history. Merge commits identify source provenance; they are not production deployment evidence.

| PR | Scope | Merge commit |
| --- | --- | --- |
| Server A [#270](https://github.com/7K-Inari/inari-server/pull/270) | Strict backend/UI declaration policy before the API reset | `ae448cbfa02863fb234440ac0e2f16a424194c1e` |
| Server S [#271](https://github.com/7K-Inari/inari-server/pull/271) | Canonical approval/visibility semantic coverage | `9912f4c426b3f8b2cc5a1d4df4e6956a2b9d4da0` |
| UI SDK B [#114](https://github.com/7K-Inari/inari-ui-plugin-sdk/pull/114) | Strict raw/authoring UI declarations and compatibility evaluation | `1bf9a18d6cabbaf93c5b302233cddeba4d83a1dd` |
| API C [#112](https://github.com/7K-Inari/inari-api/pull/112) | Mandatory validator, tunnel-v2-only reset and generated OpenAPI/clients | `e6f0ab92b603382f6e88dada9c51fd3592aa77ec` |
| Server D [#272](https://github.com/7K-Inari/inari-server/pull/272) | Released API v0.9.0 adoption and removal of the temporary YAML adapter | `14c0de3fc2bad645ce1104fdc6dee427b779537b` |
| Plugin SDK D [#62](https://github.com/7K-Inari/inari-plugin-sdk/pull/62) | Released API v0.9.0 and strict backend declaration parsing | `d8c32fa010ee1655f5c2462b84b9ef10a58910e9` |
| Agent D [#110](https://github.com/7K-Inari/inari-agent/pull/110) | Released API v0.9.0 with retained agent/tunnel behavior | `707a32d8010f9143e19c3d6c8b6a72d63dfe5cc9` |
| CLI D [#72](https://github.com/7K-Inari/inari-cli/pull/72) | Released API v0.9.0 with unchanged scaffolds/Hiroba goldens and offline warnings | `a9a5f6d1f6b6bea5daf4eb927e41b03c06dc0888` |
| Console E [#285](https://github.com/7K-Inari/inari-ui/pull/285) | Released server/SDK pins, strict mount/registration and registry errors | `cd9352de9fc9b60a02041e0bce343cc7b99dd8e9` |
| Console U [#286](https://github.com/7K-Inari/inari-ui/pull/286) | Semantic approval/visibility consumer migration after PR E | `ec90074455d9204687676f8eb8015ef72fc26d9c` |
| Plugin metadata [#64](https://github.com/7K-Inari/inari-plugin-sdk/pull/64) | Restore manifest-mode stable 1.2.0 base and one-time recovery cutoff | `009d11ab16f837cc25b6e3eeb6072b0e3a919075` |
| Plugin cutoff cleanup [#65](https://github.com/7K-Inari/inari-plugin-sdk/pull/65) | Remove the recovery cutoff after stable v1.2.1 publication | `a20394bff21777b0c1dd218d4e7f94ed09a7e98e` |

### Public release and artifact resolution

| Component | Verified public state | Evidence |
| --- | --- | --- |
| API | **v0.9.0**, release PR [#113](https://github.com/7K-Inari/inari-api/pull/113), tag `8341862934e458f2061ec0951ecea9678b010533` | Public Go module resolution and checksums passed. |
| UI plugin SDK | **ui-plugin-sdk-v0.1.12**, tag `88aff0d251aa804ee7f27233d68f2a391b5f1faa` | Public npm `@7k-inari/ui-plugin-sdk@0.1.12` is latest and matches the console lockfile integrity. |
| Server | **v4.2.0**, release PR [#258](https://github.com/7K-Inari/inari-server/pull/258), tag `b53d7abe6a03a160e6b22d84fa3f5430b2152c78` | `ghcr.io/7k-inari/inari-server-openapi:4.2.0` manifest `sha256:cd1865764fbe34881e5f2de0fa35e1b41940cd4518c5a83821b264f549920537`; pulled `dist/openapi.yaml` SHA-256 `00c62e7c48fc8c2fb13e57a9f46177b8c6bdd3bb20a69813e6af361dae029536`. |
| CLI | **v0.5.3**, release PR [#71](https://github.com/7K-Inari/inari-cli/pull/71), tag `342010c43a6842c88d47d3c5ce2e36c165493b80` | Public non-prerelease release and archives exist. |
| Plugin SDK | **v1.2.1**, corrected release PR [#63](https://github.com/7K-Inari/inari-plugin-sdk/pull/63), tag `041d98bd46429d1fe5d2f2769abed6c62f514c8f` | `INARI_API_VERSION=v0.9.0 INARI_PLUGIN_SDK_VERSION=v1.2.1 scripts/verify-public-consumer.sh` passed with `GOWORK=off`, no replace directive and `go test -race`. Metadata #64 and cleanup #65 are indexed above. |
| Agent | **BLOCKED — v0.7.2 is not published** | Main is `f5ba2e49bec00cb4cc08f554ca63424208ce578b` with release commit/tree `9286d25b5b98ff5b506853d08ec774a32c25d3fc`, matching open #106 head `da731ee0d729ee97bc3b50802507704a0abded59`. No release workflow ran for `f5ba2e` and no `v0.7.2` tag exists. The matching trees do not repair publication. Final W5 completion remains blocked on explicit normal reconciliation. |

### W6 and forward residuals

- W6 owns removal of `proto/inari/tunnel/v1` from the API Buf exception and the unmodified breaking/additive gate against the new baseline. The released v0.9.0 exception is path-scoped; the job was not disabled.
- Live lease/single-winner behavior, protocol-faithful S1–S5 baseline/candidate results, HA/revocation, kubeproxy disruption and PITR/DR evidence remain **NOT EXECUTED** and release-blocking. W5 offline CI is not production evidence.
- Released server 4.2.0 still lacks TemplateSummary/TemplateDetail/ItemView `scope` and RunView `commitIdentity`/`usedFallback`/`fallbackPolicy`. The console retains narrow W6-owned forward mirrors and defensive view models; no generated component was invented or hand-edited.
- N/N−1, unknown-event drop-and-log, generated deprecation annotations, the CLI Hiroba matrix/goldens, and the nine documented edge-resolver copies remain deliberate retained behavior. Centralization or live acceptance requires its stated owner and evidence.

## Child and wave handoffs

| Wave | Child / Kandev task ID | Handoff |
| --- | --- | --- |
| W1 | Architecture/docs — `bee760d4-27f0-4c07-9ef6-d74ed2cf5353` | ADR-0019–0023, initial foundation review, this ledger, live-E2E runbook and scoped server decisions. |
| W1 | Server dedupe — `43c0b7ec-f482-47f6-a1a5-61d02248e377` | F01 and F06 alias; leaves the two migration-lock comments in `internal/db/db.go` to architecture/docs. |
| W1 | Build hygiene — `8da95905-a7e7-4833-97d1-ecc0313ed2fb` | F07, F09, F11 and agent release/budget documentation. |
| W1 | Fleet baseline — `a1f8cd50-176a-4c19-9174-31e4f8416a42` | Harness, canary, real load shape, preflight and baseline S1–S5; preserve failures. |
| W2 | Schema/config baseline — `7420d85e-150d-4f4a-a327-6168be4c0016` | Consume ADRs and foundation invariant matrix before freezing the fresh schema. |
| W3 | PostgreSQL event workers — `6bb93248-6e57-49e4-b183-441ee6215f55` | AR01 module implementation and recovery/retention tests; no main/shared metrics wiring. |
| W3 | Authorization recovery — `1d17f5c5-fcad-4ad3-ba1e-dc4c86315fb6` | AR11–AR14/AR25 module tests; no main wiring. |
| W3 | Agent scaling — `1d132b8a-73f8-4054-aaf4-b122dd63b7a7` | AR03–AR07 ownership, command, ingestion/status and token work; no main/shared metrics wiring. |
| W4 | Server/production integration — `e7530bba-cdea-4b3b-89f9-429389c4c86e` | Composition, shared metrics, NATS removal, production profiles and live server/chart documentation. |
| W4 | REST/UI — `82e006ad-c327-4dcf-abbf-c038c9f27fe5` | F02/F08 and audit keyset behavior; preserve canonical behavior and both views. |
| W4 | Recovery hardening — `81dba915-8044-4fb3-8f1d-e150c5a92a57` | AR17, AR20–AR27 recovery, pool, retention, HMAC, Keycloak and operations tooling. |
| W5 | Contract reset — `41bce286-0bdf-4042-8bad-d909938aafec` | F03/F04 and the narrow ADR-0019 reset; restore unmodified additive gates. |
| W6 | Integrated evidence — `fbe28f1b-bcdf-4ef2-aea9-189f65b5238b` | Execute the full runbook, append foundation results, publish verdicts and close ledger rows only with evidence. |

## New findings and final closeout

New rows use the next available `F`, `AR` or `R` identifier and include source, disposition, owner, verification and rationale. A finding discovered but not reproduced is labeled blocked or deferred with evidence, never deleted from the ledger.

Final closeout requires the [live E2E evidence](v1-live-e2e-evidence.md), restored unmodified Buf gates, all P0 rows verified, every P1 deferral owned and justified, and an explicit W6 verdict. Current overall verdict: **RELEASE BLOCKED — AGENT 0.7.2 PUBLICATION NOT RECONCILED / W6 LIVE EVIDENCE NOT EXECUTED**. PR F does not close W5 while that publication blocker remains.
