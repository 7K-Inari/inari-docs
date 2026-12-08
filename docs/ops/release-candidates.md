# Bundle release candidates and immutable E2E

Use this runbook to create, refresh, test, repair, and promote an **inari-release-bundle** RC. Only the bundle has an RC channel. Server, agent, and UI retain their existing ordinary stable and edge pipelines; component RCs and RC-specific contract behavior are forbidden. [ADR-0018](../adr/0018-release-candidates-and-rc-pinned-e2e.md) records the owner-confirmed design, and [the bundle guide](https://github.com/7K-Inari/inari-release-bundle/blob/main/docs/release.md) contains repository-specific details.

The RC is a moving channel made of immutable revisions. Normal stable component releases advance it, every PR head has an explicit schema-v2 lock, and stable promotion consumes only the current green RC.

## Channel and artifact contract

| Artifact | Bundle E2E reference | Required assurance |
| --- | --- | --- |
| Server | `ghcr.io/7k-inari/inari-server:X.Y.Z` | published stable Release, source SHA, cosign, SBOM, SLSA |
| Kubeproxy | `ghcr.io/7k-inari/inari-kubeproxy:X.Y.Z` | published stable Release, source SHA, cosign, SBOM, SLSA |
| Runtime server OpenAPI | `ghcr.io/7k-inari/inari-server-openapi:X.Y.Z` | exact stable runtime version, digest, cosign |
| Agent | `ghcr.io/7k-inari/inari-agent:vX.Y.Z` | published stable Release, source SHA, cosign, SBOM, SLSA |
| Agent chart | `oci://ghcr.io/7k-inari/charts/inari-agent:X.Y.Z` | digest-pulled package, `version: X.Y.Z`, `appVersion: vX.Y.Z` |
| Console | `ghcr.io/7k-inari/inari-ui-bundle:X.Y.Z` | published stable Release, source SHA/contract, cosign, SBOM, SLSA |
| Console contract OpenAPI | `ghcr.io/7k-inari/inari-server-openapi:C.Y.Z` | independently locked stable contract source/digest, cosign, snapshot drift gate |
| Bundle charts | `oci://ghcr.io/7k-inari/charts/<chart>:X.Y.Z-rc.N` | immutable RC chart version and package/OCI digest |

Edge remains per-main development publication and is never a bundle E2E input. Main, edge, latest, component RCs, and other component prereleases are invalid; errors never trigger stable fallback. Bundle RCs never move `latest` or major/minor aliases, and published OCI artifacts are never mutated.

## Prerequisites

- Land implementation changes with bundle `prerelease: false`; confirm component stable and edge publication is unchanged.
- Configure the existing `RELEASE_PLEASE_TOKEN` in the **bundle**. Prove that generated Release PR opened **and synchronize** events trigger checks; `GITHUB_TOKEN` alone is not proof.
- Configure bundle `ARGO_TOKEN` as the full Bearer header for `e2e-submitter` and apply the Argo/RBAC changes before the first RC PR.
- For local lock/receipt operations, install `gh`, `git`, Helm, ORAS, `jq`, and yq v4. Run `gh auth login`; run `oras login ghcr.io` if local registry policy requires it.
- After a real green run, require its actual candidate and integration check contexts in branch protection. No new GitHub App, second release detector, or component RC workflow is required.

## 1. Create a bundle RC

### Select existing stable components

Choose already-published stable GitHub Releases and signed artifacts. No component release is created by this flow. Generate the selection using actual versions (these values are examples):

```sh
cd inari-release-bundle
scripts/rc-candidate.sh lock \
  --server 4.1.0 \
  --agent 0.5.1 \
  --console 2.0.0 \
  --output rc-candidate.lock.json
jq . rc-candidate.lock.json
node --test scripts/tests/rc-candidate.test.mjs
```

The helper requires non-draft, non-prerelease Releases; resolves source tags to full commits and artifact tags to digests; inspects the digest-pulled agent chart; and runs the UI's own snapshot drift check against the digest-pulled contract OpenAPI artifact.

The schema-v2 lock records the console contract's version, source tag/SHA, and OpenAPI digest independently of the selected runtime server. Those versions may differ. Do not require numerical equality or create an RC UI/server contract mode; the actual selected pair must pass full E2E.

The helper writes canonical JSON and its SHA-256 hash into every chart's `inari.io/candidate-lock-hash` annotation. Review pins, lock, and annotations together.

### Request the RC through release-please

In a normal reviewed PR, set top-level `prerelease` to `true`, add the lock, and run:

```sh
scripts/rc-candidate.sh channel --channel rc
git diff -- release-please-config.json rc-candidate.lock.json 'charts/*/Chart.yaml'
```

Use a releasing title such as `fix(release): request bundle RC`. Release-please owns the grouped RC Release PR, every `X.Y.Z-rc.N` version, and generated changelogs. Starting a new RC window removes any completed promotion receipt; it does not edit versions.

Root-only config/lock commits do not reach grouped Helm packages in release-please 17.6.0, and `always-update` cannot create a candidate without a package change. Tracked channel/lock annotations provide that input without becoming a parallel version-bump system.

Confirm RC chart versions, stable server/console appVersions, stable console `bundle.tag`, stable agent recommendation, `release-channel: rc`, and the current lock hash on all four charts. Opening or updating the bundle RC PR runs `release-e2e.yaml` → `e2e-candidate.yaml` → Argo `e2e-stack`, plus source-SHA server integration. An update stops stale Argo runs before resolution and creates fresh candidate/result evidence.

A maintainer may merge the green RC Release PR to publish immutable bundle RC charts. This is not a stable release and does not move stable aliases.

## 2. Refresh and hotfix the active RC

### Automatic server and UI updates

The existing server/UI stable publishers dispatch exact `appversion-bump` events only after publication. While RC is active, bundle `chart-sync.yml` updates the triggering stable pin, regenerates the complete lock and every chart lock hash, and commits/pushes all changes together with `RELEASE_PLEASE_TOKEN`.

The workflow is serialized and checks its base main SHA before the only push. A moved main aborts without pushing; rerun against newest main. Missing/non-stable Releases, unavailable artifacts, moved digests, contract drift, and chart parity failures also push nothing. Release-please then synchronizes the RC PR and triggers fresh E2E. In stable mode, sync retains its existing pin-only behavior.

### Manual exact-version repair

Agent has no bundle dispatch, so refresh it manually after ordinary stable publication. Use the same path for missed server/UI events:

```sh
gh workflow run chart-sync.yml --repo 7K-Inari/inari-release-bundle \
  -f chart=inari-server -f version=3.1.1
gh workflow run chart-sync.yml --repo 7K-Inari/inari-release-bundle \
  -f chart=inari-console -f version=2.0.1
gh workflow run chart-sync.yml --repo 7K-Inari/inari-release-bundle \
  -f chart=inari-agent -f version=0.5.2
```

Re-dispatching the current version repairs stale lock metadata. An identical result is a no-op. No autonomous latest polling is used.

### Server hotfix example

If server `3.1.0` fails bundle E2E:

1. Fix server through its normal main/review flow and publish ordinary stable `3.1.1`. Do not create a server RC.
2. Let the existing post-publish dispatch run, or use the manual server command above.
3. Verify that one atomic commit changes server `appVersion`, server/kubeproxy/runtime-OpenAPI lock metadata, and all chart lock hashes while agent and console remain unchanged.
4. Review the resulting Release PR `synchronize` check. It runs full stack, API-schema, Playwright, HA, signature, and scan gates against the new exact head.
5. Publish or promote only the new green head. Never retag the failed RC.

## 3. Read tests and evidence

For run `<run-id>` and attempt `<attempt>`, Actions retains:

- `rc-candidate-<run-id>-<attempt>` with `candidate.json` and `candidate.md`;
- `rc-candidate-result-<run-id>-<attempt>` with final conclusion, source-pinned integration result, candidate/lock/head/run identity, Argo name/UID, S3 prefix, and evidence hashes.

```sh
gh run download <run-id> --repo 7K-Inari/inari-release-bundle \
  --name rc-candidate-<run-id>-<attempt>
gh run download <run-id> --repo 7K-Inari/inari-release-bundle \
  --name rc-candidate-result-<run-id>-<attempt>
jq . candidate.json candidate-result.json
```

The candidate includes stable release URLs, source tags/full SHAs, component and contract digests, exact bundle source, chart package/published OCI digests, and normalized `contentDigest` values. Candidate IDs exclude attempt metadata, so identical artifacts retain the same ID.

In S3, inspect `e2e/<workflow-uid>/candidate.json`, `manifest.txt`, `run-outcome-junit.xml`, suite JUnit, Playwright HTML/JSON/traces, fuzz replay files, scan reports, and chaos evidence. Final candidate JSON includes Argo submission metadata. Published charts also have `chart-release.json` with channel, lock/content/OCI digests, and promotion provenance when applicable.

Scheduled behavior:

- **Inactive (`prerelease: false`):** nightly/weekly/upgrade report `RC channel inactive` and skip candidate/Argo work successfully. Nightly GitHub Issues quarantine maintenance still runs.
- **Active:** select only the highest published immutable bundle RC matching the active lock/metadata, using arbitrary-precision SemVer ordering.
- **Active but unpublished:** fail red and non-blocking. Never substitute stable, main/edge, an older lock, or a lower RC.
- Existing nightly suite/tunnel/fuzz and weekly load/chaos policies remain unchanged.

## 4. Rerun without changing identity

For an infrastructure flake on the same Release PR head:

```sh
gh run rerun <run-id> --failed --repo 7K-Inari/inari-release-bundle
```

Do not follow newer artifacts midway through a rerun. The same PR head, lock, sources, and digests retain the candidate ID. Scheduled first attempts record their selected bundle tag in `rc-candidate-<run-id>-1`; later attempts recover and fully revalidate that tag/SHA and its chart/component digests even if a newer RC appears. If first-attempt evidence is unavailable or expired, start a new run.

## 5. Repair failures

| Failure | Required repair |
| --- | --- |
| Missing, draft, or prerelease component Release | Select an ordinary published stable release; never rename an edge/component RC |
| Release exists but artifact is not ready | Retry exact-version chart sync later; failed resolution pushes nothing |
| Moved source tag/digest | Treat it as non-immutable and select a different stable release |
| Contract version/source/digest mismatch | Regenerate the lock from the console stable release and its actual stable contract |
| Console snapshot drift | Use the normal UI stable contract-sync/release process; no RC contract mode |
| Agent chart/package/recommendation mismatch | Run exact stable `inari-agent` sync; never fall back to `latest` or a tag-only install |
| Server/console chart or `bundle.tag` parity | Run exact stable sync for the owning component |
| Channel/candidate-hash mismatch | Regenerate channel/lock metadata; never edit a release-please version |
| Signature/SBOM/SLSA failure | Repair the stable publisher; never disable verification or substitute edge artifacts |
| Scan/test failure | Fix the owning component/bundle through its normal stable process or follow the reviewed Harbor allowlist process |
| Superseded/stale run | Review only the newest PR-head candidate and result |
| Token/RBAC failure | Validate PAT event flow and Argo submit/status/stop permissions |
| Inactive schedule | Intentional skip; activate an RC window before expecting scheduled RC selection |
| Expired promotion evidence | Rerun the still-current head or create a fresh RC; S3/Argo links alone do not authorize promotion |

## 6. Promote only the current green RC

Promotion is a later deliberate stable cycle, not an implementation rehearsal step. It carries proof of the green RC; it does not independently reselect stable components.

1. Identify the current green RC PR, exact head, and successful `release-e2e` run/attempt. In a clean checkout of that RC head, run:

   ```sh
   PR=<rc-release-pr>
   RUN_ID=<successful-release-e2e-run>
   RUN_ATTEMPT=<attempt>
   RC_SHA=$(gh pr view "$PR" --repo 7K-Inari/inari-release-bundle --json headRefOid --jq .headRefOid)
   GITHUB_REPOSITORY=7K-Inari/inari-release-bundle \
     scripts/rc-candidate.sh promote \
       --pr "$PR" --bundle-ref "$RC_SHA" \
       --run-id "$RUN_ID" --run-attempt "$RUN_ATTEMPT" \
       --output rc-promotion.lock.json
   jq . rc-promotion.lock.json
   ```

2. Review the receipt. It binds the source candidate/lock, RC PR/head, workflow run/attempt, exact candidate/result artifact names and SHA-256 hashes, per-chart RC/stable versions and content digests, and Argo/S3 identity. The helper also proves that current main has the same component lock and functional chart content.
3. In a normal reviewed promotion-request PR, add the receipt, set top-level `prerelease: false`, and run:

   ```sh
   scripts/rc-candidate.sh channel --channel stable
   git diff -- release-please-config.json rc-candidate.lock.json rc-promotion.lock.json 'charts/*/Chart.yaml'
   ```

   Stable channel metadata preserves the lock hash and receipt. Never clear the lock, hand-edit a generated Release PR, or derive another component set.
4. Release-please proposes each stable base by removing exactly `-rc.N` from the receipt's RC chart version. Any non-suffix version difference, functional content change, mixed channels, or changed component lock fails closed.
5. Wait for fresh full stable Release PR E2E. It downloads and verifies the green evidence again, requires identical stable components and normalized content, and records `promotedFrom` candidate/receipt identity.
6. The existing human stable Release PR merge remains the only publication gate. Components do not change and no component promotion occurs. **Do not merge that stable PR during implementation rehearsal.**

A later component stable release or bundle functional change invalidates the receipt and requires a fresh green RC. After exact stable promotion tags exist, the completed receipt does not force later ordinary stable releases to be promotions. Starting another RC window removes completed promotion state.

## 7. Abandon and clean up

Close stale RC/promotion proposals without deleting immutable artifacts or evidence, and stop stale Argo runs. To abandon promotion, return to RC mode and regenerate the lock from current stable pins; never hand-edit generated versions or changelogs. If green evidence expired, rerun the same still-current head or create a fresh RC.

Retain immutable RC charts through stable promotion and the owner-approved audit window. Never retag an existing artifact, mutate an OCI version, or move `latest`/major/minor aliases to an RC. A mutable `rc` alias and automatic RC deletion are not implemented.

After the merged evidence changes are applied, remove the retired Actions secret and Vault entry for the old analytics importer. Any externally hosted service and its historical data are an owner decision. Future diagnostics use Argo/S3; quarantine actions use GitHub Issues.

## Live acceptance checklist

Static tests are not a live rehearsal. Capture real evidence for:

- the bundle RC PR and release-please-generated chart versions;
- stable Release URLs, source SHAs, artifact/contract/chart digests, schema-v2 lock, and candidate/result IDs;
- opened and synchronize PR checks, source-pinned integration, Argo UID, suites/HA/cosign/scan results, and S3 paths;
- an atomic refresh with unchanged other components, fresh candidate evidence, and stale-run supersession;
- scheduled selection and first-attempt rerun identity when a newer matching bundle RC appears;
- promotion receipt creation and automated stable-base/content checks, stopping before stable merge;
- no bundle RC latest or major/minor alias movement and no component RC configuration.

If credentials are unavailable, stop at the first unexecuted live step and record it. Do not simulate PRs, artifacts, or E2E success, and do not cut a component release solely for this rehearsal.
