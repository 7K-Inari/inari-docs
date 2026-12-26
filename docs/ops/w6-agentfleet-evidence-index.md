# W6 AgentFleet evidence index — BLOCKED

**Verdict:** reference warm-up **FAIL**. The ordinary candidate smoke **PASS** is separate release evidence. Candidate S1–S5, HA/ownership/DR, and dependent diagnostics are **NOT EXECUTED**. No G2, production readiness, full W6 acceptance, or parent completion is claimed. **W4 remains SKIPPED, NOT PASSED.**

Raw evidence is private under `s3://argo-workflows-artifacts/inari-e2e-w6/evidence/`. Every row below has a byte-for-byte download verification manifest. This public index contains only identities, outcomes, counts, and digests; it contains no credentials or raw logs.

## Ordinary candidate smoke

| Field | Value |
| --- | --- |
| Verdict | **PASS** — ordinary release smoke only |
| GitHub run | `51898481900` |
| Bundle head | `330d9f15e4c167961fcb9fb7f3c507df011fd78d` |
| Candidate | `sha256:4637ddc627ea0f3c9d94fb1fe989b64f0d69947051eb6a3d4da2a227ed03dd6d` |
| Argo workflow / UID | `e2e-stack-fqvfl` / `185b9eed-1d5e-48f6-b8cf-2c814380e46c` |
| Candidate JSON SHA-256 | `aafbc4e2eea2b1b58a0688ba8a0e38553b7e986e96409dd7d4fdad7a115fa545` |
| Result JSON SHA-256 | `1f4c5b518dfdea231278577d1bad768d9135e825573bd26117647991e03f2e22` |

## Reference-attempt packages

There are **27** preserved raw reference-attempt packages. `0556` aborted before mutation and has no raw run directory; it remains in the assessment ledger. The earlier count of 26 omitted the separately preserved `1158` package.

| Attempt | Outcome | Files | Verification-manifest SHA-256 |
| --- | --- | ---: | --- |
| `0558` | FAIL — registration used REST-only host; pending cluster cleaned | 2 | `07839e7c73f2c69ae8b54b3b816b9bfb3f18e0f3b5d786476295426b315c92e0` |
| `0602` | FAIL — registration used REST-only host; pending cluster cleaned | 2 | `056ebc0492bf3d81ed0b0e875b5eda794de94579f2fab87181815133c942ef01` |
| `0619` | FAIL — registration/Connect reached 200; observer pull credentials failed before shape | 1 | `e4a026c8db866dad02ce743f8db49f6de1650e82c69895cbd826f52c73f1bbeb` |
| `0634` | FAIL — canary failed before shape | 2 | `206b6ac58fc549ce83adc566d95a167afee268b4b8e416fd1c4a3d9728f4c223` |
| `0712` | FAIL — canary failed before shape | 2 | `3c2412449a2a8ba6cb7ab8de896fa7c0b89daba26cea2734d7ea8a480ed641f8` |
| `0726` | FAIL — canary failed before shape | 2 | `f83f3bc12759f3b6a8f4746310afd4883479d370f5e99a910dda0123fabf2352` |
| `0737` | FAIL — typed Vault path prevented Secret sync | 2 | `e74481b4dec7ddc2f974e7a88af9c76c6e770fb8a2eeb2dcbab2b9c4ee8cb351` |
| `0740` | FAIL — typed Vault path prevented Secret sync | 2 | `389bcbdc7b4d2f49858b9cdf1c9ff8d16bb59cca1b78dd658f8633c46e011f8f` |
| `0743` | FAIL — typed Vault path prevented Secret sync | 2 | `84a02d77f4c9a420982bcdde77aa9a5eb6ae3c38dbbb27523cabc3bf34edf7d0` |
| `0757` | FAIL — replay negative control used REST-only host | 2 | `0146a76de3cc1b5214cd1525929549c5588f9266e347622a0f5e86e34edd734e` |
| `0807` | FAIL — generic Secret subtype missing | 2 | `341d30157c8a67d8b06a444e58a5c8e979d0cdcfa4ab927ee1353230a9b6d851` |
| `0816` | FAIL — Secret namespace and observer arguments incorrect | 2 | `887d6e94f705ec8dc4422b1bb3ed7564e74691bfadde0ad92b41d2925906ec46` |
| `0831` | FAIL — shape forward port collision | 2 | `1b8b471c07309149d20db7cbcefb89d56e3ca49fbc4ee5498e3dc88bd1d6f278` |
| `0852` | FAIL — observer pod selection targeted disappearing pod | 2 | `bae92d35d55911ed51a2d6d45345a38c357c4cd71ce33fc4176ebda47c8e1ece` |
| `0909` | FAIL — captured event-family labels invalid; raw shape preserved unchanged | 4 | `8d2491c9361dd87b836c484ff9e167d5ae0c9fa1be98c35119802f61d1d8aa65` |
| `0956` | FAIL after VALID SHAPE CAPTURE — host cgroup OOM during dataset generation | 3 | `fc97d1879924f8905126c453531d153af782f5c1f1d26ddf49b174acfd679651` |
| `1101` | FAIL — Keycloak rejected array-valued run attributes | 2 | `4169063ab051c30ac1029152faf0425ac22cdfab4621d6634ceba823e888d977` |
| `1117` | FAIL — OpenFGA request omitted tuple_keys envelope | 2 | `52f755659cd6ec1abf1aa02a74eeb486e0b1dedc0efb2b14330d07a82a40f74e` |
| `1129` | FAIL — simulator Deployment omitted registry pull secret | 2 | `8f2e34d296983d5c664db9663304a816bfb1d740e121d4d853d44f1809332cb2` |
| `1142` | FAIL — simulator readiness failed before diagnostic log retention | 2 | `5e674c3065f60fd0613f95d8861db21d03c746705ab26baa7475325adf9c3439` |
| `1158` | FAIL — retained diagnostics proved simulator startup exit 137 | 4 | `14d44f3983a1e770162a3aa3347f55f430f87f864837dc3445cc0264f733b7be` |
| `1227` | FAIL — 100/100 resyncs pending at warm-up gate | 2 | `87622a8ce976d30d0c9a593e7f9b3f48de03cdb2231e56cd0a9eab51769ee545` |
| `1311` | FAIL — server pods OOM-killed during full sync | 3 | `1b2fa2f7d7ad33d1192e0069acdad3b4b3287be02b8e21cc7babe766379a449d` |
| `1330` | FAIL — 13/100 complete; 87 pending | 3 | `bc2e70bd093c8ef153db37f9d2c9fde1aca80eaefbe898f06e5595921a459380` |
| `1341` | FAIL — 100/100 pending; no CPU-spreading benefit established | 3 | `90cc741e5e9a980215d3ae99d9675e7d7edf6c20042293b60899366d80e3e7b6` |
| `1410` | FAIL — 100/100 pending despite direct in-cluster h2c | 3 | `9e515bb2f30a8a275c96fc451d76c970c3a16662473a1206395da46e8519ea9e` |
| `1430` | REQUIRED-GATE FAIL — 17/100 complete; 83 pending at 120 seconds | 3 | `565457e5415d93eeb4cf4b8734810bf0dacdbdbf158e53c7b0c290913e0e11c3` |

