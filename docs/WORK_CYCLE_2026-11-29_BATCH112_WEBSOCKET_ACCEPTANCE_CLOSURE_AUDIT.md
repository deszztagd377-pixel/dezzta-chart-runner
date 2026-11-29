# WORK CYCLE 2026-11-29 — BATCH 112
## WebSocket acceptance closure audit: source coverage, identity, hosting, persistence, and device evidence

**Date:** 29 November 2026  
**Target:** 24 December 2026 — 25 days by date difference  
**Application repo:** `deszztagd377-pixel/dezzta-chart`  
**Runner/docs repo:** `deszztagd377-pixel/dezzta-chart-runner`  
**PR:** [#13](https://github.com/deszztagd377-pixel/dezzta-chart/pull/13), OPEN/unmerged  
**Source/test SHA with verified terminal CI:** `8b9ed0ffc464aafd41c61f09d248d2faefab3452`

## 1. Executive disposition

The WebSocket implementation has progressed beyond protocol scaffolding. The inspected branch contains a FastAPI ticket-authenticated WebSocket route, Firebase Admin token verification, instrument entitlement checks, replay and snapshot handoff, digest validation, per-socket ACK event ledger, durable SQLite receipt/fencing, and Redis lease ownership checks. The frontend has durable-cursor and replay/resnapshot handling tests.

The remaining WebSocket acceptance is predominantly **owner-environment and real-client evidence**, not an unimplemented ACK protocol. No production endpoint, owner-host Firebase/Redis configuration, real browser/Android WebView test, or load/soak result was established by this audit. Keep production ACK disabled by default.

This audit did not modify application runtime source and did not trigger deployment or CI. The available GitHub connector does not provide a checkout/terminal for local execution; new code must not be represented as tested without a real exact-SHA workflow run.

## 2. Five parallel engineering workstreams

### A — Client transport, reconnect, replay and cursor

Files read:
- `src/services/ohlcvWebSocketClient.ts`
- `src/services/ohlcvWebSocketClient.test.ts`
- `src/services/ohlcvStreamProtocol.ts`
- `src/services/ohlcvStreamSupervisor.test.ts`

Observed source/test coverage:
- Rejects plaintext remote WebSocket transport in production.
- Authenticates, subscribes to exact series, applies snapshot and updates.
- Snapshot cursor advances only after the snapshot consumer accepts the snapshot.
- Recomputes SHA-256 event digest before applying the frame.
- ACK capability is not sent unless server advertises it.
- Replay cursor advances only after durable ACK confirmation.
- Rejects malformed/mismatched ACK confirmations and SQLite cursors.
- Rejects sequence gaps, invalid resnapshot instructions, mismatched resnapshot watermarks and missing durable cursor.
- Handles ticket renewal, heartbeat timeout, unsolicited pong, observer exceptions and transport cleanup.
- Supervisor tests cover disconnect before replay completion and use of prior durable cursor on reconnect.

Disposition: **GREEN — repository source/test coverage for these client invariants.** This does not prove real browser storage, real network handover, process death, or Android WebView behavior.

### B — Identity, ticket, entitlement and authorization

Files read:
- `backend/app/identity.py`
- `backend/app/websocket_tickets.py`
- `backend/app/entitlements.py`
- `backend/app/main.py`
- `backend/tests/test_identity.py`
- `backend/tests/test_api.py`

Observed source/test coverage:
- Firebase Admin verifier invokes `verify_id_token(..., check_revoked=True)`.
- Verifier enforces expected Firebase issuer, project audience, nonempty bounded subject and consistent UID/SUB when both are present.
- Invalid, expired/revoked SDK errors are normalized without leaking SDK details.
- WebSocket ticket is purpose-bound, short-lived (90 seconds), single-use and consumed through shared guard/ticket store in production.
- Ticket renewal is subject-bound; route tests include revoked instrument entitlement recheck.
- Client cannot select the account subject; the route derives it from the verified principal.
- Production startup requires Firebase project ID and Redis URL; production Redis URL must use TLS and ACL credentials.

Test limitation:
- `test_identity.py` injects a fake verifier callable or a fake Firebase Admin module. Route tests use synthetic test identity. This is useful deterministic coverage, but it is not a real Firebase project/token/revocation/entitlement E2E.

Disposition: **GREEN — implementation and deterministic tests. YELLOW — real project acceptance.**

### C — Backend ACK transaction, receipt durability and lease fencing

Files read:
- `backend/app/ohlcv_ack_session.py`
- `backend/app/ohlcv_consumer_receipts.py`
- `backend/app/ohlcv_redis_ack_lease.py`
- relevant sections of `backend/app/main.py`
- `backend/tests/test_ohlcv_ack_session.py`
- `backend/tests/test_ohlcv_consumer_receipts.py`
- `backend/tests/test_ohlcv_redis_ack_lease.py`
- route-level ACK tests in `backend/tests/test_api.py`

Observed source/test coverage:
- Per-socket bounded ledger resolves ACK only against events successfully sent on that socket.
- Exact stream, sequence, cursor, event ID and digest are validated.
- SQLite WAL receipt transactions serialize writes using `BEGIN IMMEDIATE`.
- Durable cursor/sequence are monotonic; duplicate ACK is idempotent; conflicting identity and stale fence are rejected.
- Fencing counter is durable across store reopen.
- Redis lease uses atomic NX/PX acquisition and token-checked ownership/renew/release.
- Route test verifies durable receipt exists before `market_data.acknowledged`.
- Route test simulates lease replacement while SQLite receipt commit is in progress; old socket is not sent ACK confirmation.
- Two-writer receipt race asserts stale owner cannot move cursor backwards.

Deployment constraint:
- SQLite WAL is a same-host persistence primitive. It is not a shared multi-host database when each host has its own file, and a network filesystem must not be assumed safe for WAL. The documented first deployment profile is a single owner-controlled host with persistent volume. Keep ACK off for multi-host owners until shared receipt semantics are independently proven.

Disposition: **GREEN — deterministic transaction/lease tests. YELLOW — owner-host topology and restart acceptance.**

### D — Hosting, TLS/WSS, cost and deployment inventory

Read-only Cloudflare account inventory:
- Worker Scripts: one script, `dezzta-chart-runner-relay`.
- Cloudflare Tunnels: zero.
- Worker Domains: zero.
- Zones: zero.

This is the runner relay, not the DEZZTA CHART market-data WebSocket service. The inspected Cloudflare account does not currently evidence a public WSS route for the application.

Read-only Vercel inventory:
- Projects exist for `dezzta-chart` and `dezzta-chart-ws-poc`.
- Both have the default `vercel.app` project domain.
- The most recent inspected application-project deployments are docs-branch builds (some canceled, an older docs build ready); none is tied to exact source/test SHA `8b9ed0ffc464aafd41c61f09d248d2faefab3452`.
- The WebSocket PoC project's latest inspected READY deployment is tied to older commit `7c68cb344d6213b04114c64548a00ccf49c1ed14`, not the exact validated source/test SHA. No deployment exists for SHA `8b9ed0ffc464aafd41c61f09d248d2faefab3452` in either project.
- `vercel.json` / `poc/vercel_ws/vercel.json` keep automatic deployment disabled on the active application and phase-2 branches.
- No deployment was triggered by this audit.

Official Vercel documentation now states WebSocket support in Functions is generally available (20 October 2026), but connection behavior still follows Function invocation limits and pricing. Each connection is pinned to one Function instance and closes at the function's maximum duration; reconnect and external shared state remain application responsibilities. Therefore a READY PoC deployment is not production acceptance, and Vercel is not assumed to be zero-cost merely because the project exists.

References:
- https://vercel.com/changelog/websocket-support-is-now-generally-available
- https://vercel.com/kb/guide/do-vercel-serverless-functions-support-websocket-connections
- https://vercel.com/docs/functions/limitations

Deployment docs nominate OCI Always Free as a candidate single-host topology, but explicitly state this is not proof of an actual tenancy, VM, public hostname or WSS endpoint. No owner-host inventory was available to verify those prerequisites.

Disposition: **YELLOW — no public application WSS endpoint/owner-host proof established. No deployment performed.**

### E — CI, integration branch and release evidence

Exact source/test SHA `8b9ed0ffc464aafd41c61f09d248d2faefab3452` has four previously verified required workflows in terminal SUCCESS:
- Automated Tests [46213416557](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416557).
- CodeQL [46213416576](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416576).
- OCI ARM64 [46213416571](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416571).
- Full Git History Secret Audit [46213416600](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416600).

Recorded Automated Tests result: frontend 35 test files passed; backend 1,509 passed, 1 skipped, 6 warnings; dedicated Redis TLS fixture and backend/container smoke/image-scan steps completed. These results apply to the exact SHA above, not a later source change.

Fresh GitHub compare of the current branch ref `work/batch95-websocket-ack-protocol` against `phase-2/market-data-foundation`:
- Status: `diverged`.
- Ahead: **219 commits**.
- Behind: **16 commits**.
- Current base SHA: `106082a92b1876125ccdf24065b751c000f1de8a`.
- Merge base: `4979bd4a69dfd37b4571a125790150931c4154ee`.

This count supersedes earlier 213/16 documentation. The connector compare response did not expose the current head SHA, so this report does not invent one. PR #13 remains OPEN/unmerged. Do not merge, rebase, force-push or update branch blindly. Inspect the 16 base-side commits and resolve the divergence on an isolated branch before exact-head CI.

Disposition: **GREEN — historical exact-source CI. YELLOW — current integration/merge readiness.**

## 3. WebSocket acceptance closure checklist

| Acceptance | Current evidence | Status |
|---|---|---|
| Client protocol, digest, cursor, replay/resnapshot | Source + deterministic tests | 🟩 |
| FastAPI ACK route and bounded per-socket ledger | Route + ledger tests | 🟩 |
| Durable receipt commit before ACK confirmation | Route test + SQLite receipt tests | 🟩 |
| Redis lease, token ownership, durable fencing | Unit/integration fixtures + CI TLS fixture | 🟩 |
| Firebase issuer/audience/expiry/revocation code path | Fake-SDK and route fixtures | 🟨 real project E2E |
| Instrument entitlement grant/revoke | SQLite adapter and synthetic route tests | 🟨 real project E2E |
| Shared Redis ticket/lease store on owner host | Test Redis TLS/ACL fixture | 🟨 owner-host proof |
| Durable receipt DB on actual persistent owner volume | Local CI SQLite only | 🟨 owner-host restart/restore |
| Public HTTPS/WSS reverse-proxy upgrade | No verified app endpoint | 🟨 owner-host deployment |
| Real browser reconnect/network handover | No real browser E2E evidence | 🟨 |
| Android WebView process death/reconnect | No real device E2E evidence | 🟨 |
| Multi-host receipt/lease takeover | Synthetic lease race; no owner topology | 🟨 |
| Load/soak, p95/p99 ACK latency, queue pressure, retention | No owner-host benchmark | 🟨 |

**Production ACK rule:** keep `WEBSOCKET_CONSUMER_ACK_ENABLED=false` until all yellow owner-environment and real-client acceptance rows are proven. Do not convert test-fixture green into production green.

## 4. Execution order to close WebSocket acceptance

1. **Branch integrity:** inspect all 16 base-side commits, identify overlapping files, resolve on an isolated branch. Do not alter application `main`.
2. **Exact-source CI:** on the reconciled SHA, require Automated Tests, CodeQL, Secret Audit and OCI ARM64 to reach terminal conclusions; record exact SHA and run IDs.
3. **Owner-host readiness:** use existing no-incremental-cost host only. Confirm Firebase project remains no-billing, Redis TLS/ACL/private bind, persistent SQLite volume and backup/restore. Do not send credentials in chat.
4. **Public WSS:** configure the already-owned domain/reverse proxy only if it creates no incremental charge; validate TLS chain, upgrade headers, origin allow-list, heartbeat and ticket renewal.
5. **Real-client matrix:** web and Android WebView; initial auth, revoked entitlement, ticket expiry/renewal, snapshot, replay, disconnect during replay, reconnect, process restart, network handover, duplicate ACK, lease takeover and forced resnapshot.
6. **Load/soak:** bounded consumer count and event rate first; measure throughput, p50/p95/p99 ACK latency, queue high-water, SQLite lock wait, Redis lease churn, memory, WAL growth and recovery time. Define numeric SLOs before running; stop before any free quota or host safety limit is approached.
7. **Acceptance sign-off:** publish sanitized logs, exact build SHA, environment topology, test matrix and measured results. Only then close WebSocket acceptance and proceed to Gate 10 validation as requested.

## 5. Stage, cost and release boundary

- Stage 1: 30/40 provisional; unchanged.
- Gate 10: 0/10 formally closed; unchanged.
- Stage 2: not authorized until Stage 1 is 40/40 and owner explicitly approves.
- Indicator feature development: not started in this cycle.
- No application runtime source changed.
- No GitHub workflow dispatched in this cycle; previously inspected exact-SHA runs were terminal.
- No Vercel deployment, Cloudflare resource change, paid service, billing change, market-data provider activation or recurring automation.
- 24 December target remains 25 days away by date difference. This is a high-risk schedule for all six stages plus final APK; no completion guarantee is asserted.

**Final engineering statement:** the ACK protocol and deterministic test foundation are substantially implemented. WebSocket is not yet production-accepted because owner-host Firebase/Redis/storage, public WSS, real browser/Android behavior and load evidence remain unproven. The next milestone is not another protocol rewrite; it is exact-branch reconciliation followed by owner-environment acceptance.
