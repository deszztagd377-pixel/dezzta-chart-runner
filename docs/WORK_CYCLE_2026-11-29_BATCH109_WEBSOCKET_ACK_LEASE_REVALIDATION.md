# WORK CYCLE 2026-11-29 — BATCH 109
## WebSocket durable ACK lease revalidation

**Date:** 29 November 2026  
**Application repository:** https://github.com/deszztagd377-pixel/dezzta-chart  
**Application branch:** `work/batch95-websocket-ack-protocol`  
**PR:** #13 — OPEN, unmerged, GitHub currently reports `mergeable=false`  
**Latest source branch HEAD:** `a353aeaf85585507bdf24774814c37154543f581`  
**Deadline:** 24 December 2026 — 25 calendar days by date difference.

## 1. Engineering change

A lease ownership race was identified in the WebSocket durable ACK route. Previously, the route verified the Redis lease before the SQLite receipt transaction, then sent the ACK confirmation after the transaction. The lease could be replaced while SQLite was committing.

The route now performs a token-checked Redis lease renewal after the durable receipt commit and before advancing the in-memory ACK ledger or sending `market_data.acknowledged`. If the renewal cannot prove ownership, the socket closes without confirming the ACK. The durable receipt may already exist; a successor can replay the same event and commit it idempotently with a newer fencing token.

## 2. Commits

- `90f972e2267a4ed5179e8db7d40004bfef9e0a83` — post-commit ACK lease revalidation.
- `118278b9b9c295f2fab9ac4a119b219e2d0e55e8` — route-level regression test that changes the Redis lease owner during the SQLite receipt commit and asserts the old socket receives no ACK confirmation.
- `a353aeaf85585507bdf24774814c37154543f581` — imports the explicit lease-lost exception used by the new fail-closed path.

The source and test files were read back from GitHub. The commit diffs confirm the described changes. No application `main` change, merge, rebase, force-push, paid service, Vercel deployment, or provider credential use occurred.

## 3. Exact-head CI — latest HEAD `a353aeaf...`

| Workflow | Run | Last observed result |
|---|---:|---|
| Full Git History Secret Audit | [46215182575](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215182575) | SUCCESS |
| OCI ARM64 Image Readiness | [46215182661](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215182661) | SUCCESS |
| CodeQL Security Analysis | [46215182610](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215182610) | SUCCESS |
| Automated Tests | [46215182604](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215182604) | IN PROGRESS at last read-back |

Automated Tests had completed 23 of 39 steps at the last read-back, with the backend test step active and no failed step reported. This is not a terminal CI result. Do not mark the latest source/test HEAD green until run 46215182604 reaches terminal SUCCESS and its job/steps are read back.

An earlier intermediate commit's pending CI runs were superseded/cancelled when the branch advanced. The final verification target is the latest HEAD above, not the superseded commit.

## 4. WebSocket acceptance — what this change closes and what remains

The repository already contains:
- HTTPS Firebase-token-to-single-use-ticket exchange and ticket renewal.
- A real loopback TLS/WSS integration test for ticket authentication, Origin policy, heartbeat and multi-user isolation.
- Bounded per-socket event ledger and sequence/digest validation.
- Durable SQLite receipts and monotonic fencing counters.
- Redis exclusive leases with token-checked acquire, check, renew and release.
- Real TLS-only Redis/ACL CI fixture, including ACK lease operations and AOF restart recovery.
- Browser client ACK batching, stable installation identity, and snapshot cursor persistence only after chart callback acceptance.

Batch 109 closes the specific lease-replacement-during-receipt-commit race at source/test level, subject to exact-head CI confirmation.

Still required before WebSocket can be declared 100% production-accepted:
1. Real owner Firebase project signed-ticket, revocation, expiry and instrument-entitlement E2E.
2. Owner-host Redis TLS/ACL, certificate rotation, private-network policy, persistence and recovery evidence.
3. Owner-host persistent SQLite receipt/fence topology and tested backup/restore. Do not put SQLite WAL on a network filesystem or claim independent per-host files are shared durability.
4. Public HTTPS/WSS reverse-proxy and deployed handshake acceptance.
5. Browser and Android WebView reconnect, process restart, network handover, replay and lease-takeover E2E on the actual owner host/device.
6. ACK throughput, p95/p99 latency, SQLite contention, bounded retention and consumer quota measurements.

Keep `WEBSOCKET_CONSUMER_ACK_ENABLED=false` until the owner-controlled production evidence is complete. Synthetic tests and CI do not prove public production availability.

