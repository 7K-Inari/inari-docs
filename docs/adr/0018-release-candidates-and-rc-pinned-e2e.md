# 18. Bundle release candidates and immutable E2E

- Status: Accepted
- Date: 2026-12-01
- Deciders: Inari platform engineering

## Context

[ADR-0002](0002-release-automation-release-please.md) established human-gated stable releases and [ADR-0015](0015-release-bundle-and-edge-releases.md) established per-main edge publication. Bundle E2E nevertheless consumed floating component `main`/`edge` state. That could not answer the release question: does one reviewed, repeatable set of stable components and bundle charts work together?

A bundle RC cadence must not create a parallel versioning tool, bypass the stable human gate, weaken cosign/SBOM/SLSA or the stable UI/server OpenAPI contract, or turn an RC chart into `latest`. Component repositories remain stable-only. The evidence pipeline also depended on a separately operated ReportPortal service for JUnit import and flake mining, while Argo, S3, and GitHub Issues already retained the required operational records.

Alternatives considered:

- **Component RCs preceding bundle RCs.** Rejected by the product scope: only the bundle has an RC cadence. Existing signed stable component releases are sufficient E2E inputs when explicitly selected and digest-locked.
- **Automatically test the newest stable components.** Rejected: independently moving releases can form an unreviewed combination or change during a run. Stable components are selected explicitly, never used as an error fallback.
- **A moving `rc` tag.** Rejected: it adds identity ambiguity. Explicit bundle `X.Y.Z-rc.N` chart tags and digests are sufficient.
- **Long-lived RC branches.** Rejected: they create competing release-please state and commit drift. Main-branch RC windows preserve one bundle Release PR lineage and the existing main-only detector.
- **Dynamic in-cluster resolution.** Rejected: one GitHub-side resolver is easier to test and keeps Argo templates parameter-driven.
- **Replace the analytics backend.** Rejected as unnecessary scope. JUnit, Playwright output, raw evidence, Argo history, S3, and GitHub Issues cover operations without another service.

## Decision

### Bundle-only release-please RC windows

The bundle retains manifest mode, per-package settings, generated changelogs, and its sole merged-release detector. It uses `versioning: prerelease`, package `prerelease-type: rc.1`, and stable default `prerelease: false`. Server, agent, and UI receive no RC configuration or publication path, and component chart sync remains stable-only.

A reviewed RC-request PR sets bundle `prerelease` to `true`; release-please proposes `X.Y.Z-rc.1`, then subsequent RCs. Setting it back to `false` returns to the stable base proposal. Merging any Release PR remains the human gate. Bundle RC publication emits only immutable chart tags and never moves `latest` or major/minor aliases.

Release-please 17.6.0 grouped chart packages ignore root-only config/lock commits, and `always-update` does not create a candidate without a user-facing package commit. Therefore reviewed chart annotations carry `inari.io/release-channel` and `inari.io/candidate-lock-hash`. Channel and lock tooling changes only this metadata; release-please still owns all versions and changelogs. Stable promotion changes the channel annotation and clears the RC lock hash.

### Reviewed stable-component lock

The bundle selects server, agent, and console through a normal reviewed `rc-candidate.lock.json` PR. Each entry records an exact **stable** version, source tag/full commit, and required OCI digests. A single resolver verifies:

- strict stable component versions and exact tag/SHA identity;
- server, kubeproxy, OpenAPI, agent image/chart, and console artifact digests;
- agent image/chart/recommendation parity;
- a strict stable console `inariServerSpecVersion`, recorded independently of the selected server version;
- RC bundle chart versions, stable appVersions, console `bundle.tag`, release-channel annotations, and the reviewed lock hash.

The UI and selected server versions need not be numerically equal: the existing stable UI gate permits stable/stable pairs, and E2E tests the actual pair. Missing or mismatched values fail closed. Main, edge, latest, component RCs, arbitrary prereleases, and automatic latest-stable selection are forbidden.

For a bundle RC PR, chart source is the exact PR head and package hashes are recorded. Scheduled runs select only the highest published bundle RC tag matching the reviewed lock using arbitrary-precision SemVer ordering. A scheduled rerun recovers and revalidates the first attempt's recorded bundle tag rather than following a newer publication. If none exists, the non-blocking schedule fails red. Explicit stable Release PR E2E remains separate and exact.

### GitHub resolves, Argo executes

One shared `workflow_call` handles Release PR, nightly, weekly, upgrade, integration, and tunnel callers. It resolves once, uploads evidence, runs source-pinned integration, and passes exact values to the existing Argo `e2e-stack`. Release PR updates stop older same-PR Argo submissions before resolving the new head and revalidate it again before submission. Fork PRs skip without secrets; `pull_request_target` is not used.

Argo independently requires `componentChannel: stable`, revalidates flattened parameters against candidate JSON, verifies server/kubeproxy/OpenAPI/agent/console signatures by digest, deploys `tag@digest`, checks live server/agent image IDs, and archives enriched candidate JSON, JUnit, native diagnostics, and run manifests to S3. Per-repository main CI and edge publication continue but are never bundle E2E inputs.

### Portable evidence and quarantine only

ReportPortal integration is removed from the bundle: Argo importer/secret, Playwright reporter/dependencies, launch parameters, credentials, and flake feed. Argo history and S3 retain run evidence. Maintainers open/dedupe `e2e-flake` issues with test identity and Argo/S3 links. GitHub-only automation retains the 14/30-day expiry and quarantine budget. No replacement analytics backend is introduced.

## Consequences

- **Easier:** one reviewed bundle RC produces repeatable tests of signed stable components and traceable PR feedback; component stable cadences remain untouched; reruns preserve candidate identity; operations no longer require a separate JUnit analytics service.
- **Harder:** selecting a new combination requires a reviewed lock/metadata change; digest references through Harbor/ArgoCD need live validation; schedules are intentionally red until the first matching bundle RC exists; owners must configure the existing bundle PAT and Argo token and later enable real check contexts.
- **Validation boundary:** fixtures and static checks do not prove a live RC. The first rehearsal must use real non-stable bundle PRs/charts and capture opened/synchronize checks, Argo/S3 evidence, scheduled rerun identity, and stale-run supersession. Stable merges are outside that rehearsal.
- **Revisit if:** manual stable-component selection becomes the dominant bottleneck (add reviewed deterministic selection), digest deployment proves incompatible with the proxy cache (fix the deployment path rather than reverting to floating tags), or a moving bundle RC alias would materially simplify operators without weakening identity.
