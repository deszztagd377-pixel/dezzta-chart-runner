# WORK CYCLE 2026-11-29 — BATCH 110
## WebSocket end-to-end review, exact-head CI read-back, and six-track continuation

**Date:** 29 November 2026  
**Application repository:** https://github.com/deszztagd377-pixel/dezzta-chart  
**Runner/documentation repository:** https://github.com/deszztagd377-pixel/dezzta-chart-runner  
**Application branch:** `work/batch95-websocket-ack-protocol`  
**PR:** #13 — OPEN, unmerged  
**Validated source/test SHA:** `8b9ed0ffc464aafd41c61f09d248d2faefab3452`  
**Delivery target:** 24 December 2026 — 25 days by date difference.

## 1. Executive result

This cycle performed a six-track review of the WebSocket delivery path, persistence/fencing code, test evidence, integration state, Stage 1 acceptance boundary, and Android/cost controls. No application runtime source was changed in this cycle. This is deliberate: the available execution surface provides GitHub source and CI inspection but no local checkout/runtime in which to execute a newly edited source tree. A speculative code patch without runnable tests would violate the project's acceptance rule.

The exact source/test SHA `8b9ed0ffc464aafd41c61f09d248d2faefab3452` has four required GitHub Actions workflows terminal SUCCESS. The PR remains open and must not be merged, rebased, or force-pushed until its current PR-level mergeability and conflict resolution are explicitly reviewed.

## 2. Six parallel engineering tracks

| Track | Work performed | Result |
|---|---|---|
| A — Frontend delivery/cursor semantics | Read `ohlcvWebSocketClient.ts` and the Batch 107 regression. | Snapshot callback completes before snapshot cursor persistence. In ACK mode, replay/live reconnect cursor advances only after a valid durable ACK response. |
| B — Backend ACK ledger | Read `ohlcv_ack_session.py`. | Per-socket bounded ledger (default 4,096 pending events); records only successfully sent events; checks exact stream, contiguous sequence, increasing cursor, event ID and digest; separates resolve from commit so durable persistence precedes in-memory ACK advancement. |
| C — Durable receipts and fencing | Read `ohlcv_consumer_receipts.py` and its tests. | File-backed SQLite WAL store uses `BEGIN IMMEDIATE`; receipts are scoped by account, installation and series; cursor is monotonic; duplicate ACKs are idempotent; event identity conflicts and stale fencing tokens fail closed; durable fence counters survive Redis restarts. |
| D — Redis lease lifecycle | Read `ohlcv_redis_ack_lease.py`. | Lease uses a hashed Redis Cluster key, `SET NX PX`, token-checked ownership, renewal and release; default TTL is 45 seconds. Redis uncertainty fails closed. |
| E — CI/security/portability and integration | Queried the four exact-head run job records and compared the validated source SHA with the live integration-base branch. | Four workflows are terminal SUCCESS. The live base branch has advanced since the previously recorded base; current compare for source SHA reports 207 ahead / 16 behind. Do not merge blindly. |
| F — Stage/release/cost governance | Read the current Stage 1 matrix and runner policy. | Stage 1 remains 30/40 provisional; Gate 10 remains 0/10 formally closed. ACK remains OFF by default. No indicator development, deployment, APK build, paid service, billing change, new Cloudflare resource, or recurring automation. |

## 3. Exact-head CI — 4/4 terminal SUCCESS

All job records were read back. Every returned job and listed step was terminal SUCCESS.

- Automated Tests [46213416557](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416557) — 41/41 steps; frontend 35 test files passed; backend 1,509 passed, 1 skipped, 6 warnings. Dedicated Redis TLS fixture, backend/container smoke and image scan steps completed.
- CodeQL [46213416576](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416576) — Python and JavaScript/TypeScript jobs SUCCESS.
- OCI ARM64 Image Readiness [46213416571](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416571) — native ARM64 build and smoke-test steps SUCCESS.
- Full Git History Secret Audit [46213416600](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416600) — reachable Git history scan SUCCESS.

These results apply to the exact source/test SHA above. They do not prove that later documentation-only commits have been source-tested, and they do not prove production service acceptance.

## 4. WebSocket implementation boundaries

### Verified at source/test level

