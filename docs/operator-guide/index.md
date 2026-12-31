# Operator Guide

Documentation for **platform engineers and operators** running the Inari control plane and platform cluster.

## Contents

- [Day-0 bootstrap](bootstrap.md) — install the platform cluster and control plane from `inari-helm-charts`
- [Backup & restore (DR runbook)](backup-restore.md) — PostgreSQL PITR/WAL, OpenFGA and Keycloak recovery; coordinated live evidence is **NOT EXECUTED**
- [Recreate pre-SaaS PostgreSQL and OpenFGA](recreate-pre-saas-iam.md) — **destructive, pre-SaaS-only** clean-slate recreation with independent approval and no migration/backfill path; live execution is **NOT EXECUTED**
- [Resource-oriented IAM operations](resource-iam.md) — reviewed plan/apply, optional per-org four-eyes approval, bounded inspection, and recovery
- [Event and authorization maintenance](event-and-authorization-maintenance.md) — outbox replay/pruning, canonical OpenFGA rebuild/verify, and post-GA additive model rollout
- [High availability](high-availability.md) — 99.9% REST/API and agent-control target, with kubeproxy outside that claim; live evidence is **NOT EXECUTED**
- [Metrics, SLIs & SLOs](metrics-and-slos.md) — catalog semantics, canonical service queries, sample gates, external-only evaluation defaults, and technical-only interpretation
- [Metrics interpretation runbooks](runbooks/index.md) — bounded API/auth, agent, outbox/DB, kubeproxy/kubectl, and extension/export diagnostics
- [Fleet rollouts & agent upgrades](fleet-rollouts.md) — ClusterSets, staged rollouts, drift detection, upgrade channels
- [Policy packs](policy-packs.md) — request-time OPA, render-time checks, Kyverno/CEL admission packs, exemptions
- [Tenant Zone vending](tenant-zones.md) — management-account setup, `tenant-zone-aws` flow, decommission
- [Cluster lifecycle](cluster-lifecycle.md) — states, cordon, decommission

Also see:

- [Threat model](../security/threat-model.md) — security posture per trust zone
- [Load test report](../ops/load-test-v1.md) — numeric v1 scale gates and results; currently **NOT RUN — RELEASE BLOCKED**
- [Service metrics assessment](../ops/metrics-assessment.md) — canonical catalog, current-state baseline, consumer updates, and implementation evidence index
- [Upgrade/downgrade drill](../ops/upgrade-downgrade-drill.md) and [fleet rollout game-day](../ops/fleet-rollout-gameday.md) — M4 drill notes
- [Release process](../ops/release-process.md)
