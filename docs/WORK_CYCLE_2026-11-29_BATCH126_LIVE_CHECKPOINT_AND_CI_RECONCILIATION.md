# Batch 126 — Live checkpoint, exact-head CI, WebSocket and Stage 1 reconciliation

**Date:** 29 November 2026 (Asia/Jakarta)  
**Application repository:** `deszztagd377-pixel/dezzta-chart`  
**Runner/documentation repository:** `deszztagd377-pixel/dezzta-chart-runner`  
**Application PR:** [#13](https://github.com/deszztagd377-pixel/dezzta-chart/pull/13) — OPEN, unmerged  
**Current inspected PR source HEAD:** `3671839a461800b752c200c514923cb55c2d8187`  
**Deadline:** 24 December 2026 — 25 calendar days by date difference

## 1. Executive result

This is a read-only engineering reconciliation plus a documentation update. No application runtime code, app branch, PR, deployment, Cloudflare resource, billing setting, secret, DNS record, or recurring automation was changed.

The current PR source HEAD `3671839a461800b752c200c514923cb55c2d8187` has **4/4 required GitHub Actions workflows terminal SUCCESS**. The Automated Tests job completed **43/43 steps SUCCESS**. This is exact-commit repository CI evidence only; it is not owner-environment production acceptance.

The official project state remains **Stage 1 = 30/40 provisional (75%)**, **Gate 10 = 0/10 formally closed**. No stage transition or acceptance points are awarded by this report.

## 2. Exact-head CI evidence — SHA `3671839a`

| Required workflow | Run | Terminal result |
|---|---:|---|
| Automated Tests | [46242497851](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46242497851) | SUCCESS — 43/43 job steps |
| OCI ARM64 Image Readiness | [46242497822](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46242497822) | SUCCESS |
| Full Git History Secret Audit | [46242497773](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46242497773) | SUCCESS |
| CodeQL Security Analysis | [46242497742](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46242497742) | SUCCESS |

The Automated Tests job was queried after completion; its steps include dependency installation/audit, frontend tests/build, synthetic Cloudflare Worker Node and workerd/Miniflare tests, Durable Object runtime tests, Tunnel Compose validation, backend dependency audit/tests, Redis TLS fixture, synthetic ACK/outbox/metrics benchmarks, backend container build/smoke/image scan, and cleanup. All 43 steps were terminal SUCCESS.

**Evidence boundary:** these checks validate the tested repository commit and CI fixtures. They do not prove a live Cloudflare Tunnel, public WSS endpoint, real Firebase project, owner-host Redis/SQLite persistence, real browser/Android WebView lifecycle, or production load capacity.

## 3. Five distinct engineering workstreams

### A — Frontend WebSocket transport and cursor integrity

Inspected `src/services/ohlcvWebSocketClient.ts` (702 lines) and its current source blob. The client includes a stable ACK consumer identity, capability-gated ACK negotiation, bounded ACK batching/response timers, durable-cursor handling, and replay/resnapshot safeguards. The associated frontend tests and build are included in the exact-head Automated Tests workflow.

**Status:** GREEN for repository CI/source coverage. Real browser and Android WebView acceptance remains open.

### B — FastAPI identity, ACK transaction, receipts and lease fencing

Inspected `backend/app/main.py` (2,123 lines), `backend/app/ohlcv_consumer_receipts.py` (402 lines), `backend/app/ohlcv_redis_ack_lease.py` (141 lines), and `backend/app/websocket_tickets.py`. The source has Firebase identity verification, a bounded per-socket ACK ledger, file-backed SQLite receipts with serialized monotonic commits, Redis token-checked consumer leases/fencing, and short-lived tickets bound to the exact allowed Origin. Ticket consumption and renewal compare the stored Origin; route tests cover cross-Origin rejection and renewal binding. Startup rejects ACK enablement when the required shared Redis security client is absent.

**Safety default:** `WEBSOCKET_CONSUMER_ACK_ENABLED=false` in the committed Cloudflare Tunnel Compose environment. Keep production ACK disabled until the owner environment and real clients are accepted.

**Status:** GREEN for source and deterministic CI, including exact-Origin ticket binding; YELLOW for real Firebase, owner-host Redis, durable-volume and restart acceptance plus production proxy/Origin configuration.

### C — Cloudflare edge, Tunnel and Durable Objects

Inspected `cloudflare/proof/worker.mjs` (2,080 lines) and `cloudflare/tunnel/compose.yaml` (68 lines). The Worker is explicitly a **synthetic-only proof**, not production market data and not wired to production FastAPI/Firebase/provider/UI. The Compose file defines backend + cloudflared, persistent backend data and safe opt-in defaults; its model is validated by CI.

The latest recorded connected Cloudflare account inventory in Batch 124/125 reports **0 DNS zones and 0 named Tunnels**. No public application WSS hostname or live Tunnel is evidenced. No Cloudflare resource was created in this cycle.

**Status:** GREEN for repository proof/Compose validation; YELLOW for actual owner-zone/Tunnel/origin/public-WSS deployment and acceptance.

### D — Security, dependency and supply-chain checks

Exact-head CodeQL, full Git-history secret audit, dependency audit, and container build/smoke/image scan completed in the Automated Tests/security workflows. No secret values were read or exposed. No billing or credential setting was changed.

**Status:** GREEN for the queried exact-head CI results. This is not a substitute for owner-host secret injection/rotation and runtime hardening.

### E — Performance, persistence, observability and release readiness

The latest Automated Tests workflow completed the synthetic ACK, outbox and metrics benchmark steps. Detailed numeric benchmark values in Batch 125 belong to its earlier reviewed source/test SHA `ea670b29154ef430609b9680fe35e370b46fdebc`; they must not be silently relabelled as measurements from SHA `3671839a`.

For historical context only, Batch 125 recorded:
- Synthetic ACK: 1,000 ACKs / 4 consumers; 841.223 ACK/s; p50 2.433 ms, p95 15.496 ms, p99 37.181 ms; 1,000/1,000 Redis TLS lease renewals and 4/4 durable receipts.
- Synthetic outbox: 1,000 bars persisted/replayed; persist p50 2.447 ms, p95 7.936 ms, p99 19.507 ms.
- Synthetic metrics collector: 16-thread case had 151 retries and flush p95/p99 574.917/1,190.019 ms. This remains a contention profiling/tuning signal, not a capacity pass.

The exact-head workflow reran the benchmark steps, but this report does not claim the historical numeric values as current-head artifact results without re-reading those artifacts.

**Status:** GREEN for CI execution; YELLOW for owner-host load/soak, contention, retention, quota, backup/restore, metrics, alerts and incident recovery.

## 4. PR integration boundary

Fresh compare of the exact PR source SHA against the approved base:

- Base branch: `phase-2/market-data-foundation`.
- Base SHA: `106082a92b1876125ccdf24065b751c000f1de8a`.
- PR source SHA: `3671839a461800b752c200c514923cb55c2d8187`.
- Merge base: `4979bd4a69dfd37b4571a125790150931c4154ee`.
- Compare status: `diverged`.
- Ahead: **289**; behind: **16**.
- GitHub PR #13 reports `mergeable=false`.

The PR changes 62 paths across CI, backend, frontend, Cloudflare proof/Tunnel, tests and documentation. `backend/app/main.py` is a substantive overlap area. Do not merge, rebase, force-push, retarget, or overwrite either side wholesale. The 16 base-side commits and overlapping runtime contracts require semantic review on an isolated integration branch, followed by targeted tests and exact-head 4/4 CI. No integration mutation was performed in this cycle.

## 5. Official Stage 1 and Gate 10 state

- Stage 1: **30/40 provisional (75%)**.
- Gate 10: **0/10 formally validated**.
- Remaining owner-evidence criteria: **8, 20, 25, 30, 31, 34, 35, 36, 38, 39**.
- Stage 2: not authorized; Stage 1 must reach 40/40 and the owner must explicitly approve transition.
- Indicator feature development remains out of scope during Stage 1; foundational interfaces only.

Remaining evidence classes:
- #8 owner-host secret injection, permissions and rotation.
- #20 real Firebase signed-token, revocation and entitlement E2E.
- #25 owner-host Redis TLS/ACL, persistence and restart.
- #30 owner-host SQLite restore drill with measured recovery.
- #31 encrypted off-host backup and key custody.
- #34 persistent-volume recreation/restart proof.
- #35 public HTTPS/runtime configuration.
- #36 public WSS handshake and real client E2E.
- #38 production metrics, logs, retention, quota and alert thresholds.
- #39 alert delivery and incident/recovery drill.

CI, synthetic fixtures, documentation and local Compose validation cannot substitute for these owner-controlled proofs. No Stage 1 score was increased.

## 6. APK and deployment boundary

The previously recorded APK is an older debug artifact from SHA `e7e9c9c93c7a9c61d580a326c2f5127535a7b21f`; it is not the final release-signed, owner-device-accepted APK. Final signing and physical-device acceptance remain release work and must not be represented as complete.

No Vercel deployment was triggered. No production deployment, Cloudflare resource, domain purchase, paid service, trial, billing change, or APK publication was performed. No recurring 10-minute automation was created or re-enabled; the owner cancellation remains authoritative.

## 7. Critical path to 24 December

There are 25 calendar days from 29 November to 24 December. All six stages plus final APK in that window are **high schedule risk** based on the remaining owner-environment dependencies and sequential stage gates; no delivery guarantee is asserted.

Recommended parallel repository tracks:
1. Semantically classify the 16 base-side commits and prepare a conflict map; no merge operation.
2. Review production Origin allow-list, trusted proxy/host handling, canonical series binding and ticket threat model before public exposure; exact-Origin ticket lifecycle is now implemented and covered by repository tests.
3. Profile SQLite writer contention, transaction duration, retry/backoff, WAL checkpoint and collector batching.
4. Complete outbox retention/consumer lease edge-case tests and failure-injection coverage.
5. Prepare browser/Android WebView E2E harness and owner-host acceptance scripts/runbook.

Sequential owner acceptance path:
owner-controlled DNS/host and credentials → Cloudflare Tunnel/public HTTPS/WSS → Firebase identity/entitlement E2E → Redis/SQLite persistence and restore → browser/Android lifecycle → bounded load/retention/quota/alert/incident drills → 40/40 evidence dossier → Gate 10 only after explicit authorization → Stage 2–6 in order → final signed APK.

## 8. Operational honesty and control rules

- This cycle did not run background/autonomous work and did not wait unattended.
- The current exact-head CI run was explicitly polled after completion and verified terminal SUCCESS.
- Do not claim a workflow is running without a live status query.
- Do not create or schedule a replacement for the cancelled 10-minute automation.
- Keep Cloudflare as the selected edge architecture; do not deploy the synthetic proof as production.
- Keep production consumer ACK disabled until all owner-environment acceptance is complete.
- ZERO COST is a hard constraint; fail closed/degrade rather than silently incur charges.
- No Gate 10 validation, Stage 2 transition, feature expansion, or production activation is implied by this report.

## 9. Evidence links

- [PR #13](https://github.com/deszztagd377-pixel/dezzta-chart/pull/13)
- [Automated Tests — 46242497851](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46242497851)
- [OCI ARM64 — 46242497822](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46242497822)
- [Secret Audit — 46242497773](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46242497773)
- [CodeQL — 46242497742](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46242497742)
- [Previous operational load dossier — Batch 125](WORK_CYCLE_2026-11-29_BATCH125_STAGE1_OPERATIONAL_LOAD_AND_ACCEPTANCE_DOSSIER.md)


## 10. Fresh Cloudflare account inventory — read-only, 29 November 2026

A new read-only API inventory was performed against the currently connected Cloudflare account after the report draft:

- DNS zones: **0**.
- Cloudflare Tunnels (`cfd_tunnel`, excluding deleted): **0**.
- Worker scripts: **1**, `dezzta-chart-runner-relay` (last modified 26 November 2026).
- No Worker, Tunnel, DNS, secret, route, billing or deployment mutation was performed.

This confirms that the current connected account does not provide the zone/Tunnel prerequisites for a public application WSS hostname. The existing relay Worker is not the application market-data WebSocket service. Do not route or repurpose it; the owner has cancelled recurring automation and existing relay configuration must remain untouched/inert.


## 11. ZERO-COST guardrail — current official Cloudflare limits checked 29 November 2026

Current official Cloudflare documentation was checked against the selected Free architecture:

- Workers Free: 100,000 requests/day and 10 ms CPU time per invocation.
- Durable Objects Free: 100,000 requests/day and 13,000 GB-s/day.
- SQLite-backed Durable Objects Free: 5 million rows read/day, 100,000 rows written/day, and 5 GB total stored data.
- Cloudflare documents that exceeding a Free allowance causes further operations of that type to fail until the daily reset; it does not justify enabling a paid plan.

Engineering consequence: add quota headroom alarms/metrics and fail-closed or explicitly degraded behavior before activation. Do not promise unlimited zero-cost capacity. Confirm the actual workload against these ceilings before any production traffic. Official references: [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) and [Durable Objects pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/).
