# DORA delivery metrics

Track DORA’s five software delivery metrics for the Inari platform as one service, not per developer and not as a target for gaming. Definitions follow the [DORA guide](https://dora.dev/guides/dora-metrics/).

| Metric | Inari definition | Initial evidence source |
| --- | --- | --- |
| Change lead time | Time from a change’s commit on `main` to its stable production deployment | Git commit timestamp + reviewed deployment timestamp |
| Deployment frequency | Number of stable production deployments per week | Reviewed deployment history |
| Failed deployment recovery time | Time from a failed stable deployment requiring immediate intervention to restored service | Incident start + recovery evidence |
| Change fail rate | Stable deployments requiring immediate intervention ÷ all stable deployments | Deployment + incident records |
| Deployment rework rate | Unplanned deployments caused by a production incident ÷ all stable deployments | Incident-linked hotfix/rollback deployments |

RC, edge, preview, test, and diagnostic executions are **not production deployments**. A green Release PR gate alone is not deployment evidence. Stable deployment PR automation is deferred, so the first baseline is a manual monthly review; no metrics service is required.

The [M2 adoption analytics architecture](../architecture/adoption-analytics.md) can present these reviewed monthly results with exact UTC calendar-month boundaries. The current workspace has no persisted reviewed machine-readable DORA result source or reliable organization-attribution feed, so its organization and instance APIs return `unknown/no_reviewed_result` with null values. They do not derive DORA from deployment/adoption facts, invent zeros or estimates, or perform real-time recomputation. Supplying a real reviewed source or adding a manual result-import contract requires separate approval.

## Operating practice

1. Record each stable deployment’s commit, reviewed approval, start/end timestamps, outcome, and incident link when applicable.
2. Review all five metrics monthly as one delivery team. Look for constraints, not individual rankings.
3. Start with a three-month baseline where available. Do not invent missing history.
4. Use small release batches, expand/contract migrations, OCI immutability, and Git-revert rollback to improve the system.
5. Do not compare Inari with unrelated applications or turn these measurements into a personal performance score.

A release does not get credited merely for improving one metric. Evaluate speed and stability together and document the improvement experiment and result.
