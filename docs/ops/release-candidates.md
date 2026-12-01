# Bundle release candidates and immutable E2E

Use this runbook to create, test, repair, and promote an **inari-release-bundle** RC. Only the bundle has an RC channel; server, agent, and UI remain stable-only. [ADR-0018](../adr/0018-release-candidates-and-rc-pinned-e2e.md) records the design and [the bundle guide](https://github.com/7K-Inari/inari-release-bundle/blob/main/docs/release.md) contains repository-specific details.

## Channel and artifact contract

| Artifact | Bundle E2E reference | Required assurance |
| --- | --- | --- |
| Server | `ghcr.io/7k-inari/inari-server:X.Y.Z` | stable source tag, cosign, SBOM, SLSA |
| Kubeproxy | `ghcr.io/7k-inari/inari-kubeproxy:X.Y.Z` | stable source tag, cosign, SBOM, SLSA |
| Server OpenAPI | `ghcr.io/7k-inari/inari-server-openapi:X.Y.Z` | stable source tag, cosign |
| Agent | `ghcr.io/7k-inari/inari-agent:vX.Y.Z` | stable source tag, cosign, SBOM, SLSA |
| Agent chart | `oci://ghcr.io/7k-inari/charts/inari-agent:X.Y.Z` | exact stable version and OCI digest |
| Console | `ghcr.io/7k-inari/inari-ui-bundle:X.Y.Z` | stable source tag/contract, cosign, SBOM, SLSA |
| Bundle charts | `oci://ghcr.io/7k-inari/charts/<chart>:X.Y.Z-rc.N` | immutable RC chart version and package/OCI digest |

Edge remains per-main development publication and is never a bundle E2E input. Component versions are deliberately stable and explicitly locked; this is not a stable fallback. Component RCs and other component prereleases are invalid. Bundle RCs never move `latest` or major/minor aliases.

## Prerequisites

- Land implementation changes with bundle `prerelease: false`; confirm ordinary component stable/main/edge CI is unchanged.
- Configure the existing `RELEASE_PLEASE_TOKEN` in the **bundle**. Prove that generated Release PR opened **and synchronize** events trigger checks; `GITHUB_TOKEN` alone is not proof.
- Configure bundle `ARGO_TOKEN` as the full Bearer header for `e2e-submitter` and apply the Argo/RBAC changes before the first RC PR.
- After a real green run, require its actual candidate and integration check contexts in branch protection. No second release detector or component RC workflow is required.

## 1. Create a bundle RC

### Select existing stable components

Choose already-published signed stable releases. No component release is created by this flow. Generate the reviewed selection using the actual versions (these values are examples):

```sh
cd inari-release-bundle
oras login ghcr.io
scripts/rc-candidate.sh lock \
  --server 4.1.0 \
  --agent 0.5.1 \
  --console 2.0.0 \
  --output rc-candidate.lock.json
jq . rc-candidate.lock.json
node --test scripts/tests/rc-candidate.test.mjs
```

The helper resolves every source tag/full commit and artifact digest and writes the canonical lock hash into all chart `inari.io/candidate-lock-hash` annotations. Review the lock and chart annotation diff together.

The console's `inariServerSpecVersion` must be strict stable. It may differ from the selected stable server version; the resolver records the exact contract and E2E tests the actual pair. Do not create an RC UI/server contract mode.

### Request the RC through release-please

Set the bundle's top-level `prerelease` to `true`, then run:

```sh
scripts/rc-candidate.sh channel --channel rc
```

Commit the config, lock, and chart metadata through a normal reviewed PR with a releasing title such as `fix(release): request bundle RC`. Release-please owns the resulting chart versions, RC Release PR, and changelogs.

Root-only config/lock commits do not reach grouped Helm packages in release-please 17.6.0, and `always-update` cannot create a candidate without a user-facing package commit. The tracked chart channel/lock annotations provide that input without becoming a parallel version-bump system. Do not hand-edit versions or generated changelogs.

Confirm RC chart versions, stable appVersions, stable console `bundle.tag`, stable agent recommendation, `release-channel: rc`, and the current lock hash. Opening or updating the bundle RC PR runs `release-e2e.yaml` → `e2e-candidate.yaml` → Argo `e2e-stack`, plus source-SHA server integration. An update stops stale Argo runs before resolution and creates a fresh candidate/result.

For the next RC, land bundle fixes normally. To select a newer existing stable component, use its ordinary stable chart sync, regenerate the lock, and review the lock/hash update. A lock-only correction also updates the tracked candidate-hash annotations. Never retag an earlier bundle RC.

## 2. Read tests and evidence

The PR/check summary and Actions artifact show:

- candidate ID, reviewed lock hash, and `componentChannel: stable`;
- every stable component version, source tag/full commit, and image/chart/OpenAPI digest;
- bundle RC source/chart package hashes or published chart digests;
- the console's exact stable server-contract version;
- Argo link/UID, integration/tunnel results, and S3 prefix.

Use the candidate ID to compare results. It excludes run-attempt metadata, so the same artifacts keep the same ID. In S3, inspect `e2e/<workflow-uid>/candidate.json`, `manifest.txt`, `run-outcome-junit.xml`, suite JUnit, Playwright HTML/JSON/traces, fuzz replay files, scan reports, and chaos evidence. Final candidate JSON includes the Argo submission metadata.

Nightly/weekly schedules select only the highest published bundle RC matching the reviewed lock and metadata, using arbitrary-precision SemVer ordering. Before one exists they fail red and non-blocking; they never choose a stable bundle to stay green.

## 3. Rerun

For an infrastructure flake on a Release PR:

```sh
gh run rerun <run-id> --failed --repo 7K-Inari/inari-release-bundle
```

The same PR head and lock produce the same candidate ID. For an artifact, contract, or digest change, explicitly select a different existing stable component or land a bundle fix and review the new lock/metadata.

Scheduled first attempts record their selected bundle tag in the `rc-candidate-<run-id>-1` Actions artifact. Later attempts recover and fully revalidate that tag/SHA and its chart/component digests, so a newer publication between attempts is not followed. If the first candidate artifact is unavailable or expired, start a new run.

## 4. Repair failures

- **Missing lock/artifact:** select another published stable component or correct the explicit lock. Do not use main, edge, or a component RC.
- **Moved source tag/digest mismatch:** treat the artifact as non-immutable and select a different stable release.
- **Non-stable UI contract:** select a console stable release with a strict stable `inariServerSpecVersion`.
- **UI/runtime incompatibility:** select a compatible stable pair through the normal component stable-release process.
- **Chart mismatch:** run stable-only `chart-sync.yml` with the exact `X.Y.Z` component version, then let release-please update the bundle RC PR.
- **Channel/lock annotation mismatch:** regenerate bundle metadata; do not edit release-please versions.
- **Signature/SBOM/SLSA failure:** repair the stable publisher; never disable verification or substitute unsigned edge artifacts.
- **Scan failure:** select a fixed stable component or follow the reviewed Harbor allowlist process.
- **Test failure:** fix the owning bundle/component through its normal stable process.
- **Stale result:** read the newest PR-head result only.
- **Submission/RBAC failure:** validate `ARGO_TOKEN`, rendered candidate JSON, and submitter stop permissions.

## 5. Promote only the bundle to stable

Promotion is a later deliberate stable cycle, not an RC rehearsal step:

1. Keep the stable component selection unchanged and set bundle `prerelease: false`.
2. Run `scripts/rc-candidate.sh channel --channel stable`; this changes tracked chart annotations and clears RC lock hashes.
3. Commit through a reviewed PR titled `fix(release): promote bundle RC`. Release-please proposes stable base versions through the normal bundle Release PR.
4. Review exact stable Release E2E. Stable mode derives stable components from appVersions/recommendation and never reads the RC lock.
5. The existing human merge gate remains the only publication gate. No component promotion is involved.

## 6. Abandon and clean up

Close superseded RC PRs and stop stale Argo runs. Retain immutable RC charts through stable promotion and the owner-approved audit window; do not retag or move `latest`. Automatic RC deletion is out of scope.

After the merged evidence changes are applied, remove the retired Actions secret and Vault entry for the old analytics importer. Any externally hosted service and its historical data are an owner decision. Future diagnostics use Argo/S3; quarantine actions use GitHub Issues.

## Live acceptance checklist

Static tests are not a live rehearsal. Capture real evidence for:

- the bundle RC PR and release-please-generated chart versions;
- signed stable component artifact URLs, reviewed lock, and candidate IDs;
- opened and synchronize PR checks, source-pinned integration, Argo UID, suites/HA/cosign/scan results, and S3 paths;
- stale-run supersession and a fresh candidate on update;
- scheduled rerun identity when a newer matching bundle RC appears;
- no bundle RC latest or major/minor alias movement and no component RC configuration.

If credentials are unavailable, stop at the first unexecuted live step and record it; do not simulate PRs, artifacts, or E2E success.