## 5. Stage governance

Stage 1 remains 30/40 provisional. Gate 10 remains 0/10 formally closed. Stage 2 remains unauthorized. Per the owner's requested order, Gate 10 validation must wait until WebSocket production acceptance is genuinely complete; no gate score is increased in Batch 109.

**Cost:** ZERO COST preserved.  
**Automation:** no recurring 10-minute job or unattended background process is claimed.  
**Next checkpoint:** read terminal result for Automated Tests run 46215182604; if successful, inspect the exact-head job/steps, then continue closing the owner-controlled WebSocket acceptance evidence before Gate 10.


## Addendum — deterministic receipt-fencing concurrency test (29 November 2026)

The first Batch 109 exact-head Automated Tests run, [46215182604](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215182604), completed with 1,509 passed, 1 skipped and 6 warnings, but the suite did not pass because the pre-existing concurrency test assumed cursor 42 must win even when its thread may allocate the older fencing token. The failure was in the test's scheduling assumption, not the receipt store's monotonicity rule: the latest allocated owner fence is authoritative, regardless of cursor value.

The test was corrected to allocate fence 1 for cursor 41 and fence 2 for cursor 42 deterministically before running the receipt writes concurrently. It now asserts that the stale fence cannot commit and the latest fence commits cursor 42. This preserves the production fencing invariant instead of relying on thread scheduling.

- Test correction commit: `a2d3d3e4eb0873d6f49d1c5ddd4cd61f2627709d`.
- Current application branch HEAD: `a2d3d3e4eb0873d6f49d1c5ddd4cd61f2627709d`.
- New exact-head Automated Tests: [46215566669](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215566669) — IN PROGRESS at last read-back.
- New CodeQL: [46215566600](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215566600) — IN PROGRESS at last read-back.
- New OCI ARM64: [46215566660](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215566660) — IN PROGRESS at last read-back.
- New full Git-history secret audit: [46215566675](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215566675) — SUCCESS.

Do not mark the latest head accepted until all applicable exact-head workflows are terminal SUCCESS and the Automated Tests job/steps are read back. The prior 46215182604 result is superseded by the deterministic test correction and is not the acceptance result for the current head.


## Addendum — Batch 110 exact-head and Cloudflare account reconciliation (29 November 2026)

Application source/test HEAD: `a2d3d3e4eb0873d6f49d1c5ddd4cd61f2627709d`.

- Exact-head CI is now terminal **4/4 SUCCESS**: Automated Tests run 46215566669 (38/38 steps), CodeQL 46215566600, OCI ARM64 46215566660, and Full Git History Secret Audit 46215566675. All run records identify the same HEAD SHA.
- The receipt-fencing concurrency test was made deterministic by allocating fencing tokens before concurrent writes; exact-head Automated Tests now passes.
- Read-only Cloudflare inventory: one deployed script `dezzta-chart-runner-relay`; zero Durable Object namespaces; schedules empty; workers.dev enabled; preview URLs disabled. The relay is a runner preflight dispatcher, not the application market-data API. Secret values were not accessed.
- Repository Cloudflare proof remains synthetic-only. It has a SQLite-backed SeriesCoordinatorDO and runtime tests for hibernation, alarms, replay, per-series isolation, consumer lease fencing and durable ACK receipts; it is not wired to real Firebase, provider ingestion, FastAPI production routes or the chart UI.
- Cloudflare official free-tier ceilings verified against current docs: 100,000 DO requests/day, 13,000 GB-s/day, 5 million SQL row reads/day, 100,000 SQL row writes/day, 5 GB total SQLite storage. Over-quota operations are rejected. Inbound WebSocket Hibernation is necessary for idle-socket duration control; outbound WebSockets prevent hibernation/eviction.
- PR #13 remains OPEN/unmerged. Current PR API says `mergeable=false` / `mergeable_state=dirty`, while compare says 219 ahead / 0 behind. Treat this as unresolved; do not merge, rebase or force-push.
- Android APK workflow remains manual dispatch; no exact-head APK artifact exists for this SHA. Older debug APK is not the final release.
- Stage 1 remains 30/40 provisional; Gate 10 0/10 formally unvalidated; Stage 2 unauthorized. No indicator feature work, deployment, paid service or Cloudflare resource creation occurred.
- External WebSocket acceptance remains: real Firebase E2E; Cloudflare production Worker/DO namespace and public WSS; durable receipt export/restore; browser/Android WebView lifecycle; ACK load/latency/quota/retention measurements; and verified provider provenance.