1. Frontend snapshot application precedes reconnect-cursor persistence.
2. Frontend replay/live ACK mode defers cursor advancement until the server confirms a durable receipt.
3. ACK messages are capability-gated by server protocol advertisement; the client does not send the ACK v1 schema to a server that has not advertised it.
4. The backend per-socket ledger validates cumulative ACKs against events actually sent on that socket.
5. The durable receipt store enforces monotonic cursor, event identity, generation and fencing-token rules.
6. Redis lease ownership is token-checked for acquire, renew, assert and release.

### Production acceptance remains OPEN

- Real Firebase signed-ticket verification, issuer/audience, expiry, revocation and instrument entitlement E2E.
- Owner-host Redis TLS/ACL, certificate rotation, persistence, restart and recovery evidence.
- A supported shared durable receipt topology. Independent per-host SQLite files are not a multi-host shared database; SQLite WAL must remain on a supported same-host filesystem topology.
- Public authenticated HTTPS/WSS origin, reverse-proxy behavior, TLS and timeout acceptance.
- Browser and Android WebView reconnect, process restart, network handover, replay and lease-takeover E2E.
- Load/soak evidence: throughput, p95/p99 ACK latency, SQLite contention, retention bounds, slow-consumer behavior and recovery under concurrent ownership changes.

Keep `WEBSOCKET_CONSUMER_ACK_ENABLED=false` until those production acceptance items are evidenced. Do not represent synthetic CI as public WSS acceptance.

## 5. Integration and branch safety

The live compare of `8b9ed0ffc464aafd41c61f09d248d2faefab3452` against the current `phase-2/market-data-foundation` branch reports **207 ahead / 16 behind** (diverged). The previously documented base SHA `4979bd4a69dfd37b4571a125790150931c4154ee` is historical and no longer the live base tip.

This compare does not authorize merge or rebase. PR #13 remains OPEN. Resolve the base movement with a reviewed, conflict-aware plan and rerun exact-head CI on the resulting source SHA before merge. Keep application `main` untouched.

## 6. Stage, APK and deadline

- Stage 1: **30/40 provisional (75%)**.
- Gate 10: **0/10 formally closed**.
- Remaining owner-evidence criteria: **8, 20, 25, 30, 31, 34, 35, 36, 38, 39**.
- Stage 2 remains unauthorized until Stage 1 is 40/40 and the owner explicitly approves.
- Stages 3–6 are not accepted as complete.
- Existing APK evidence is an older debug artifact from source SHA `e7e9c9c93c7a9c61d580a326c2f5127535a7b21f`; it is not a release-signed, device-accepted APK and expires 5 December 2026.
- 24 December 2026 is 25 days after 29 November by date difference. Completing all six stages and final APK within that window is a high-risk schedule, not a guaranteed outcome.

No Stage 1 point is added from this review or from CI alone. No Stage 2 feature work is started.

## 7. Cost and automation controls

- ZERO COST remains mandatory. No paid plans, trials, model APIs, paid infrastructure, or billing changes.
- No Vercel deployment was triggered for a cosmetic green status.
- No Cloudflare resource, secret, or production endpoint was created or changed.
- Recurring 10-minute automation remains cancelled; no autonomous background coding or unattended CI waiting is claimed.
- No secrets were read, printed, rotated or committed.

## 8. Next execution order

1. Obtain current PR-level metadata and identify the exact current head/base mergeability state; do not infer mergeability from a compare alone.
2. Reconcile the 16-commit base movement on an isolated work branch; preserve application `main`.
3. Extend and execute deterministic multi-connection receipt/lease race tests on the resulting source SHA, including owner takeover during delayed ACK commit, Redis lease loss between validation and durable commit, and restart/replay boundaries.
4. Verify Firebase grant validation and production event-envelope compatibility without enabling ACK.
5. Prove owner-host Redis and shared receipt topology, then public WSS and browser/Android WebView E2E.
6. Close each remaining Stage 1 owner-evidence criterion with its own artifact; only then request Stage 2 authorization.

**Acceptance rule:** no feature is marked complete without executable evidence on its exact source SHA and the required owner-controlled production evidence. No Stage 1 score inflation; no production ACK activation by default.
