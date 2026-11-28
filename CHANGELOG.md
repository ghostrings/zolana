# Changelog

## CI repair after the V41 publication — 2026-11-28

Repository tooling only. No application execution code, dependency, lockfile, program source, binary or deployment record changed.

- `Engineering verification` stopped at `npm run ghost:baseline`: the `package.json` published with V41 does not define `ghost:baseline`, `ghost:check`, `ghost:demo` or `verify`. The four scripts are restored, and the workflow no longer depends on them: it runs the check files directly, so a release that replaces `package.json` cannot stop it the same way again.
- The workflow now also runs the existing native-market suites. Two new scripts, `markets:standalone:check` and `markets:client:check`, group them for `npm run verify`.
- Four later steps would have failed behind the first one and are corrected:
  - **v23 baseline.** 40 of the 229 protected files differ from v23 in the V41 source. They are recorded under `changedSinceV23` in the manifest with their original hashes and are no longer checked; 189 files stay protected. No expected hash was replaced.
  - **Research wiring test.** It required the V24–V28 research hub to be built into the site. It now passes with the hub absent, and fails on a half-wired hub or on a link to a page that is not built.
  - **Type-check.** The two leftover research page scripts used a page key the current shell does not have. One line in each is corrected. This also stopped `npm run build`, which is the Render build command.
  - **Build entry points.** The list named the two research pages, which the site does not build. It now names pages the site does build.
- Workflows use `actions/checkout@v6`, `actions/setup-node@v6` and `actions/upload-artifact@v6`, which run on Node 24.
- Checked on a fresh local clone with the network cut off after `npm ci`. Not yet run on GitHub. See [CI recovery](docs/engineering/CI_RECOVERY.md) for the cause, the numbers and what was not checked, and [the check output](evidence/ci-repair-2026-11-28.txt).

## V28 public-source revision — 2026-11-26

- Added the owner-reported finalized RPC status/scan evidence and passing application-check report, with provenance and scope.
- Hardened publication exclusions, removed a machine-specific username from the historical runbook, and added a publication safety record.
- No execution code, dependency lockfiles, deployed program, authority or activation state changed. No private release files or keys included.

## V28 mainnet observer and SDK — 2026-11-26

- Recorded the owner-provided successful locked V27 mainnet deployment, program ID, receipt, authority and exact binary hash; no independent audit or current RPC verification claimed during packaging.
- Integrated the tested build argument forwarding, case-insensitive localnet guard and corrected V27 validator error mapping; preserved Cargo.lock and on-chain Rust source.
- Added a read-only deployment/account observer, filtered CLI discovery snapshot, recent program history, browser status page, and unsigned local-only public instruction descriptors. No new wallet signing, mainnet execution or private-proof path.
- Added exact sealed release export and updated Helius technical intake, Program A readiness and upstream discussion draft. No remote actions, activation or PR submission.
- See [V28 verification record](docs/engineering/V28_MARKETS_SDK.md) for tests and outstanding gates.

## V27 locked mainnet candidate — 2026-11-26

- Imported the owner’s exact working Cargo.lock (266 entries) without changing resolutions; retained the corrected second token account in the validator fixture.
- Recorded the owner-reported V26 Rust (12/12) and actual local-validator (6/6) results separately from V27.
- Added a compile-time default execution lock, authenticated singleton configuration, admin/pauser and two-step admin transfer. Local-only controls permit limited exits during pause; no universal refunds.
- Added two-variant validator runner, fresh mainnet preparation, read-only preflight and byte-verification tools, and explicit reviewed-hash deployment approval. The default binary cannot be activated; the test build must stay local.
- Packaging checks: 17 GHOST tests, 34 market/reference tests, 229 protected files and the exact lockfile verified. New V27 Rust/SBF compilation, validator execution, security review and deployment remain pending.
- No operational market or private settlement enabled; application code and npm lock unchanged.

## v26 combined engineering candidate — 2026-11-26

- Added the complete V25 pricing RFC and V26 GHOST Markets Anchor workspace, including their reference tests, Rust math, instruction source, validation notes and independent CI workflows. No new execution route or private settlement is enabled.
- Corrected the application workflow concurrency policy (`cancel-in-progress: false`), expanded the timeout to 30 minutes, split verification stages, and added build entry-point checks. All prior tests and production builds remain required.
- Documented the owner-provided cancelled GitHub run: 943 Vitest tests, 17 standalone checks, 229 baseline matches and type-checking passed; Vite was interrupted. The cancellation cause is consistent with a newer push but not independently proven.
- Production build and remote CI for this merged candidate, plus Rust/SBF compilation, validator tests, independent review and deployment, remain outstanding.
- Existing execution source, dependency lockfile, research settings and production configuration are unchanged.

## v24 GitHub publication package — 2026-11-26

Documentation and repository packaging revision only. Added GHOSTRINGS branding, locally hosted diagrams and evidence graphics, community files, publication instructions and repository metadata. The Custom Ring configuration and application execution code remain unchanged; no new integration or remote CI result is claimed.

## v24 engineering candidate — 2026-11-26

Unpublished, unaudited research release candidate. No live Custom Ring or anonymous settlement implementation.

### Added

- Concise review-oriented README and original platform documentation retained in `PLATFORM.md`.
- GitHub Actions verification workflow, PR/issue templates and contribution/security guidance.
- Release-specific SHA-256 guard for 229 unchanged v23 files, standalone synthetic demo and committed deterministic evidence.
- Fixed-seed 2,000-operation state-machine test; dense fixed-participant snapshot rejection tests; isolated HTTP contract test queued for full Vitest run.
- Architecture, trust boundaries, gated roadmap, validation and publication runbook.
- Helius technical intake, maintainer discussion, draft PR and additive documentation patch (scratch-verified only).

### Fixed

- Synthetic aggregate validation now rejects shortened or sparse balance arrays instead of silently omitting participants.

### Unchanged

- Original mainnet trading, signing, key-management, privacy and desk logic; production Render configuration and locked dependencies. The existing v24 research configuration remains unchanged and cannot enable live execution.

### Pending

- Clean npm install, full Vitest suite, production build, HTTP and browser verification, real CI run, upstream agreement, devnet protocol integration, security and operational review. Do not deploy over v23 on the strength of simulator tests.

## v24 research foundation (imported)

Four-product hub, immutable research target, synthetic policy model and separate public Intelligence view. Original preparation record: [docs/GHOST_VALIDATION.md](docs/GHOST_VALIDATION.md).

## v23 (imported)

User-supplied platform baseline; reconstructed archive provenance, not the original development history.
