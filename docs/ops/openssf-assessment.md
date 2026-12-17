# Focused OpenSSF assessment

This is a focused self-assessment for the solo-maintainer release pipeline, not an OpenSSF Best Practices badge claim. Use it to identify concrete gaps without expanding scope into a new compliance platform.

## Current evidence

| Area | Current control and evidence |
| --- | --- |
| Version control and review | GitHub PRs; stable and RC publication requires a human Release PR merge |
| Change validation | Component CI, external chart/release helpers, direct stable-pin resolution, non-HA persistent Argo smoke |
| Artifact integrity | Exact `tag@digest` execution, collision-safe OCI publication, tag immutability, existing cosign/SBOM/SLSA component publishers |
| Workflow permissions | Explicit least-privilege `permissions`; the release gate forwards only `ARGO_TOKEN`, never the release-please private key |
| Action dependencies | Existing actions are pinned by full commit SHA where reviewed; remaining exceptions are assessment findings, not silent passes |
| Tests | Unit/integration coverage plus isolated Ginkgo, Playwright, and k6 diagnostics; no test is silently reduced to a source-shape grep |
| Vulnerability reporting | Repository security contact and issue history must remain public and monitored |
| Documentation | Stable/RC/edge contract, failure repair, migration, accessibility, and recovery runbooks |

Reference live evidence: bundle release-smoke run `49936183927`, isolated Ginkgo run `49941265164`, and isolated Playwright run `49941960540`. These runs validate execution; they do not prove production deployment or full OpenSSF conformance.

## Review checklist

1. **Scorecard review:** run OpenSSF Scorecard against `inari-release-bundle`, `inari-tests`, and the three component repositories. Record token permissions, branch protection, pinned dependencies, signed releases, provenance, dependency-update tooling, code review, CI tests, and SAST results.
2. **Best Practices review:** check public security reporting, stable build reproducibility, test policy, static/dynamic analysis, vulnerability response, and release integrity. Mark each item pass, gap with owner, or not applicable with a reason.
3. **Secrets and logs:** verify no private key or raw failure log is forwarded or uploaded. Sanitized diagnostics still require human review before sharing.
4. **Human gates:** confirm RC/stable publication cannot auto-merge and diagnostic runs grant no release or deployment credit.

## Deferred, explicitly not claimed complete

- Chart signing and a uniform artifact-signing policy for every chart channel.
- Broader kubeconform coverage and dependency-policy/tooling changes.
- Scheduled fuzzing, broader SAST/DAST coverage, and any badge application.
- Production OCI source conversion and stable deployment automation.

Record each gap with an owner and a reviewed follow-up. Do not paste a badge or mark these items complete because the release gate is green.
