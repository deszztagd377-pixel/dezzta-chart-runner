# WORK CYCLE 2026-11-29 — BATCH 108
## Exact-head evidence reconciliation, WebSocket review, and authoritative status refresh

**Date:** 29 November 2026  
**Application repository:** https://github.com/deszztagd377-pixel/dezzta-chart  
**Runner/documentation repository:** https://github.com/deszztagd377-pixel/dezzta-chart-runner  
**Application branch:** `work/batch95-websocket-ack-protocol`  
**PR:** #13 — OPEN, unmerged  
**Validated source/test SHA:** `8b9ed0ffc464aafd41c61f09d248d2faefab3452`  
**Base SHA:** `4979bd4a69dfd37b4571a125790150931c4154ee`  
**Deadline:** 24 December 2026 — 25 days by date difference from this checkpoint.

## 1. Executive result

Batch 108 performed a six-track read-only engineering reconciliation and corrected the stale top-level application status document. The Batch 107 source/test implementation remains the validated code checkpoint; this batch did not alter application runtime code, enable production ACK, deploy services, build an APK, merge PR #13, or change application `main`.

The application status document `PROJECT_STATUS.md` was refreshed on the feature branch by commit `5d000a93af0e5fdc109ee5e0a470aa2d92e69b07`. The updated file was read back from the branch and its content SHA verified as `aa8104bd73c646494e307877ade5203cf2dafff7`. This was documentation-only; no application test result is claimed for this documentation commit.

## 2. Six distinct engineering tracks

| Track | Inspection / action | Evidence and disposition |
|---|---|---|
| A — Frontend WebSocket correctness | Read the exact Batch 107 source diff and regression test. Snapshot cursor is persisted only after `onSnapshot` returns successfully. | Source/test SHA `8b9ed0f...`; exact-head CI passed 4/4. No additional source edit in Batch 108. |
| B — Backend ACK and persistence | Reviewed receipt-store and Redis lease implementation boundaries. Receipt commit checks the latest durable fencing token; Redis lease is token-checked. | Production ACK remains OFF by default. File-backed SQLite receipts are not a supported multi-host shared database design; owner-host durability/topology evidence remains mandatory. |
| C — CI / security / portability | Read back all four GitHub Actions jobs and their steps for the exact source/test SHA. | Automated Tests, CodeQL, OCI ARM64, and full Git-history secret audit all terminal SUCCESS. |
| D — Repository integration | Compared exact source/test SHA `8b9ed0f...` with base `4979bd4...`. | Compare API returned 207 ahead / 0 behind. This comparison is for the exact source SHA, not necessarily the later documentation-only branch tip. Do not merge/rebase/force-push without fresh PR metadata and a reviewed plan. |
| E — Stage / release governance | Reconciled Stage 1 acceptance matrix, roadmap, Android workflow policy, and release boundary. | Stage 1 remains 30/40 provisional; Gate 10 is 0/10 formally closed. Ten owner-evidence criteria remain open. No indicator feature work. No APK built for Batch 107 source SHA. |
| F — Cost / deployment controls | Reviewed Vercel quota evidence and runner restrictions. | No deployment, paid service, billing change, new Cloudflare resource, or recurring automation. Old Vercel `build-rate-limit` status contexts observed on older SHA `e7e9c9c...` are not current source CI results. |

## 3. Exact-head CI evidence — Batch 107 source/test SHA

All four workflows below were independently read back through their job records. Every returned job and listed step is terminal SUCCESS.

- Automated Tests [46213416557](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416557) — 41/41 steps; frontend 35 test files passed; backend 1,509 passed, 1 skipped, 6 warnings; dedicated Redis TLS fixture, backend/container smoke and image scan steps completed.
- CodeQL [46213416576](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416576) — Python and JavaScript/TypeScript jobs SUCCESS.
- OCI ARM64 Image Readiness [46213416571](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416571) — native ARM64 build and smoke-test steps SUCCESS.
- Full Git History Secret Audit [46213416600](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416600) — complete reachable history scan SUCCESS.

