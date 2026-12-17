# 18. Bundle-only moving release candidates and immutable E2E

- Status: Superseded on 2026-12-17 by direct stable-pin resolution; retained as history
- Date: 2026-12-08 (owner-confirmed bundle-only revision; supersedes the 2026-12-01 component-RC proposal)
- Deciders: Inari platform engineering

> **Current practice:** the Release PR commit is the candidate. Stable components are resolved directly from chart pins; custom RC locks, promotion receipts, lock annotations, and normalized package identity are retired. See [Release candidates and immutable validation](../ops/release-candidates.md).

## Context

[ADR-0002](0002-release-automation-release-please.md) established human-gated stable releases and [ADR-0015](0015-release-bundle-and-edge-releases.md) established per-main edge publication. Bundle E2E nevertheless consumed floating component `main`/`edge` state. That could not answer the release question: does one reviewed, repeatable set of stable components and bundle charts work together?

The earlier design proposed component RCs before bundle RCs. The owner rejected that methodology on 2026-12-07: server, agent, and UI must retain their existing ordinary stable and edge pipelines, and every component input to a bundle RC must already be a normal published stable release. Only bundle charts carry `X.Y.Z-rc.N` versions.

The bundle RC must still be a **moving channel**: an ordinary component stable hotfix can advance the active candidate and trigger fresh E2E. Each revision must remain immutable and reproducible. Stable promotion must consume only the current green RC, not independently choose another apparently stable component set.

The evidence pipeline also depended on a separately operated ReportPortal service for JUnit import and flake mining, while Argo, S3, GitHub Actions, and GitHub Issues already retained the required operational records.

## Alternatives considered

- **Component RCs preceding bundle RCs.** Rejected by owner scope. Existing signed stable component releases are sufficient E2E inputs when explicitly selected and digest-locked.
- **Poll latest stable components.** Rejected: independently moving releases make selection nondeterministic and can form an unreviewed combination. Exact stable-release events and exact manual repair are deterministic.
- **A mutable `rc` OCI tag.** Not implemented initially. The ordered sequence of immutable `X.Y.Z-rc.N` revisions is unambiguous. An alias can be reconsidered later without changing candidate resolution.
- **Long-lived RC branches or a new release service.** Rejected: main-branch RC windows preserve one release-please lineage and the existing main-only detector.
- **A lock-review PR for every automatic stable event.** Rejected as excessive friction. Atomic bot commits advance pins, lock, and annotations; activation and promotion remain reviewed PRs, and every Release PR exposes the lock diff and evidence.
- **Dynamic in-cluster selection or a recreated kind harness.** Rejected: one GitHub-side resolver is testable, and the existing Argo WorkflowTemplate remains the executor.
- **Independent stable selection during promotion.** Rejected: it cannot prove that the tested green RC is the state being promoted.
- **Human-only green attestation.** Rejected: a machine-verifiable receipt tied to exact GitHub/Argo artifacts closes stale-run and wrong-head gaps.
- **Raw RC/stable package equality.** Rejected: versions and generated changelogs necessarily differ. Normalized functional package digests prove content equality while real package/OCI digests identify immutable artifacts.
- **Replace the analytics backend.** Rejected as unnecessary scope. Portable JUnit, Playwright output, raw evidence, Argo history, S3, and GitHub Issues cover operations.

## Decision

### Bundle-only release-please RC windows

The bundle retains manifest mode, grouped Helm packages, generated changelogs, extra-files, its sole merged-release detector, and the stable human merge gate. It uses `versioning: prerelease`, package `prerelease-type: rc.1`, and stable default `prerelease: false`. Server, agent, and UI receive no RC configuration, publication path, or RC-specific contract behavior.

A reviewed RC-request PR sets bundle `prerelease: true`, adds the stable-component lock, and sets chart channel metadata. Release-please proposes `X.Y.Z-rc.1`, then subsequent immutable revisions. RC publication never moves `latest` or major/minor aliases.

Release-please 17.6.0 grouped chart packages ignore root-only config/lock commits. Tracked `inari.io/release-channel` and `inari.io/candidate-lock-hash` annotations therefore make channel and lock changes visible to all four packages. Tooling changes only this metadata; release-please owns versions and changelogs. Promotion preserves lock provenance instead of clearing it.

### Atomic moving-channel refresh

Server and UI use their existing post-publication exact `appversion-bump` dispatches. The bundle's serialized `chart-sync.yml` applies the stable pin, resolves the complete lock, updates all chart lock hashes, and commits/pushes the changes together with `RELEASE_PLEASE_TOKEN`. A resolution failure pushes nothing. If main moves before push, the workflow aborts rather than overwriting newer channel state. Release-please synchronizes the RC Release PR, and `synchronize` triggers fresh full E2E.

Agent's stable publisher has no bundle dispatch. The same bundle workflow therefore accepts manual exact stable `inari-agent` repair and updates `charts/inari-platform/values.yaml` `agent.recommended`. Server/console use the same manual path for missed events. Same-version dispatch can repair lock metadata; an identical result is a no-op. No latest polling or agent pipeline modification is introduced.

For example, a server `3.1.0` failure is fixed and published as ordinary stable `3.1.1`. The bundle atomically selects server/kubeproxy/runtime-OpenAPI `3.1.1`, retains the existing agent/console versions, advances the bundle RC, and runs fresh E2E.

### Schema-v2 stable-component lock

