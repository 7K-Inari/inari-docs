# W6 final assessment — BLOCKED, NOT ACCEPTED

**Verdict:** **BLOCKED by an actual reference warm-up required-gate failure.** No G2, final production lock, production readiness, full W6 acceptance, or parent completion is claimed. **W4 remains SKIPPED, NOT PASSED.**

## 1. Verdict matrix

| Item | Result |
| --- | --- |
| Ordinary candidate release smoke | **PASS** — run `51898481900`, bundle head `330d9f15e4c167961fcb9fb7f3c507df011fd78d`, candidate `sha256:4637ddc627ea0f3c9d94fb1fe989b64f0d69947051eb6a3d4da2a227ed03dd6d`, Argo `e2e-stack-fqvfl` / UID `185b9eed-1d5e-48f6-b8cf-2c814380e46c` |
| Real 15-minute released-agent shape | **CAPTURED** — run `e2e-v1-reference-20261226t0956-load-521258c`; internal shape SHA-256 `494725322fcffa8ed93cf9ed0aa2738143229ee34b0a4ea62b7284b3f9b20e9c`; preserved file SHA-256 `02632103f7a01d9948cc71bbe10ce1567df52a8729321ae060cc6b643f8dc3a6` |
| Reference warm-up | **FAIL** — `e2e-v1-reference-20261226t1430-load-521258c` completed **17/100** resyncs and left **83 pending** at the unchanged 120-second gate |
| Reference S1–S5 and closed epoch | **NOT EXECUTED** — no complete baseline manifest exists |
| Candidate S1–S5 and comparison | **NOT EXECUTED** — a complete reference manifest is mandatory |
| HA, full ownership, rolling/pod/node/dependency/listen-notify/revocation/readiness/kubeproxy | **NOT EXECUTED** |
| Isolated real PITR/WAL DR and permission matrix | **NOT EXECUTED** |
| 200/10000 and events-2x diagnostics | **NOT EXECUTED** |
| G2 / production readiness / parent completion | **NOT CLAIMED** |
| W4 | **SKIPPED, NOT PASSED** |

The ordinary candidate smoke is release evidence only. It is not HA evidence and does not substitute for the failed controlled reference.

## 2. Why the sequence stopped

The final timeout evidence records partial ingest, approximately **350–420 of 535 capability rows per pending cluster**, with **no database errors**. At measurement time the server was healthy at 4 GiB with zero restarts. This is a real required-gate failure, not an infrastructure pass, a healthy zero, an ACK/query mismatch, or a reason to extend the timeout.

The coordinator confirmed that reference scenarios may fail only when a complete reference manifest exists; dependent execution must stop after cleanup when a required gate fails. Therefore no candidate, S1–S5, HA/ownership, DR, or diagnostics were started. No workload reduction, 120-second extension, reference runtime mutation, or product-fix task was created.

## 3. Preserved attempt ledger

Every attempt remains a failure unless explicitly marked otherwise. No failed result was rewritten.

| Run / attempt | Outcome |
| --- | --- |
| `0556` | Aborted before mutation: original janitor was disabled. |
| `0558`, `0602` | Registration used REST-only host; pending clusters deleted with tokens burned. |
| `0619` | Registration and Connect returned 200; observer failed before shape capture on pull credentials. |
| `0634`, `0712`, `0726` | Canary failed before shape; gateway identity and cross-namespace OIDC issues diagnosed. |
| `0737`, `0740`, `0743` | Typed cluster-ID prefix in canary Vault remote path; no Secret sync. |
| `0757` | Replay negative control used REST-only host. |
| `0807` | Generic Secret subtype missing from shared helper. |
| `0816` | Persisted Secret namespace and observer arguments were wrong. |
| `0831` | Shape forward collided with OpenFGA on local port 18080. |
| `0852` | First-match pod selection targeted a disappearing pod. |
| `0909` | Real capture rejected: wire event-family labels did not match analysis labels. Preserved unmodified as invalid. |
| `0956` | Valid normalized shape captured; host cgroup OOM during multi-GB dataset generation. |
| `1101` | Keycloak rejected array-valued run attributes. |
| `1117` | OpenFGA request omitted `tuple_keys`. |
| `1129` | Simulator Deployment omitted registry pull secret. |
| `1142` | Simulator readiness failed; cleanup occurred before container logs were retained, so diagnostic retention was added. |
| `1158` | Retained diagnostics proved simulator startup exit 137 from repeated schema parsing/deep cloning. |
| `1227` | All 100 resyncs pending; diagnostics were then added. |
| `1311` | Server pods OOM-killed during full sync. |
| `1330` | 13/100 resyncs completed with server stable; 87 pending. |
| `1341` | 100 pending; scheduling did not establish a CPU-spreading benefit. |
| `1410` | 100 pending despite direct in-cluster h2c; public gateway was not the root cause. |
| `1430` | **17/100 complete, 83 pending; partial ingest with no DB errors; actual required-gate failure.** |