The exact-source commit is `8b9ed0ffc464aafd41c61f09d248d2faefab3452`. No CI success is attributed to the later documentation-only status commit.

## 4. WebSocket acceptance boundary

The latest client regression prevents a reconnect checkpoint from advancing when the chart rejects a snapshot. This complements the prior rule that replay/live cursors advance only after durable server ACK.

Still not accepted for production:
1. Real Firebase signed-ticket, audience, expiry, revocation, and instrument-entitlement E2E.
2. Owner-host Redis TLS/ACL, certificate rotation, persistence, restart, and recovery.
3. A supported shared durable receipt topology for all backend processes; independent per-host SQLite files are not cluster-wide durability.
4. Public authenticated HTTPS/WSS origin, reverse-proxy behavior, timeout, and reconnect acceptance.
5. Browser and Android WebView reconnect, process restart, network handover, replay, and lease-takeover E2E.
6. Throughput, p95/p99 ACK latency, SQLite contention, bounded retention, and slow-consumer behavior.

Keep `WEBSOCKET_CONSUMER_ACK_ENABLED=false` until the owner-controlled production evidence exists. CI and synthetic fixtures do not close these acceptance items.

## 5. Stage and deadline accounting

- Stage 1: **30/40 provisional (75%)**.
- Gate 10: **0/10 formally closed**.
- Remaining owner-evidence criteria: **8, 20, 25, 30, 31, 34, 35, 36, 38, 39**.
- Stage 2: not authorized until Stage 1 is 40/40 and the owner explicitly approves.
- Stages 3–6: not yet accepted.
- Android final release APK: not yet accepted; release signing and device E2E remain open.
- Deadline: 24 December 2026; 25 days by date difference from 29 November.

The six-stage deadline plus release APK remains high-risk. No mathematical schedule estimate can make owner-host evidence, external signing, and device acceptance guaranteed. Prioritize closure of owner-evidence blockers and integration risk; do not inflate the Stage 1 score from CI alone.

## 6. Repository and safety controls

- PR #13 remains OPEN and unmerged. The exact source SHA comparison is 207 ahead / 0 behind relative to the recorded base. The latest documentation-only branch tip and raw PR mergeability were not independently queried in this batch.
- Do not merge, rebase, or force-push blindly.
- Do not deploy to Vercel to obtain a green label; current GitHub Actions provide exact-source CI evidence.
- Do not trigger manual Cloudflare AI audit workflows without verified free quota and separate approval.
- Do not create or enable recurring 10-minute automation. It remains cancelled.
- Do not commit, print, rotate, or repurpose secrets.
- Keep application `main` untouched.
- No paid tools/services, billing changes, production deployment, APK build, or new Cloudflare resource were initiated in this batch.

**Acceptance rule:** code CI is necessary but not sufficient for production acceptance. No gate closure without its own evidence. No Stage 2 implementation before Stage 1 40/40 and explicit owner approval.


## Addendum — Stage 1 matrix comparison correction

After the initial Batch 108 report was written, a fresh compare was performed for the feature-branch documentation head `32f737ae0ebc1fc1db87599db54d84bb5153a08c` against base `4979bd4a69dfd37b4571a125790150931c4154ee`. The API returned **ahead 213 / behind 0** with status `ahead`, not `diverged`. The earlier divergence/behind counts in the matrix were stale. The matrix was corrected in documentation-only commit `a67d98aafed69701dd5e1e402d28ae23c3540b17`, then clarified in documentation-only commit `8a8885f27ee25c1b760a27d6fd599d8c6ce94754` to describe the compared head without incorrectly calling it the latest branch tip. No CI result is claimed for either documentation-only commit. The raw PR mergeability field remains unqueried in Batch 108, so the compare result must not be treated as proof that PR #13 is mergeable.
