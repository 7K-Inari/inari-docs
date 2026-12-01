# 18. Release candidates and RC-pinned E2E

- Status: Accepted
- Date: 2026-12-01
- Deciders: Inari platform engineering

## Context

[ADR-0002](0002-release-automation-release-please.md) established human-gated stable releases and [ADR-0015](0015-release-bundle-and-edge-releases.md) established per-main edge publication. Bundle E2E nevertheless consumed floating component `main`/`edge` state. That could not answer the release question: does one reviewed, repeatable set of server, agent, console, and chart artifacts work together?

A second cadence must not create a parallel versioning tool, bypass the stable human gate, weaken cosign/SBOM/SLSA or the UI/server OpenAPI contract, or turn an RC into `latest`. The evidence pipeline also depended on a separately operated ReportPortal service for JUnit import and flake mining, while Argo, S3, and GitHub Issues already retained the required operational records.

Alternatives considered:

- **Automatically test the newest component RCs.** Rejected: independent publications can form an unreviewed or incoherent combination, and moving channels can change during a run.
- **A moving `rc` tag.** Rejected initially: it adds identity ambiguity without improving the required flow. Explicit `X.Y.Z-rc.N` tags and digests are sufficient.
- **Long-lived RC branches.** Rejected: they create competing release-please state and commit drift. Main-branch RC windows preserve one Release PR lineage and the existing main-only detector.
- **Dynamic in-cluster resolution.** Rejected: one GitHub-side resolver is easier to test and keeps Argo templates parameter-driven.
- **Replace the analytics backend.** Rejected as unnecessary scope. JUnit, Playwright output, raw evidence, Argo history, S3, and GitHub Issues cover operations without another service.

## Decision

### One release-please mechanism, explicit RC windows

Server, agent, UI, and bundle retain manifest mode, per-package settings, extra-files, generated changelogs, and their sole merged-release detector. Each uses `versioning: prerelease`, package `prerelease-type: rc.1`, and stable default `prerelease: false`. A reviewed RC-request PR toggles `prerelease` to `true`; release-please proposes `X.Y.Z-rc.1`, then subsequent RCs. Setting it back to `false` returns to the ordinary stable base proposal.

Merging any Release PR remains the human gate. RC publication uses the existing signed/SBOM/provenance jobs, emits only immutable RC tags, and never moves `latest` or major/minor aliases. Component RCs precede bundle testing. UI RCs require the matching server RC OpenAPI channel; stable UI still requires stable server OpenAPI. Bundle chart sync accepts strict stable or `-rc.N` versions only.

### Reviewed immutable candidate lock

The bundle selects server, agent, and console through a normal reviewed `rc-candidate.lock.json` PR. Each entry records exact version, source tag/full commit, and required OCI digests. A single resolver verifies:

- strict `X.Y.Z-rc.N` versions and exact tag/SHA identity;
- server, kubeproxy, OpenAPI, agent image/chart, and console artifact digests;
- agent image/chart version parity;
- the console source commit's server OpenAPI pin;
- bundle chart appVersions, console `bundle.tag`, and channel consistency.

It emits canonical candidate JSON, a lock hash, and a candidate ID independent of run-attempt metadata. Missing or mismatched values fail closed. Main, edge, latest, arbitrary prereleases, and silent stable fallback are forbidden.

For a bundle RC PR, chart source is the exact PR head and package hashes are recorded. Scheduled runs select only the highest published bundle RC tag matching that reviewed lock; if none exists, the non-blocking schedule fails red. Explicit stable Release PR E2E remains separate and exact.

### GitHub resolves, Argo executes

One shared `workflow_call` handles Release PR, nightly, weekly, upgrade, integration, and tunnel callers. It resolves once, uploads evidence, runs source-pinned integration, and passes exact values to the existing Argo `e2e-stack`. Release PR updates revalidate the head and stop older same-PR Argo submissions. Fork PRs skip without secrets; `pull_request_target` is not used.

Argo revalidates flattened parameters against candidate JSON, verifies signatures by digest, deploys `tag@digest`, checks live server/agent image IDs, and archives candidate JSON, JUnit, native diagnostics, and run manifests to S3. Per-repository main CI and edge publication continue but are never bundle E2E inputs.

### Portable evidence and quarantine only

ReportPortal integration is removed from the bundle: Argo importer/secret, Playwright reporter/dependencies, launch parameters, credentials, and flake feed. Argo history and S3 retain run evidence. Maintainers open/dedupe `e2e-flake` issues with test identity and Argo/S3 links. GitHub-only automation retains the 14/30-day expiry and quarantine budget. No replacement analytics backend is introduced.

## Consequences

- **Easier:** one reviewed RC produces repeatable signed-artifact tests and traceable PR feedback; stable and edge cadences remain intact; reruns preserve candidate identity; operations no longer require a separate JUnit analytics service.
- **Harder:** selecting a new combination requires a small reviewed lock PR; component-first ordering matters; digest references through Harbor/ArgoCD need live validation; schedules are intentionally red until the first matching bundle RC exists; owners must configure the existing PAT and Argo token and later enable real check contexts.
- **Validation boundary:** fixtures and static checks do not prove a live RC. The first rehearsal must use real non-stable PRs/artifacts and capture opened/synchronize checks, Argo/S3 evidence, and stale-run supersession. Stable merges are outside that rehearsal.
- **Revisit if:** manual lock updates become the dominant bottleneck (add reviewed deterministic selection), digest deployment proves incompatible with the proxy cache (fix the deployment path rather than reverting to floating tags), or a moving RC alias would materially simplify operators without weakening identity.
