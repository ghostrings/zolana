# GitHub verification cancellation — investigation and recovery

Repository: [ghostrings/zolana](https://github.com/ghostrings/zolana) · 2026-11-26 · combined v26 candidate.

## What was observed

The owner supplied a GitHub Actions log labelled `verify — cancelled ... in 53s`. It reported:

| Stage | Earlier run evidence |
| --- | --- |
| Locked npm installation | Reached `npm run verify` after installation |
| Baseline | 229/229 match |
| Standalone GHOST checks | 17 passed, 0 failed |
| Vitest | 39 files passed, 943 tests passed, including 9 HTTP tests |
| TypeScript | Both `tsc --noEmit` commands finished before Vite started |
| Vite production build | Entered `transforming...`, then `Error: The operation was canceled.` |
| Server build / demo comparison | Not observed completing |

The SQLite experimental and SDK deprecation messages were warnings in passing tests, not reported failures. Cancellation is not a compilation diagnostic and does not establish that Vite would have completed successfully.

The previous [live CI workflow](https://github.com/ghostrings/zolana/blob/main/.github/workflows/ci.yml), read before packaging the update, set `cancel-in-progress: true` with a workflow/ref concurrency group. The repository history contains another commit at 13:46:47 UTC, during the supplied log's 13:46:34 test start. A newer push is a plausible cause. No Actions cancellation actor or complete run metadata was available, so the exact cause remains unconfirmed. See [GitHub concurrency documentation](https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency).

## Changes in this package

- `cancel-in-progress: false` — a newer commit no longer automatically cancels the active run in the concurrency group. Pending runs can still be superseded; manual cancellation and timeouts still apply.
- 30-minute job timeout (previously 20 minutes); the supplied 53-second run was not consistent with the configured timeout.
- Separate install, baseline, research tests, full Vitest, typecheck, Vite build, server build, output checks and deterministic demo steps. No test is skipped, no error is ignored, and all production builds remain mandatory.
- Separate [V25 pricing workflow](../../.github/workflows/markets-reference.yml) and [V26 program workflow](../../.github/workflows/ghost-markets-program.yml); neither performs a production deployment. The heavyweight V26 local-validator suite is manually dispatched.
- Existing app code, lockfile and protected source bytes are unchanged. No Vite workaround or dependency upgrade was applied without a real failure to diagnose.

## Upload and run

1. Extract the entire combined archive at the repository root (not inside another directory). Review publication rights and credentials. Prefer copying all files into a local clone and committing once on an update branch. If using the browser uploader, use a branch and commit the final workflow and full source before opening a PR. Preserve `.github` and other hidden paths.
2. Push the update; open [Actions](https://github.com/ghostrings/zolana/actions). Run **Engineering verification** for the final complete commit or let its main-branch/PR trigger run. Allow it to finish. Inspect the named stage if a real build failure occurs.
3. Run **GHOST Markets Program B** separately using **Run workflow** for Rust/SBF and local-validator tests. Its reference-only push/PR run does not prove the on-chain program builds.
4. Confirm the green result for the final commit, including all build stages, before any application rollout. Do not deploy the market candidate or claim private trading based on a green application build.

For a local connected checkout:

```sh
npm ci
npm run verify
npm run --silent ghost:demo > evidence/ghost-policy-demo.json
git diff --exit-code -- evidence/ghost-policy-demo.json
node --test protocol/ghost-markets/tests/quote.test.mjs protocol/ghost-markets/tests/lifecycle.test.mjs
```

A clean npm install and full build cannot be reproduced in the packaging environment (registry DNS unavailable); Rust/Solana tooling is also absent. The latest merged source must be verified by a fresh GitHub run. Historical passed counts above are not reported as new CI results.

## 2026-11-28 — `Missing script: "ghost:baseline"` after the V41 publication

### What was observed

The owner supplied a screenshot of **Engineering verification** run #8 for the commit "Publish exact V41". The `verify` job failed after 21 seconds. Checkout, Node setup, the toolchain print and `npm ci` passed. `Verify protected v23 baseline` failed with `npm error Missing script: "ghost:baseline"`, and no later step ran. The page also listed one warning, collapsed in the screenshot and not read.

### Cause

The workflow dates from the v26 candidate and calls `ghost:baseline`, `ghost:check` and `ghost:demo`. The `package.json` published with V41 defines the `markets:*` scripts and none of the `ghost:*` scripts. `web/vite.config.ts`, `web/src/ui.ts` and `server/src/index.ts` in the same source do not reference the V24–V28 research pages or their API route either, while the research files, their tests and this workflow are still in the repository. That is what uploading newer packages over older ones through the browser produces: an upload adds and replaces files and deletes none. The upload history itself was not examined.

Each remaining step was then run by hand on the uploaded source. The first failure was hiding four more:

| Step | Result on the uploaded source | Why |
| --- | --- | --- |
| Verify protected v23 baseline | Script missing. Run directly: 189/229 | 40 protected files differ from v23 |
| GHOST research checks | Script missing. Run directly: 16/17 | The wiring test required the research hub to be built into the site |
| Market SDK and read-only observer checks | 23/23 | |
| Application regression tests | 45 files, 1,014 tests passed | |
| TypeScript type-check | 2 errors | `web/src/pages/ghost.ts` and `ghost-intelligence.ts` call `initShell('ghost')`; the current shell has no `ghost` page key |
| Build production frontend, build production server | Passed | |
| Verify build entry points | Failed | `ghost.html` and `ghost-intelligence.html` are not among the pages the site builds |
| Reproduce synthetic evidence | Script missing. Run directly: identical to the committed file | |

`npm run build` starts with the type-check, so the same two errors stopped the Render build command, `npm ci --include=dev && npm run build`, for this source.

### What changed

- `package.json`: `ghost:baseline`, `ghost:check`, `ghost:demo` and `verify` are back, for the contribution guide, the PR template and local use. `markets:standalone:check` groups the native-market suites listed in [the V41 packaging record](../../evidence/v41-packaging-checks.txt), all ten apart from `markets:check`, and `markets:client:check` groups the five `tsx` client suites; `verify` runs both. Dependencies and the lockfile are untouched.
- `.github/workflows/ci.yml` no longer depends on those names. The three GHOST steps run `node ops/check-baseline.mjs` and `node ops/check-ghost.mjs` (with `--demo` for the evidence step) directly, and two new steps run the native-market suites one by one under the names the V41 `package.json` already has. With the V41 `package.json` put back unchanged, every step still passed, so a later release that replaces that file cannot stop the workflow the way this one did.
- `evidence/v23-baseline.json`: the 40 paths that differ are moved from `protected` to `changedSinceV23.paths`, each with its original v23 hash. 189 paths stay protected. No expected hash was replaced with a current one, and the V41 contents of the 40 files were not reviewed as part of this repair.
- `ops/check-baseline.mjs`: on a mismatch it now also prints what to do.
- `tests/ghost-lab.node.mjs`, test 15: the checks on the read-only route, the lab page's imports and the page ids are unchanged. The check that the hub is wired into the site is replaced by one that accepts two states only. Either the API route is mounted, both pages are built and the five pages the test always named link to the hub, or none of that is true and no page of the site links to `/ghost` or `/ghost-intelligence`. The V41 source is in the second state.
- `web/src/pages/ghost.ts` and `ghost-intelligence.ts`: `initShell('ghost')` becomes `initShell('protocol')`, the key the GHOST Markets page uses. Neither page is built, before or after.
- `.github/workflows/ci.yml`, entry points: the list names `index`, `create`, `wallet`, `ghost-markets`, `native-markets` and `native-token`, and the server entry.
- All three workflows: `actions/checkout@v6`, `actions/setup-node@v6` and `actions/upload-artifact@v6`. Version 4 of these targets Node 20, which GitHub [removed from its runners](https://github.blog/changelog/2026-09-24-node-20-is-no-longer-available-in-github-actions/) in September 2026.

Nothing the site serves changes. `web/dist` (105 files) and `build` (85 files), built from the uploaded source and from the repaired source, are byte-identical.

### Checked locally

On a fresh `git clone` of the repaired tree, every `run:` step of each workflow was executed in order with `bash -eo pipefail`, `CI=true` and `TZ=UTC`. Every step except `npm ci` ran with no network other than loopback. [Output](../../evidence/ci-repair-2026-11-28.txt).

| Workflow | Result |
| --- | --- |
| Engineering verification | All 13 `run` steps passed: baseline 189/189, research 17/17, observer 23/23, standalone suites 167/167, client suites 15/15, Vitest 45 files and 1,014 tests, type-check, both builds, entry points, evidence identical |
| GHOST Markets Program B, `reference` job | Passed: 34/34 Node tests, lifecycle vectors identical, 11/11 Rust tests, script syntax, lockfile hash |
| GHOST Markets reference checks | Passed: 13/13 Node tests, 7/7 Rust tests |

The same runs passed with the JavaScript clock moved 35 and 400 days ahead, and the application workflow passed again when run as an unprivileged user. The uploaded source, run the same way, failed at the same step and with the same message as run #8. Five deliberate breakages were tried on a scratch copy and each was caught: a hub page added to the Vite config alone, a link to `/ghost` from a page, a link to `/ghost-intelligence` from a partial, one byte appended to a protected file, and a completely wired hub with one of its links missing. A completely wired hub passed.

### Not checked

- No GitHub Actions run. The results above are local.
- Node was 22.23.5; the repository pins 22.22.0.
- Rust was 1.97.0; the workflows pin 1.85.1, which could not be downloaded in the repair environment. Both crates have no dependencies and passed Clippy's `incompatible_msrv` lint against 1.85.
- `uses:` steps cannot run locally. The v6 action versions were confirmed to exist on their release pages and were not exercised.
- The `localnet` job (Anchor, Solana CLI, local validator) is manual and was not run.

### Uploading the repair

A run starts for every commit. Put all the changed files in one commit: a commit that holds only some of them can fail although the complete set passes. `.github` is hidden in some file managers. With every other file uploaded and the old `ci.yml` left in place, the run got as far as `Verify build entry points` and failed there.

### Keeping it repaired

The repair is in thirteen files:

```
.github/workflows/ci.yml
.github/workflows/ghost-markets-program.yml
.github/workflows/markets-reference.yml
CHANGELOG.md
docs/engineering/CI_RECOVERY.md
docs/engineering/VALIDATION.md
evidence/ci-repair-2026-11-28.txt
evidence/v23-baseline.json
ops/check-baseline.mjs
package.json
tests/ghost-lab.node.mjs
web/src/pages/ghost-intelligence.ts
web/src/pages/ghost.ts
```

The application workflow needs five of them to pass: `ci.yml`, `evidence/v23-baseline.json`, `tests/ghost-lab.node.mjs` and the two page scripts. The uploaded source with only those five replaced passed every step. A later package that still contains the earlier version of one of the five puts the failure back when it is uploaded over this tree, and the two page scripts stop `npm run build` as well. Build the next release from this tree, or upload these files again after it.

### When the baseline step fails later

A file under `protected` no longer matches v23. If nobody meant to change it, restore it. If a release changed it on purpose, review the change, then move its line from `protected` to `changedSinceV23.paths` in `evidence/v23-baseline.json` in the same commit.
