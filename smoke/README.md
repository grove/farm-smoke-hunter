# Public smoke-test preparation — Farm Hunter

**Cost policy: $0 additional spending.** This is a non-blind, compile-only public smoke consumer. It contains only the already-public Capacity Ledger example from [farm-example at `c51e6ca`](https://github.com/grove/farm-example/tree/c51e6ca31cc4852500414f95aed75320e64592a3), not either of the new blind evaluation snapshots or the offline answer key. The known exact-fit discrepancy is deliberately unchanged; successful reproduction would not constitute independent discovery.

## Current state

The candidate lives in `smoke/workflows/`, outside the active Actions workflow directory. The only installed Actions workflow is **Qualify smoke candidate (no AI)**. It runs only on manual dispatch on the free standard public runner, with read-only repository permissions, disabled package caching, no model token, no provider request, no artifact upload and no remote Git writes. It runs the ordinary tests and compiles the candidate with gh-aw v1.2.2 in a disposable checkout. The generated lock is logged for review, not committed or activated. Passing compilation is not permission to run the agent.

## Candidate provenance and differences

- Farm source: [5e19b86adf046b1aec060441c1aefaafb9dd125c](https://github.com/grove/farm/tree/5e19b86adf046b1aec060441c1aefaafb9dd125c), shared method unchanged.
- Local settings: native Copilot SDK mode, individual entitlement path only (`copilot-requests: none`), exact shell allowlist for Node 22+ tests and read-only orientation, manual-only dispatch, provisional agent/detector ceilings of 30/10 AIC, original staged finding and report rules.

These credit caps are provisional runtime guards for a later smoke run, **not** a verified zero-dollar billing limit. Daily workflow admission limits may be bypassed by manual dispatch. No additional provider credits may be purchased or used; no agent run until the account owner verifies eligible included Copilot access, sufficient remaining credits, and an enforced zero additional-usage budget. Do not enter a paid API key or enable organization billing. If the free plan does not authorize the agent engine, stop. No automatic schedules, PR/fork triggers, live issue/PR outputs, broad tool grants, or unreviewed credentials.

## Next action

1. Open Actions → Qualify smoke candidate (no AI) → Run workflow on main. No AI credits are used.
2. Review actual baseline test results, compiler result and the generated lock in the step log. A green run does not qualify the live runtime.
3. Resolve compilation or security findings; review all generated job permissions, memory/diagnostic/write routes, provider authentication and credit limits before separately approving any live candidate. Keep the real blind fixture offline.

The two public smoke consumers are for non-blind calibration, not independent blind discovery. See [the comparative pilot protocol](https://github.com/grove/farm-example/blob/main/docs/comparative-pilot.md) and [Farm #4](https://github.com/grove/farm/issues/4).

## Compile-only qualification — 2026-11-30

[Run 46432843371](https://github.com/grove/farm-smoke-hunter/actions/runs/46432843371) at `ea897dafca870dc004e6bc944d26cabb6a610456`: ordinary suite 5/5 passing; gh-aw v1.2.2 compiled one candidate with one warning (dispatch conclusion concurrency discriminator). Lock SHA-256: `af804e8a97c758de3604b37d0c8c3543c3ed8435fc06b7eee025ff0ebfe1f9f9`.

Static lock review: manual dispatch only; workflow permissions empty by default; agent read-only contents/issues/PRs and `copilot-requests: none`; safe-output job has no repository write permissions; detector enabled and fail-closed; no repo-memory push job. Agent/detector caps 30/10 AIC. Generated live jobs do upload diagnostic and evidence artifacts, and require Copilot authentication. No actual agent/runtime security, provider billing or artifact exposure qualification yet. Keep the lock inactive. Run sequentially; the concurrency warning is noted, not a reason to broaden concurrency.
