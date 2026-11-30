# Public smoke-test preparation — Farm Hunter

**Cost policy: $0 additional spending.** This is a non-blind public smoke consumer. It contains only the already-public Capacity Ledger example from [farm-example at `c51e6ca`](https://github.com/grove/farm-example/tree/c51e6ca31cc4852500414f95aed75320e64592a3), not either of the new blind evaluation snapshots or the offline answer key. The known exact-fit discrepancy is deliberately unchanged; successful reproduction would not constitute independent discovery.

## Current state

The original candidate snapshot remains in `smoke/workflows/`. The reviewed source and byte-verified generated lock are installed in `.github/workflows/` for a manual-only Hunter smoke test. The separate **Qualify smoke candidate (no AI)** workflow remains available. It runs only on manual dispatch on the free standard public runner, with read-only repository permissions, disabled package caching, no model token, no provider request, no artifact upload and no remote Git writes. It runs the ordinary tests and compiles the candidate with gh-aw v1.2.2 in a disposable checkout. Compilation logs the generated lock without publishing changes. Passing compilation is not permission to dispatch an agent.

## Candidate provenance and differences

- Farm source: [5e19b86adf046b1aec060441c1aefaafb9dd125c](https://github.com/grove/farm/tree/5e19b86adf046b1aec060441c1aefaafb9dd125c), shared method unchanged.
- Local settings: native Copilot SDK mode, individual entitlement path only (`copilot-requests: none`), exact shell allowlist for Node 22+ tests and read-only orientation, manual-only dispatch, provisional agent/detector ceilings of 30/10 AIC, original staged finding and report rules.

These credit caps are provisional runtime guards for a later smoke run, **not** a verified zero-dollar billing limit. Daily workflow admission limits may be bypassed by manual dispatch. No additional provider credits may be purchased or used; no agent run until the account owner verifies eligible included Copilot access, sufficient remaining credits, and an enforced zero additional-usage budget. Do not enter a paid API key or enable organization billing. If the free plan does not authorize the agent engine, stop. No automatic schedules, PR/fork triggers, live issue/PR outputs, broad tool grants, or unreviewed credentials.

## Next action

1. Review and merge the manual installation PR. Merging does not invoke the agent.
2. Verify the individual Copilot allowance covers the proposed agent/detector caps (30 + 10 AIC) and that additional paid usage is blocked at the account level. Use only a fine-grained Copilot Requests: Read PAT as the repository Actions secret `COPILOT_GITHUB_TOKEN`. Do not supply extra GitHub API tokens, paid API keys or organization billing. Keep inputs and logs non-sensitive; this is a public repository.
3. When these gates are confirmed, manually dispatch **Farm Hunter** once on `main` with the question below. Do not repeat or retry until the evidence and remaining quota are reviewed. Abort if free access is unavailable.

The two public smoke consumers are for non-blind calibration, not independent blind discovery. See [the comparative pilot protocol](https://github.com/grove/farm-example/blob/main/docs/comparative-pilot.md) and [Farm #4](https://github.com/grove/farm/issues/4).

## Compile-only qualification — 2026-11-30

[Run 46432843371](https://github.com/grove/farm-smoke-hunter/actions/runs/46432843371) at `ea897dafca870dc004e6bc944d26cabb6a610456`: ordinary suite 5/5 passing; gh-aw v1.2.2 compiled one candidate with one warning (dispatch conclusion concurrency discriminator). Lock SHA-256: `af804e8a97c758de3604b37d0c8c3543c3ed8435fc06b7eee025ff0ebfe1f9f9`.

Static lock review: manual dispatch only; workflow permissions empty by default; agent read-only contents/issues/PRs and `copilot-requests: none`; safe-output job has no repository write permissions; detector enabled and fail-closed; no repo-memory push job. Agent/detector caps 30/10 AIC. Generated live jobs do upload diagnostic and evidence artifacts, and require Copilot authentication. No actual agent/runtime security, provider billing or artifact exposure qualification yet. The lock remains inactive until the installation PR is merged and the operator explicitly dispatches it. Run sequentially; the concurrency warning is noted, not a reason to broaden concurrency.

## One-time smoke question

> Reproduce the already-documented exact-fit reservation discrepancy using the public contract and approved local instruments. Run the unchanged baseline first, then a transient focused probe with passing controls. Retain actual baseline revision, commands, results and limitations in the investigation record. Do not modify production files or open a duplicate issue.

The installed lock is exactly the compiler output from run 46432843371: the extracted UTF-8 bytes matched the logged SHA-256. The source and shared import match the compiled revision's blobs. The known concurrency warning remains; no automatic triggers are enabled. This is a runtime qualification, not a discovery or comparative result. No token has been installed or agent dispatched by this PR.