Full run IDs follow `e2e-v1-reference-20261226t<attempt>-load-521258c`. Each private object prefix is `<evidence-prefix><full-run-id>/`; each local verification manifest is `evidence-sync-<full-run-id>.json`.

## Decisive artifacts

- Valid real shape: run `e2e-v1-reference-20261226t0956-load-521258c`, file `shape.capture.json`, file SHA-256 `02632103f7a01d9948cc71bbe10ce1567df52a8729321ae060cc6b643f8dc3a6`, internal shape SHA-256 `494725322fcffa8ed93cf9ed0aa2738143229ee34b0a4ea62b7284b3f9b20e9c`. The invalid `0909` capture remains preserved unchanged and was not reused.
- Required-gate failure: run `e2e-v1-reference-20261226t1430-load-521258c`, file `warmup-resync-diagnostics.json`; **17/100 complete, 83 pending at 120 seconds**, approximately 350–420/535 capability rows per pending cluster, no database errors, and zero server restarts at measurement.
- Final sanitized package: private prefix `final-w6-assessment/`; includes the assessment, ADR-0023 extract, this index, environment/harness/simulator locks, cleanup and backup readability records, controlled experiment definition, and change log. Its synchronization manifest records per-file SHA-256 and byte-for-byte readback.

## Execution boundary

- Reference S1–S5 and closed epoch: **NOT EXECUTED**.
- Matched candidate S1–S5 and comparison: **NOT EXECUTED**.
- HA, ownership, rolling, pod/node/dependency, revocation, LISTEN/NOTIFY, and kubeproxy disruption: **NOT EXECUTED**.
- Isolated real PITR/WAL DR and permission matrix: **NOT EXECUTED**.
- 200/10000 and events-2x diagnostics: **NOT EXECUTED**.
- Cleanup: **FAIL_RESIDUAL_METADATA** only for non-secret OpenBao metadata requiring administrator deletion; current run-scoped secret values are empty. Zero residuals are not claimed.

See the [final W6 assessment](w6-agentfleet-assessment.md) and [ADR-0023](../adr/0023-agent-gateway-ownership-and-ingestion.md).
