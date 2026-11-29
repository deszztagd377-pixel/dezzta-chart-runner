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


## Addendum — Batch 110B: corrected branch graph, Cloudflare ingress and quota model (29 November 2026)

- **Documentation CI:** application docs-only commit `15bf6812bd34deb3af96767ce867e908805c61ef` completed [Automated Tests run 46218775004](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46218775004) with terminal SUCCESS; 41/41 job steps completed. Application source/test HEAD remains `a2d3d3e4eb0873d6f49d1c5ddd4cd61f2627709d`, whose four required workflows are 4/4 SUCCESS.
- **Correct PR graph:** PR #13 is 220 commits ahead and 16 commits behind the live base `phase-2/market-data-foundation`; current base SHA `106082a92b1876125ccdf24065b751c000f1de8a`, merge base `4979bd4a69dfd37b4571a125790150931c4154ee`. GitHub still reports `mergeable=false` / `dirty`. Fifteen paths overlap; key divergent source files are `backend/app/main.py` and `src/services/ohlcvWebSocketClient.ts`. The stream event module, stream protocol module and Cloudflare proof worker have identical blobs across both refs. No merge/rebase/force-push was performed.
- **Cloudflare account inventory correction:** connected account contains one deployed runner relay Worker, zero Durable Object namespaces, zero named Cloudflare Tunnels and zero DNS zones. Relay schedules are empty. Its four deployments are for the runner preflight relay only; it is not the market-data WSS origin. No secret values were accessed.
- **Recurring automation:** five app workflows and five runner workflows were inspected; none defines a `schedule:` trigger. Cloudflare relay schedules are empty. The cancelled 10-minute loop remains disabled.
- **Cloudflare free-tier cost model:** current synthetic DO proof uses 10-second ACK batching and 20-second text heartbeat. A new ACK writes one receipt row and one lease row; each heartbeat writes one lease row. That is 21,600 SQL row writes/day per continuously active consumer-series. Against the official 100,000 rows-written/day Free ceiling, the simplified upper bound is 4.6 active consumer-series before any other writes. A 30-second ACK interval reduces the simplified model to 10,080 rows/day, about 9.9 active consumer-series. These are arithmetic bounds from current source defaults, not measured production throughput. This is a production cost blocker for putting the current receipt protocol directly on DO SQLite without write-amplification optimization.
- **Architecture recommendation:** validate Cloudflare Tunnel as public HTTPS/WSS ingress to the existing FastAPI + Redis + SQLite backend on an owner-controlled always-on host. Cloudflare documents Tunnel as available on all plans, outbound-only from the origin, and compatible with WebSockets on all plans. This avoids moving the live provider socket and durable ACK receipts into the synthetic-only DO. It is conditional on an existing owner host and domain; the connected account currently has no DNS zone or Tunnel, so no route was created. Official sources: https://developers.cloudflare.com/tunnel/ ; https://developers.cloudflare.com/network/websockets/ ; https://developers.cloudflare.com/cloudflare-one/faq/cloudflare-tunnels-faq/.
- **Governance unchanged:** Stage 1 30/40 provisional; Gate 10 0/10; Stage 2 unauthorized; no indicator implementation; no paid service, deployment, Tunnel creation, DO namespace creation or APK publication.


## Addendum — Batch 111 exact-head CI and ACK benchmark (29 November 2026)

Application source/test HEAD: `2a9c2dba186f17842969b97198cb501954261426`.

- Exact-head CI is terminal **4/4 SUCCESS**: Automated Tests run 46219367258 (42/42 steps), CodeQL 46219367260 (Python 8/8 and JS/TS 8/8), OCI ARM64 46219367280 (7/7), Full Git History Secret Audit 46219367302 (6/6).
- Added `backend/scripts/benchmark_ohlcv_ack.py` and CI invocation inside the isolated Redis TLS/ACL fixture. It preserves production lock ordering: Redis lease acquisition precedes SQLite fence allocation; each sample asserts ownership, commits a receipt, then renews the lease.
- Synthetic ACK benchmark artifact ID `15293222901`: 1,000 ACKs, 4 concurrent consumers, 680.36 ACK/s; p50 1.51 ms, p95 19.48 ms, p99 79.74 ms, max 230.11 ms; 4/4 receipts and fence rows verified, 1,000 lease renewals confirmed, SQLite integrity `ok`. This is not a production WSS or owner-host SLO.
- Current live-base comparison at source/test HEAD: 225 ahead / 16 behind; base SHA `106082a92b1876125ccdf24065b751c000f1de8a`, merge base `4979bd4a69dfd37b4571a125790150931c4154ee`. PR #13 remains open and `dirty`; no merge/rebase was attempted.
- Cloudflare account inventory: one runner relay Worker, zero DO namespaces, zero named Tunnels, zero DNS zones; schedules empty. Five app and five runner workflows have no `schedule:` trigger.
- Cloudflare DO quota model for current synthetic proof: 21,600 SQL row writes/day per continuously active consumer-series at 10-second ACK / 20-second heartbeat; simplified Free ceiling 4.6 continuous consumer-series. Cloudflare Tunnel to an existing owner host is the preferred zero-cost ingress candidate, but no host/domain/tunnel is present in the connected account.
- Android APK remains manual-dispatch frontend-only debug packaging; no exact-head APK or device E2E.
- Stage 1 remains 30/40 provisional; Gate 10 0/10; Stage 2 unauthorized. ACK remains disabled in production configuration pending owner-controlled acceptance.
