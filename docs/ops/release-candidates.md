# Release candidates and RC-pinned E2E

Use this runbook to create, test, repair, and promote an Inari release candidate. The process never requires a stable release during RC validation. [ADR-0018](../adr/0018-release-candidates-and-rc-pinned-e2e.md) records the design; repository-specific details live in each component's `docs/release.md`.

## Channel and artifact contract

| Artifact | RC reference | Stable-only aliases | Required assurance |
| --- | --- | --- | --- |
| Server | `ghcr.io/7k-inari/inari-server:X.Y.Z-rc.N` | version/major-minor/latest | cosign, SBOM, SLSA |
| Kubeproxy | `ghcr.io/7k-inari/inari-kubeproxy:X.Y.Z-rc.N` | version/major-minor/latest | cosign, SBOM, SLSA |
| Server OpenAPI | `ghcr.io/7k-inari/inari-server-openapi:X.Y.Z-rc.N` | version/major-minor/latest | cosign |
| Agent | `ghcr.io/7k-inari/inari-agent:vX.Y.Z-rc.N` | v-version/latest | cosign, SBOM, SLSA |
| Agent chart | `oci://ghcr.io/7k-inari/charts/inari-agent:X.Y.Z-rc.N` | exact version | OCI digest + release metadata |
| Console | `ghcr.io/7k-inari/inari-ui-bundle:X.Y.Z-rc.N` | version/major-minor/latest | cosign, SBOM, SLSA |
| Bundle charts | `oci://ghcr.io/7k-inari/charts/<chart>:X.Y.Z-rc.N` | exact chart version | package/OCI digest metadata |

Edge remains per-main development publication and is never a bundle E2E input. RCs are immutable prereleases and never move `latest` or major/minor aliases.

## Prerequisites

- Land implementation changes with `prerelease: false`; confirm ordinary main/edge CI is unchanged.
- Configure the existing `RELEASE_PLEASE_TOKEN` in server, agent, UI, and bundle. It needs Release PR contents/pull-requests and chart-sync dispatch permissions. Prove that generated PR opened **and synchronize** events trigger checks; `GITHUB_TOKEN` alone is not proof.
- Configure bundle `ARGO_TOKEN` as the full Bearer header for `e2e-submitter`.
- Apply the Argo/RBAC changes before the first RC PR. No second release-please detector or new GitHub App is required when these credentials work.
- After a real green run, require its actual candidate and integration check contexts in branch protection.

## 1. Create an RC

### Server and agent

For each component, open a normal PR that changes `prerelease` to `true` with a releasing conventional commit. Release-please updates its existing Release PR to `X.Y.Z-rc.1`. Review and, when authorized, merge only that non-stable RC PR. Confirm the `release-artifacts-<version>` manifest and all required artifacts/digests exist.

For the next RC, land the fix and merge the new `rc.N+1` Release PR. Never retag an earlier RC.

### Console

Publish the server RC first, then pin UI to it:

```sh
cd inari-ui
npm run sync:api -- X.Y.Z-rc.N
npm run codegen
npm ci
```

Commit the generated snapshot/types and set UI `prerelease: true` in a normal PR. The UI contract gate requires RC/RC parity. Stable UI continues to require stable/stable parity.

### Bundle lock and Release PR

Enable bundle `prerelease: true` before component chart-sync dispatches arrive. Chart sync updates server/console appVersions and console `bundle.tag` with strict RC versions.

Generate the reviewed selection using the versions actually published (the values below are examples, not evidence):

```sh
cd inari-release-bundle
oras login ghcr.io
scripts/rc-candidate.sh lock \
  --server 4.2.0-rc.1 \
  --agent 0.7.0-rc.1 \
  --console 2.8.0-rc.1 \
  --output rc-candidate.lock.json
jq . rc-candidate.lock.json
node --test scripts/tests/rc-candidate.test.mjs
```

The helper resolves every source tag/full commit and artifact digest. Review the resulting lock through a normal PR; release-please owns the RC Release branch. Confirm chart appVersions, chart channels, and `bundle.tag` match the lock.

