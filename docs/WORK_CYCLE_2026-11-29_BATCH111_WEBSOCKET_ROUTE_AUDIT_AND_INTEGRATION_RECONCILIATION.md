# WORK CYCLE 2026-11-29 — BATCH 111
## WebSocket route-level re-audit, exact-head CI read-back, and integration-base reconciliation

**Date:** 29 November 2026  
**Application:** `deszztagd377-pixel/dezzta-chart`  
**Runner/documentation:** `deszztagd377-pixel/dezzta-chart-runner`  
**PR:** [#13](https://github.com/deszztagd377-pixel/dezzta-chart/pull/13), OPEN and unmerged  
**Application branch:** `work/batch95-websocket-ack-protocol`  
**Documentation branch HEAD checked:** `32f737ae0ebc1fc1db87599db54d84bb5153a08c`  
**Exact source/test SHA with terminal CI evidence:** `8b9ed0ffc464aafd41c61f09d248d2faefab3452`  
**Deadline:** 24 December 2026 — 25 days by date difference.

## 1. Executive status

This cycle re-read the current branch's Stage 1 matrix, frontend WebSocket client, FastAPI WebSocket route, ACK ledger, durable receipt store, Redis lease, and their corresponding tests. It also re-read all four previously identified exact-source CI job records and refreshed the comparison against the current integration base.

**Verified:** the application branch contains an end-to-end opt-in ACK path at source/test level. The earlier Batch 97 matrix wording that said FastAPI had no production ACK receive/receipt handler is historical and superseded by the current route and route-level tests. Do not repeat that old statement.

**Not verified:** public production WebSocket acceptance. The route-level tests use synthetic identity/Redis fixtures; they are not real owner-environment Firebase, public WSS, multi-host persistence, browser/Android device, or production load evidence.

No application runtime source was changed in this cycle. This is intentional: GitHub source/CI inspection is available, but this session has no local repository checkout/runtime to execute a new source patch. Do not write speculative code and label it tested.

## 2. Six distinct workstreams completed in this audit

| Workstream | Files/evidence inspected | Verified result |
|---|---|---|
| A — Frontend transport and cursor | `src/services/ohlcvWebSocketClient.ts`, client tests | Stable browser consumer ID is persisted when secure browser storage/crypto is available; ACK capability is negotiated only when advertised; snapshot cursor advances after snapshot callback acceptance; replay cursor waits for durable ACK confirmation; HTTPS is enforced for production WebSocket URL construction. |
| B — FastAPI authentication and authorization | `backend/app/main.py`, API tests | Firebase identity is verified before the authenticated subscription; account and instrument entitlement are checked; identity and entitlement are rechecked during long-lived sessions; ACK consumer capability is opt-in and requires the configured receipt store, shared Redis client and consumer ID. |
| C — ACK ledger and route transaction | `backend/app/ohlcv_ack_session.py`, `backend/app/main.py`, route tests | ACK resolves only against events sent on the current socket; sequence/cursor/event ID/digest are validated; durable receipt is committed before client confirmation; lease ownership is checked before commit and renewed after commit; in-memory ledger advances only after durable receipt commit. |
| D — Durable receipts and fencing | `backend/app/ohlcv_consumer_receipts.py`, receipt tests | SQLite WAL receipt store serializes writers with `BEGIN IMMEDIATE`; duplicate receipts are idempotent; cursor and sequence are monotonic; same-cursor identity conflicts are rejected; fencing counters persist across store reopen; stale owner cannot commit after a higher fence is allocated; two-writer race test protects monotonic cursor. |
| E — Redis lease and recovery boundary | `backend/app/ohlcv_redis_ack_lease.py`, lease tests, exact-head CI | Atomic NX/PX acquisition, opaque token ownership, token-checked renew/release, owner-loss detection, and durable SQLite fencing are present. Synthetic tests cover exclusive ownership and replacement. |
| F — CI, integration and release governance | Exact run jobs, current Stage 1 matrix, current base compare, README/roadmap | Four exact-source workflows are terminal SUCCESS. PR branch is diverged from the live integration base (213 ahead / 16 behind). Stage 1 remains 30/40 provisional; Gate 10 remains 0/10 formally closed; no Stage 2 authorization. |

## 3. Exact-source CI — terminal 4/4 SUCCESS

Job records were re-read, not inferred from workflow badges:

- Automated Tests [46213416557](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416557): job completed, conclusion SUCCESS. Its steps include frontend tests/build, backend tests, pinned Worker runtime, Redis TLS fixture, synthetic SQLite benchmarks, backend container build/smoke and image scan. Recorded test totals: frontend 35 test files passed; backend 1,509 passed, 1 skipped, 6 warnings.
- CodeQL [46213416576](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416576): Python and JavaScript/TypeScript analysis jobs both completed SUCCESS.
- OCI ARM64 [46213416571](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416571): native ARM64 build and smoke-test job completed SUCCESS.
- Full Git History Secret Audit [46213416600](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416600): reachable Git history scan job completed SUCCESS.

These runs validate source/test SHA `8b9ed0ffc464aafd41c61f09d248d2faefab3452`, not every later documentation-only branch commit. The four checked runs are terminal; this cycle did not dispatch another workflow because no runtime source changed and the exact-source evidence already exists.

## 4. Corrected integration comparison

The current matrix's older statement of 213 ahead / 0 behind is stale. A fresh compare of the documented PR branch head `32f737ae0ebc1fc1db87599db54d84bb5153a08c` against the live `phase-2/market-data-foundation` branch returned:

- Status: `diverged`
- PR head ahead: **213 commits**
- PR head behind: **16 commits**
- Current base SHA: `106082a92b1876125ccdf24065b751c000f1de8a`
- Merge base: `4979bd4a69dfd37b4571a125790150931c4154ee`

This is a genuine integration hold. Do not merge, rebase, force-push, or use GitHub's update-branch action blindly. First inspect the 16 base-side commits and resolve the branch divergence on an isolated branch, then run all required CI against the resulting exact source SHA. Application `main` remains untouched.

## 5. WebSocket completion boundary

### GREEN — source and synthetic test level

- Frontend capability negotiation and cursor sequencing.
- Backend ACK protocol integration and per-socket sent-event ledger.
- Durable receipt commit-before-confirmation ordering.
- Duplicate ACK idempotency.
- Durable monotonic fencing and stale-owner rejection.
- Redis lease acquisition, renewal, release and owner-loss handling.
- Synthetic route regression proving that a lease replacement during receipt commit prevents confirmation to the old socket.
- Synthetic two-writer receipt race proving the committed cursor cannot move backwards.

### YELLOW — production acceptance still required

1. Real Firebase project/token verification and entitlement E2E with owner-controlled environment, including ticket issuance/renewal, expiry/revocation and identity binding.
2. Owner-host Redis TLS/ACL, certificate rotation, persistence, restart and recovery evidence.
3. A supported shared durable receipt topology. File-backed SQLite WAL is a same-host primitive; independent per-host SQLite files are not shared multi-host durability and network filesystems must not be treated as a safe WAL deployment.
4. Public HTTPS/WSS endpoint, reverse-proxy upgrade behavior, TLS, timeout and origin policy.
5. Real browser and Android WebView E2E: reconnect, process restart, network handover, replay, duplicate ACK, lease takeover and revoked entitlement.
6. Load/soak evidence: concurrent consumers, throughput, p95/p99 ACK latency, SQLite lock contention, slow consumer behavior, bounded queues, receipt retention and recovery after owner replacement.

Keep `WEBSOCKET_CONSUMER_ACK_ENABLED=false` until the production acceptance evidence is complete. The code path is implemented and synthetic-tested; it is not yet fully accepted for production.

## 6. Stage and release control

- Stage 1: **30/40 provisional (75%)**.
- Gate 10: **0/10 formally closed**.
- Remaining owner evidence: **8, 20, 25, 30, 31, 34, 35, 36, 38, 39**.
- Stage 2–6: not accepted as complete; Stage 2 remains unauthorized until Stage 1 is 40/40 and the owner explicitly approves.
- Indicator feature development remains deferred. Existing foundations only.
- Existing Android artifact is an older debug APK, not the final release-signed and device-accepted APK.
- Target date: 24 December 2026, 25 days from this checkpoint. Completing all six stages and the final APK inside this window remains high schedule risk; no guaranteed completion claim is made.

## 7. ZERO COST and automation

- No paid service, trial, model API, infrastructure purchase or billing change.
- No Vercel deployment was triggered.
- No Cloudflare resource or production secret was changed.
- No recurring 10-minute automation was created or enabled; the owner cancelled it.
- No autonomous background coding or unattended waiting is claimed.
- No application `main` modification, PR merge, rebase or force-push.

## 8. Next execution order

1. Reconcile PR #13's 16-commit base divergence on an isolated branch; review each changed file and preserve current source behavior.
2. Extend route-level concurrency coverage for two simultaneous WebSocket connections contending for the same account/device/series, including delayed receipt commit and lease expiration/takeover.
3. Run exact-head Automated Tests, CodeQL, Secret Audit and OCI ARM64 on the reconciled source SHA; wait for terminal job conclusions before acceptance.
4. Validate Firebase ticket/entitlement E2E in the owner environment without exposing credentials.
5. Prove shared receipt topology and owner-host Redis recovery.
6. Validate public WSS and real browser/Android WebView flows.
7. Run bounded load/soak tests and publish percentile/retention/contention evidence.
8. Only after WebSocket production acceptance, validate Gate 10; then complete the remaining Stage 1 evidence to 40/40 and await explicit Stage 2 approval.

**Acceptance rule:** CI SUCCESS is source/test evidence, not a substitute for owner-controlled production acceptance. No gate score inflation and no production ACK activation by default.