Earlier candidates `b75af1e9`, `6d2e1606`, and `cfd480e9` are superseded. Earlier failed run `rsv9s` remains failed.

## 4. Controls and implementation changes

- Immutable reusable test control remained `685cca6e9b10bdb5577821dc5c00f847d581871b`.
- No production runtime source fix, public release, manual tag, local kind, duplicate merge, hidden retry, threshold relaxation, or history rewrite was performed.
- Chart fixes merged: #261 required anti-affinity schema, #262 Keycloak selector, #263 two-node rollout strategy.
- Server harness fixes merged: #280–#300.
- Agent harness fixes merged: #120–#124.
- Private simulator identity at the final attempt: source `a08cd480c7ebfe8ebd3cc753b49cc7fccceb8b41`; image digest `sha256:869a775a135cecc23d0f02cf2a6e2406962bf576a6da6008ad78872f81169e00`.
- Final server harness source `c2357d043fe2d4a4cf9f167da6588d28f9feb77f`; binary SHA-256 `19b42126e3d649c85df944403f87ebc03d6f72c64430d9604243caa090c1282b`.
- All 27 preserved reference-attempt raw evidence directories were synchronized and verified byte-for-byte in private object storage. The earlier count of 26 omitted `1158`; the [evidence index](w6-agentfleet-evidence-index.md) enumerates every package.

## 5. Cleanup and restoration

- Ordinary candidate runtime restored: server `4.2.0` / `dbd489115d58960e2f09257c34a8bc409b3db30478aba1493bde271b2ab7df60`; kubeproxy `e251284ce7a85652a9f99f762afdbf7f168ace02746ff9aa4e253359be3163b1`.
- Original server resources restored (`100m` CPU and `128Mi` requests, `512Mi` limit). Original REST Service, agent HTTPRoute, and ignore-difference state restored.
- Worker 3 scheduling restored; janitor remains enabled at `23 */6 * * *`.
- Run-scoped simulator workloads, identities, RBAC, delivery Secrets, Prometheus resources, and listeners were removed. Protected registration-token files were deleted.
- Fourteen decommissioned canary Vault documents have empty current values. The `w6-probe` current document also has zero keys.
- Original backup `20261226T054458` and pre-candidate-restore backup `20261226T145805` remain present in the readable Barman inventory.
- Ordinary candidate API `/healthz` and `/readyz` return 200, roles return 200, and the platform agent re-registered successfully. Its only pod is Ready with zero restarts and reached planned token-expiry stream rotation; the initial credential-convergence handshake failure remains observed, not erased.

**Explicit cleanup result: FAIL_RESIDUAL_METADATA.** Non-secret OpenBao metadata directories remain, including `inari/clusters/w6-probe/oidc-client-secret` and decommissioned canary metadata directories. The current secret values are empty, but metadata deletion is denied to the server role and every inspected ESO role. Owners: **W6 integrator for handoff; OpenBao administrator for metadata deletion**. Zero residuals are not claimed.

Machine-readable details: `final-cleanup-report.json`.

## 6. Future boundary

Any changed comparison requires a fresh user decision, a new lock, and a new execution window. This assessment does not create a product-fix task or silently alter the reference/candidate contract.

## 7. Evidence index

The [sanitized evidence index](w6-agentfleet-evidence-index.md) lists all 27 reference-attempt packages, their verification-manifest digests, the ordinary candidate smoke identity, the decisive warm-up artifacts, and the final assessment package. Raw artifacts remain in private object storage under `s3://argo-workflows-artifacts/inari-e2e-w6/evidence/`; public documents contain no credentials or raw logs.

[ADR-0023](../adr/0023-agent-gateway-ownership-and-ingestion.md) retains the architecture contract and now links this blocked live-evidence outcome without converting it into an HA or production claim.
