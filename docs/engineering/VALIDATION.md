# Engineering validation record

![Local evidence only: 17 tests, 229 protected files and 2000 synthetic operations](../assets/evidence.png)

**Date:** 2026-11-26 · **Scope:** local source candidate, not a security audit or on-chain test.

## Reproduced in the preparation environment

| Check | Result | Evidence |
| --- | --- | --- |
| Baseline integrity | PASS — 229/229 protected original v23 files | `npm run ghost:baseline`, [SHA-256 manifest](../../evidence/v23-baseline.json) |
| Scoped strict TypeScript and Node research tests | PASS — 17/17, zero failures | `npm run ghost:check`, [actual output](../../evidence/standalone-check.txt) |
| State-machine stress | PASS — fixed seed, 2,000 sequential synthetic operations; accepted and rejected cases, atomic fills, per-asset supply and nonnegative balance invariants | Included in standalone test count; not a real proof or exhaustive fuzz campaign |
| Deterministic demo | PASS — exact committed JSON reproduced, including accepted fill, five policy/balance rejections, rollback checks and synthetic aggregates | `npm run --silent ghost:demo`, [fixture](../../evidence/ghost-policy-demo.json) |
| Proposed upstream documentation patch | PASS in local scratch repo: staged whitespace check, `git apply --check`, apply and content comparison | [Add-only patch](../../contrib/helius/0001-docs-application-readiness.patch); not checked against current upstream clone |
| Workflow / issue template YAML | Parsed locally | Syntax parsing only, not a GitHub Actions run |

Node 22.16.0, npm 10.9.2, globally available TypeScript 5.8.3. The pinned repository Node is 22.22.0 and its locked TypeScript is 5.9.x; verify with those versions in a clean connected environment. No `node_modules` is included. The original `package-lock.json` remains byte-identical to v23; dependency versions were not changed.

### Actual coverage of standalone checks

Exact immutable research configuration and hard-disabled network status; synthetic transfer, deposit and withdrawal conservation; pause/block/freeze/co-signing behavior according to the lab model; atomic successful fill and second-leg failure rollback; invalid operations, assets, participants, amounts and approvals; bounded copied receipts; integer aggregate calculations and low-cohort suppression; malformed, short and sparse synthetic snapshot rejection; source wiring checks. These tests verify the model and selected source-level invariants, not actual upstream policy semantics, wallet security, anonymity or program compatibility.

The hash manifest was computed by comparing the supplied v23 archive with the imported v24 source, excluding documented changed paths and intentional repository packaging changes. It is a release-specific regression guard, not an authenticity signature, a behavior test, or a substitute for code review. The full original v23 archive contained 244 files; no original file was deleted in the v24 import. See `evidence/v23-baseline.json` for all protected and deliberately excluded paths.

## Historical local preparation blockers (before the owner’s GitHub run)

| Check | Status / blocker |
| --- | --- |
| Clean npm dependency install | Blocked: `npm ping --fetch-retries=0 --fetch-timeout=8000` returned `EAI_AGAIN registry.npmjs.org`; earlier v24 install also failed |
| Complete project typecheck, Vitest regression suite and production Vite/server build | Not verified; dependencies unavailable |
| New isolated HTTP test (`tests/custom-rings-http.test.ts`) | Written; not executed here because Express/Vitest installation is unavailable |
| End-to-end browser/visual smoke | Not executed in this pass; previous v24 browser navigation was blocked before assertions |
| GitHub Actions / branch protection | Workflow authored, not executed remotely; repository not created or modified |
| Full secret scan, dependency audit, source/license/asset clearance | Pending. Limited archive inventory and pattern review found no obvious secret file paths; one API-key-shaped value is in the known redaction test fixture `tests/platform.test.ts`. Pattern review is not a complete secret scan; do not publish without independent review. |
| Upstream patch compatibility and acceptance | Pending; scratch application succeeded, but no pinned upstream checkout or maintainer review verified |
| Helius application / PR | Draft only; not sent or opened |
| Actual Custom Ring devnet/mainnet, on-chain proofs, auditor, anonymous transfers | Not implemented or deployed; no real transaction or program identity verified |
| Independent security and legal review | Pending |

Preserve the earlier [v24 preparation record](../GHOST_VALIDATION.md); its 15-test result describes the earlier snapshot, not this engineering edition. The upstream official docs checked on 2026-11-26 continued to list Custom Rings in audit with a Q4 2026 target, and the security page expected audit conclusion in December. These are published targets, not guarantees of availability. The readiness status remains disabled.

## Reproduce on a clean connected checkout

```sh
npm ci
npm run verify
npm run --silent ghost:demo > evidence/ghost-policy-demo.json
git diff --exit-code -- evidence/ghost-policy-demo.json
```