Opening or updating the bundle RC PR runs `release-e2e.yaml` → `e2e-candidate.yaml` → Argo `e2e-stack`, plus source-SHA server integration. A synchronize run supersedes stale checks and creates a fresh candidate/result.

## 2. Read tests and evidence

The PR/check summary and Actions artifact show:

- candidate ID and lock hash;
- every component version, source tag/full commit, and image/chart/OpenAPI digest;
- bundle source/chart package hashes or published chart digests;
- the console/server OpenAPI contract;
- Argo link/UID, integration/tunnel results, and S3 prefix.

Use the candidate ID to compare results. It excludes run-attempt metadata, so the same artifacts keep the same ID. In S3, inspect `e2e/<workflow-uid>/candidate.json`, `manifest.txt`, `run-outcome-junit.xml`, suite JUnit, Playwright HTML/JSON/traces, fuzz replay files, scan reports, and chaos evidence.

Nightly/weekly schedules select only the highest published bundle RC matching the reviewed lock. Before one exists they fail red and non-blocking; they never choose stable to stay green.

## 3. Rerun

For an infrastructure flake on a Release PR:

```sh
gh run rerun <run-id> --failed --repo 7K-Inari/inari-release-bundle
```

The same PR head and lock produce the same candidate ID. For an artifact, contract, or digest change, publish a new component RC and review a new lock instead. For a schedule whose lock changed, start a new scheduled/dispatch run rather than expecting an old run to follow it.

## 4. Repair failures

- **Missing lock/artifact:** publish the explicitly selected RC or fix the lock. Do not use stable or edge.
- **Moved source tag/digest mismatch:** treat the artifact as non-immutable; publish a new RC and update the lock.
- **UI contract drift:** re-run `npm run sync:api -- <selected-server-rc>` and publish a new console RC.
- **Chart mismatch:** run `chart-sync.yml` with the exact component version, then let release-please update the bundle RC PR.
- **Signature/SBOM/SLSA failure:** repair the publisher; never disable verification or substitute unsigned edge artifacts.
- **Scan failure:** patch and publish the next RC, or follow the reviewed Harbor allowlist process.
- **Test failure:** fix the owning component and produce the next RC.
- **Stale result:** read the newest PR-head result only.
- **Submission/RBAC failure:** validate `ARGO_TOKEN`, the rendered candidate JSON, and the submitter's narrowly scoped stop permission.

## 5. Promote to stable

Promotion is a later deliberate stable cycle, not an RC rehearsal step:

1. Set `prerelease: false` in server and agent and use their normal stable human gates.
2. After stable server OpenAPI exists, re-pin UI to that stable version, set UI `prerelease: false`, and use its stable gate.
3. Let stable chart-sync update the bundle, set bundle `prerelease: false`, and review the exact stable Release PR/E2E result.

Stable mode never reads the RC lock and never serves as an RC error fallback.

## 6. Abandon and clean up

Close superseded RC PRs and stop stale Argo runs. Retain immutable RC artifacts through stable promotion and the owner-approved audit window; do not retag or move `latest`. Automatic RC deletion is out of scope.

After the merged evidence changes are applied, remove the retired Actions secret and Vault entry for the old analytics importer. Any externally hosted service and its historical data are an owner decision outside these five repositories. Future diagnostics use Argo/S3; quarantine actions use GitHub Issues.

## Live acceptance checklist

Static tests are not a live rehearsal. Capture real evidence for:

- component and bundle RC PR URLs and release-please-generated versions;
- signed artifact URLs and digest manifests;
- reviewed lock and candidate IDs;
- opened and synchronize PR checks, source-pinned integration, Argo UID, suites/HA/cosign/scan results, and S3 paths;
- stale-run supersession and a fresh candidate on update;
- no RC latest or major/minor alias movement.

If credentials are unavailable, stop at the first unexecuted live step and record it; do not simulate PRs, artifacts, or E2E success.
