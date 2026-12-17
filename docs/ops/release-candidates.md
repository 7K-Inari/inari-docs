# Bundle release candidates and immutable validation

Only **inari-release-bundle** has stable, RC, and edge chart channels. Server, agent, and UI keep their ordinary stable and edge pipelines; component RCs are not permitted. The selected Release PR commit is the candidate—there is no custom lock file, promotion receipt, or normalized chart-content identity.

## Channel contract

| Channel | Chart version | Component inputs | Human gate |
| --- | --- | --- | --- |
| Edge | Existing per-commit forms | Existing repository development artifacts | Normal review; never a Release PR component |
| RC | `X.Y.Z-rc.N` | Existing ordinary stable component Releases | Maintainer merges the RC Release PR |
| Stable | `X.Y.Z` | Existing ordinary stable component Releases | Maintainer merges the stable Release PR |

Every execution uses exact `tag@digest` references. Main, edge, latest, component RCs, and tag-only installs are invalid. Published OCI versions are never replaced or retagged.

Required component evidence includes source commits and:

- server image, kubeproxy image, and runtime OpenAPI at the same stable version;
- agent image and chart with version/appVersion parity;
- console bundle and its independently declared stable server-contract OpenAPI artifact;
- the console’s own snapshot drift check.

The console contract version may differ from the runtime server version; numerical equality is not a compatibility test.

## Stable pin updates

Server and console publishers dispatch exact stable versions after publication. Agent uses the manual exact-version path. Bundle `chart-sync.yml` changes only server/console `appVersion`, console `bundle.tag`, or platform `agent.recommended`. It never creates a lock, changes a chart version, or adds normalized metadata.

```sh
gh workflow run chart-sync.yml --repo 7K-Inari/inari-release-bundle \
  -f chart=inari-server -f version=4.1.7

gh workflow run chart-sync.yml --repo 7K-Inari/inari-release-bundle \
  -f chart=inari-console -f version=2.2.0

gh workflow run chart-sync.yml --repo 7K-Inari/inari-release-bundle \
  -f chart=inari-agent -f version=0.7.0
```

Each sync is one atomic commit with a base-main check. Missing stable releases, moved source tags, unavailable artifacts, and compatibility failures require repair in the owning repository. Do not publish a substitute component artifact.

## Release PR validation

`release-e2e.yaml` is a thin caller for `7K-Inari/inari-tests/.github/workflows/release-smoke.yaml`. It accepts same-repository release-please PRs or a full-SHA repair dispatch and binds one exact test-control commit in addition to the bundle head:

1. reads stable pins directly from the exact bundle commit;
2. verifies stable GitHub Releases and full source commits;
3. resolves every required OCI tag to a digest and verifies it again before execution;
4. runs source-pinned server integration;
5. submits `mode=release`, `ha=false`, and `include-quarantined=false` to the existing persistent Argo environment;
6. records an immutable final result.

HA is not part of the normal release smoke gate. Normal service PR feedback creates no per-service kind cluster and performs no live setup.

### Evidence

- `release-candidate-<run>-<attempt>`: resolved components, source commits, chart versions, OCI digests, and the test-control commit;
- `release-candidate-result-<run>-<attempt>`: conclusion, integration result, head/test-control/run identity, Argo name/UID, S3 prefix, and evidence hashes.

Native candidate, JUnit, and Playwright evidence remains in Argo/S3. GitHub receives only candidate/result summaries and links; raw workflows and failure logs are not uploaded. Argo’s graph determines the result.

Current implementation evidence is release-smoke run `49936183927`. That run demonstrates direct pin resolution and non-HA smoke; it does not authorize an RC/stable merge, deployment, or OCI conversion.

## Fast and targeted validation

Run all offline checks from a sibling checkout:

```sh
make -C ../inari-tests test-release-helpers
make -C ../inari-tests test-charts
make -C ../inari-tests test-split-parity
```

Run read-only preflight against an exact commit:

```sh
make -C ../inari-tests preflight \
  BUNDLE_DIR="$PWD" \
  BUNDLE_REF="$(git rev-parse HEAD)" \
  CHANNEL=rc
```

Preflight performs shell/Helm checks, deployment-drift audit, direct resolution, chart collision dry-runs, and offline Argo lint when available. It never pushes, opens a PR, submits Argo, or changes the environment. Real OCI collision rehearsals are forbidden; fake registries cover absent, identical, collision, and uncertain outcomes.

### Isolated diagnostics

The `targeted` dispatch selects exactly one runner against the existing environment, with no env-prep, seed, convergence, or unrelated suite:

- **Ginkgo:** native `--ginkgo.label-filter` with zero-spec failure, tests from `inari-tests`;
- **Playwright:** console-owned config and tests from `inari-ui`;
- **k6:** one direct scenario from `inari-server`, with no TestRun or k6-operator dependency.

Each run records exact source commits, native evidence, and `releaseCredit: false`. Implementation evidence: Ginkgo `49941265164`, Playwright `49941960540`, and a ten-second direct k6 run `49942248372`.

### Single-component override

`debug-component.yaml` accepts one `server`, `agent`, or `console` override only as exact `tag@digest`, a full source commit, and a bounded human reason. It verifies that the tag still resolves to that digest and that OCI metadata binds the artifact to the source commit. Agent overrides additionally require a matching chart `tag@digest` with version/appVersion parity. Multiple components and tag-only inputs fail closed.

The same Argo submission restores the original immutable base candidate on exit without running another suite. Debug and restoration outcomes are recorded, and all artifacts carry `releaseCredit: false`. A green override supplies no release, promotion, deployment, or scheduled-suite credit. Live use requires separately reviewed coordinates; implementation does not perform an override automatically.

## Publication and rollback

`release.yaml` and `edge.yml` use the collision-safe chart publisher. Existing different canonical chart content at a chart/version is a hard collision; equivalent content is idempotent even when legacy Helm archive timestamps differ. New packages normalize non-semantic archive metadata, and post-push verification requires exact package-byte equality. Only explicit registry absence responses are accepted; DNS, authentication, throttling, ambiguous HTTP, and other uncertain responses fail closed. `packageDigest` covers the selected package bytes, while the OCI manifest `digest` is separate. Neither is a promotion identity.

Stable publication and stable deployment remain separate approvals. A future stable publisher may open a reviewed `deploy/stable` PR, never auto-merge it, and use Git revert for deployment rollback. That automation is deferred. Production OCI source conversion is also deferred and must not substitute RC artifacts for missing stable charts.

## Repair

| Failure | Required action |
| --- | --- |
| Missing/draft/prerelease component Release | Select an existing ordinary stable release; never rename an edge/component RC |
| Missing artifact | Retry exact-version sync later; do not publish a replacement solely to satisfy validation |
| Moved source tag or OCI digest | Treat the tag as moved and select another stable release or repair the publisher |
| Console contract drift | Use the UI’s normal stable contract-sync/publication process |
| Agent chart mismatch | Repair exact stable agent chart sync; never use `latest` |
| Existing OCI version has different bytes | Stop; never delete, replace, or retag it |
| Integration/E2E failure | Fix the owning repository and validate the new exact head |
| Stale result | Review only the newest Release PR-head candidate and result |

For an unchanged infrastructure failure, `gh run rerun <run-id> --failed` is acceptable. A rerun pins its original workflow definition; after changing the caller or `inari-tests`, start a fresh dispatch instead.