Complete the browser, dependency, publication and independent review gates in [ROADMAP.md](ROADMAP.md) and [PUBLISHING.md](PUBLISHING.md). Append new dated evidence after actual runs rather than changing pending checks to passes by assumption. No real-fund deployment is authorized by this document.

## GitHub packaging revision — 2026-11-26

Re-executed the standalone suite on Node 22.16.0 and TypeScript 5.8.3: 17/17 passed; [new output](../../evidence/github-packaging-check.txt). The v23 hash check again matched 229/229 files; the demo reproduced byte-for-byte. Repository branding, links and metadata were updated without changing application execution code or the lockfile. Repository upload, full dependency/build/HTTP/browser verification, remote CI and upstream review are still pending.

## Combined v26 candidate — owner-provided GitHub observation

The supplied GitHub Actions log for the preceding application upload reports a successful locked dependency install (the verification step was reached), 229/229 baseline matches, 17/17 standalone checks, 39/39 Vitest files and 943/943 tests, including all 9 Custom Ring HTTP tests. Both TypeScript checks completed before Vite started. The job was cancelled after 53 seconds while Vite was transforming frontend modules. No compiler error is reported; completion of the frontend build, server build and evidence comparison was not observed. This is historical evidence for the prior checkout, not a green result for the merged candidate.

The live workflow read from `ghostrings/zolana` had `cancel-in-progress: true` and the commit history includes a new push during the logged run. This is a plausible cancellation mechanism, not proof of the exact cancellation actor. [CI recovery and reproduction](CI_RECOVERY.md) describes the fix. The merged workflow keeps running jobs alive, and still requires all test, type-check and build stages.

Program B's separate evidence and release gates are in [protocol/ghost-markets/docs/VALIDATION.md](../../protocol/ghost-markets/docs/VALIDATION.md). No on-chain functionality, binary, IDL, live ring or deployment is asserted. The merged candidate requires a fresh remote application and market verification run.

### Merged source checks (executed locally)

The baseline still matches 229/229 files. All 17 standalone GHOST, 13 historical V25 and 31 V26 reference tests passed (V25 pricing tests overlap the V26 suite; not 61 independent coverage claims). The deterministic GHOST demo and 128 CSV lifecycle vectors matched committed fixtures byte-for-byte. Localnet integration JavaScript and shell syntax checks passed; three workflow YAML files parsed. Program B instruction and math source, original app execution source and the original package lock remain byte-identical to their prior archives. See [actual combined check output](../../evidence/combined-v26-checks.txt). These checks are not an actual GitHub run, Rust compilation or Solana validator test.


## V27 packaging — 2026-11-26

The owner subsequently reported V26 Rust tests (12/12) and local-validator tests (6/6) passed and supplied the compatible Cargo.lock. See the [separate V27 program validation record](../../protocol/ghost-markets/docs/VALIDATION.md) for the reported binary fingerprint and exact dependency evidence. The V27 packaging rerun matched 229/229 original files, passed 17/17 GHOST tests and 34/34 market/reference checks, reproduced the deterministic demo and 128 vectors, and checked the supplied lockfile byte-for-byte. The new V27 on-chain controls require fresh Rust/SBF and both local validator runs; no V27 mainnet deployment, live Custom Ring, security audit or new remote CI result is claimed.

## V28 packaging — 2026-11-26

The owner subsequently reported successful V27 Rust/SBF and local-validator conformance and a locked mainnet deployment with RPC byte verification. These results are preserved separately in the [deployment record](../../deployments/mainnet/README.md). V28 is an application SDK and evidence revision, not an upgrade of the program. See the [new SDK verification details](V28_MARKETS_SDK.md).

## V28 public-source revision — 2026-11-26

The owner reported passing V28 application checks and supplied successful finalized `status` and `scan` output, plus the successful local evidence-export log. The [recorded observations](../../deployments/mainnet/v28-observations.json) preserve those point-in-time public fields. The detailed full-application log was not supplied; no independently observed full CI result is claimed. The exported binary and source snapshot remain on the owner's computer. This revision changes publication documentation and exclusion patterns only. See the [publication safety record](PUBLICATION_CHECK.md).

## CI repair after the V41 publication — 2026-11-28

The baseline figures above are historical. In the source published as V41, 40 of the 229 protected files no longer match v23; the manifest now protects the 189 that do and lists the other 40, with their original hashes, under `changedSinceV23`. The research test count is still 17, with the wiring test rewritten for a site that does not build the research pages. On a fresh local clone the application workflow's steps passed: baseline 189/189, research 17/17, observer 23/23, native-market suites 167/167 and 15/15, Vitest 45 files and 1,014 tests, type-check, both builds and the evidence comparison. This is a local result on Node 22.23.5, not a GitHub Actions run. Cause, changes and limits are in [CI recovery](CI_RECOVERY.md); the output is in [evidence/ci-repair-2026-11-28.txt](../../evidence/ci-repair-2026-11-28.txt).