`rc-candidate.lock.json` selects server, agent, and console through canonical schema-v2 JSON. Each component records an exact stable version, source tag/full commit, and required OCI digests. The console entry additionally records its stable server contract's version, source tag/full commit, and OpenAPI digest.

The resolver requires:

- non-draft, non-prerelease GitHub Releases and exact source tag/SHA identity;
- server, kubeproxy, runtime OpenAPI, agent image/chart, console bundle, and contract OpenAPI digest equality;
- digest-pulled agent chart `version == X.Y.Z` and `appVersion == vX.Y.Z`, plus platform recommendation parity;
- the locked console source's `package.json.inariServerSpecVersion` and its own snapshot drift gate using the digest-pulled contract artifact;
- RC bundle chart versions with stable appVersions/console `bundle.tag`, explicit channel annotations, and the reviewed lock hash.

The UI contract and selected runtime server may differ. Numerical equality is neither required nor a substitute for actual-pair E2E. Main, edge, latest, component RCs, arbitrary prereleases, and automatic latest-stable selection are forbidden.

For a bundle RC PR, chart source is the exact PR head and package hashes are recorded. Normalized content digests remove only chart version, channel/promotion metadata, generated changelog content, and package timestamps; dependencies, values, templates, appVersions, and all other functional content remain hashed.

### GitHub proves, Argo revalidates and executes

One shared `workflow_call` handles Release PR, nightly, weekly, upgrade, integration, and tunnel callers. It resolves once, uploads candidate evidence, runs source-pinned integration, and passes exact values to the existing Argo `e2e-stack`. Release PR updates stop older same-PR Argo submissions before resolution and revalidate the head again before submission. Fork PRs skip without secrets; `pull_request_target` is not used.

Argo independently requires `componentChannel: stable`, revalidates flattened parameters against candidate JSON, verifies server/kubeproxy/runtime and contract OpenAPI/agent/console signatures by digest, deploys `tag@digest`, checks live image IDs, and installs the agent from a local chart package whose OCI manifest/layer and metadata were verified by digest. It archives enriched candidate JSON, portable JUnit, Playwright/native diagnostics, scan results, and run manifests to S3.

The shared workflow also uploads `candidate-result.json`, binding final conclusion and integration/Argo/S3 identity to the candidate ID, lock hash, PR head, run, and attempt. A failed submit or Argo execution produces failed result evidence rather than a green promotion source.

With RC inactive, scheduled callers skip candidate/Argo work successfully; nightly quarantine maintenance still runs. With RC active, schedules select only the highest published immutable bundle RC matching the active lock and metadata. An active lock without a matching publication fails red and non-blocking. A scheduled rerun recovers and fully revalidates the first attempt's exact tag/SHA rather than following a newer publication.

### Current-green-only stable promotion

`scripts/rc-candidate.sh promote` creates `rc-promotion.lock.json` from a successful `release-e2e` PR run at the exact selected RC head. It verifies and hashes the candidate and result Actions artifacts, requires successful source-pinned integration and Argo/S3 evidence, and proves that the current main component lock and normalized functional chart content still match the green candidate.

A normal reviewed promotion-request PR adds that receipt, sets `prerelease: false`, and sets stable channel metadata. Release-please proposes only stable base versions formed by removing `-rc.N` from the receipt's RC chart versions. Stable promotion E2E downloads and verifies the source evidence again, requires identical stable components and normalized content, records `promotedFrom`, and runs the full stable gate again. It never derives another component set.

A later component release or functional chart change invalidates the receipt and requires a fresh green RC. Once exact stable promotion tags exist, the completed receipt does not turn later ordinary stable releases into promotions. Starting another RC window removes completed promotion state. The existing human stable Release PR merge remains the only stable publication gate.

### Portable evidence and quarantine only

ReportPortal integration remains removed from the bundle: Argo importer/secret, Playwright reporter/dependencies, launch parameters, credentials, and flake feed. Argo history and S3 retain run evidence. Maintainers open/dedupe `e2e-flake` issues with test identity and Argo/S3 links. GitHub-only automation retains the 14/30-day expiry and quarantine budget. No replacement analytics backend is introduced.

## Consequences

- **Easier:** ordinary stable component hotfixes move the RC without component-RC overhead; every PR head produces repeatable signed-component evidence; promotion proves current-green provenance; reruns preserve identity; operations require no separate JUnit analytics service.
- **Harder:** atomic refresh depends on the bundle PAT triggering release-please and PR checks; agent refresh is deliberately manual; full source/artifact/contract resolution adds network dependencies; promotion depends on retained Actions artifacts; digest-based agent installation needs live validation.
- **Failure behavior:** missing releases, artifact timing, moved tags/digests, contract drift, stale runs, and main races fail closed. Expired green artifacts require a same-head rerun or fresh RC. S3 links alone cannot authorize promotion.
- **Validation boundary:** fixtures and static checks do not prove a live RC. Non-stable rehearsal must capture opened/synchronize checks, candidate/result IDs, Argo/S3 evidence, scheduled selection/rerun identity, and stale-run supersession. No component release is cut solely for rehearsal, and every stable Release PR remains unmerged during implementation rehearsal.
- **Revisit if:** manual agent refresh becomes the dominant bottleneck (without weakening exact stable selection), digest deployment proves incompatible with the proxy cache (fix deployment rather than reverting to tags), or a moving bundle RC alias materially simplifies operators without weakening immutable identity.
