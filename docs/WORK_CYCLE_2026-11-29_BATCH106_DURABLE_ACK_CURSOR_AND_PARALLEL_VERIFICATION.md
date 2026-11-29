# WORK CYCLE 2026-11-29 — BATCH 106
## Exact-head WebSocket durability correction, multi-track verification and release-control reconciliation

**Date:** 29 November 2026  
**App repository:** https://github.com/deszztagd377-pixel/dezzta-chart  
**Runner repository:** https://github.com/deszztagd377-pixel/dezzta-chart-runner  
**App branch:** `work/batch95-websocket-ack-protocol`  
**PR:** [#13](https://github.com/deszztagd377-pixel/dezzta-chart/pull/13)  
**Exact inspected HEAD:** `ab92aabc354e6341fbd907203dec4dac025241e9`  
**Base SHA:** `4979bd4a69dfd37b4571a125790150931c4154ee`  
**Deadline:** 24 December 2026 — 25 days by date difference from 29 November.

## 1. Executive result

Batch 106 verified three source commits correcting a WebSocket reconnect-integrity issue: a chart-applied event must not advance the reconnect cursor until its durable ACK is accepted. A supervisor-level regression now covers the interruption window before replay completion. The exact current HEAD completed **4/4 required GitHub workflows with terminal SUCCESS**.

This is a code/test milestone, not production WebSocket acceptance and not a Stage 1 gate closure. Stage 1 remains **30/40 provisional (75%)** and Gate 10 remains **0/10 formally closed**. PR #13 remains open and GitHub still reports `mergeable=false`. No merge, deployment, paid service, billing change, new Cloudflare resource, or application-main modification occurred.

## 2. Parallel workstreams

| Workstream | Work performed / evidence | Status |
|---|---|---|
| A — WebSocket durable cursor | Client cursor is advanced only after durable ACK confirmation; replay cursor is not persisted prematurely. Commits `04841da`, `26f2978`, `ab92aab`. | GREEN — exact-head CI passed |
| B — Supervisor reconnect safety | Removed event-application cursor advancement from supervisor; regression simulates network interruption after replay event application but before replay completion and verifies next connection resumes from cursor 7, not 8. | GREEN — exact-head CI passed |
| C — Backend receipt / Redis lease | Existing ACK v1 receipt transaction, lease/fencing and fail-closed path remain in scope; exact-head backend suite and dedicated Redis TLS/ACL integration passed. ACK flag remains OFF by default. | GREEN — CI-level only; production YELLOW |
| D — Automated test/build | Frontend 35 files / 343 tests passed; backend 1,509 passed, 1 skipped, 6 warnings; frontend build and backend container build/smoke/scan passed. | GREEN — exact-head CI |
| E — Security / supply chain | CodeQL JavaScript/TypeScript and Python succeeded; complete reachable Git-history secret audit succeeded. | GREEN — exact-head CI |
| F — ARM64 portability | Native ARM64 image build and smoke test succeeded. | GREEN — exact-head CI |
| G — Vercel release control | Checked both projects and deployment history. No deployment for the new source HEAD; latest listed records are older docs-only commits canceled by ignored-build-step rules. No deployment was started. | GREEN — deployment intentionally withheld |
| H — Android packaging | Android workflow is manual-dispatch only; no APK run exists for current HEAD. Previous debug APK is from older source SHA and expires 5 Dec 2026. | YELLOW — refresh exact-head artifact later; final release signing/device E2E still open |
| I — Stage gate / acceptance | Reconciled matrix with exact current head, exact CI links, remaining owner evidence, PR divergence and deadline arithmetic. No gate was falsely closed. | GREEN — documentation read-back pending; gate status unchanged |

## 3. Source changes and engineering rationale

### Commit 04841da — persist resume cursor only after durable ACK

- Prevents the client from checkpointing an event cursor immediately after applying a chart update while the durable consumer receipt is still pending.
- Defers the replay-completion watermark in ACK mode while a receipt is pending.
- Advances the reconnect checkpoint from the server's accepted `committedCursor` only after a valid `market_data.acknowledged` response.
- Requires ACK-capable update events to carry a valid positive SQLite cursor.
- Adds a direct WebSocket regression asserting the cursor does not advance before the ACK response.
- Removes automatic push-triggered Android builds; APK packaging remains manual to avoid unnecessary runner-minute consumption.
- Disables automatic Vercel deployment for the feature branch in both root and WebSocket POC project configuration.

### Commit 26f2978 — keep supervisor cursor behind durable ACK boundary

- Removes supervisor-level cursor advancement from `onUpdate`; applying a candle to in-memory chart state is not equivalent to durable receipt commit.
- Adds a reconnect regression: after the replay event is applied but the socket closes before replay completion/ACK, the next subscription must use the last durable cursor.
- Removes an invalid assumption that the ACK response cursor must equal a socket-local event cursor. The durable outbox cursor is a global position and can differ from the socket-local sequence/cursor.

### Commit ab92aab — prove chart event application before interruption

- Strengthens the supervisor test to assert the event has actually reached chart state before the simulated disconnect.
- Updates the replay fixture digest to match the current event payload.

## 4. Exact-head CI evidence

Exact commit: `ab92aabc354e6341fbd907203dec4dac025241e9`

| Workflow | Run | Result |
|---|---:|---|
| Automated Tests | [46210320599](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46210320599) | SUCCESS |
| CodeQL | [46210320612](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46210320612) | SUCCESS — JavaScript/TypeScript + Python |
| Full Git History Secret Audit | [46210320602](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46210320602) | SUCCESS |
| OCI ARM64 Image Readiness | [46210320589](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46210320589) | SUCCESS |

Automated Tests details from the completed job log:
- Frontend: 35 test files, **343 passed**.
- Backend: **1,509 passed, 1 skipped, 6 warnings**.
- Dedicated Redis TLS/ACL integration: **1 passed** in the separately configured fixture step.
- Redis TLS-only listener, ACL and AOF data survived a real container restart.
- Frontend build, backend image build, non-root container smoke test, persistent volume checks and image scan/report steps completed successfully.
- The single skip in the general pytest step is the same Redis TLS integration case because its isolated fixture variables are not passed to that invocation; the dedicated TLS fixture step ran it separately and passed. The six warnings are recorded, not suppressed.

All four required workflow runs are terminal. No job was left running in the inspected run set.

## 5. Vercel decision — no deployment

Project history was inspected for both:
- `dezzta-chart`
- `dezzta-chart-ws-poc`

The latest records returned for the feature branch were canceled deployments attached to the older docs-only commit `23ada994ee6f4eb59ca979c569c60d4e56e3cae2`; prior event inspection showed the ignored-build-step logic skipped them because no relevant application paths changed. No deployment was created for `ab92aabc...`.

Decision: **do not deploy merely to obtain a green label**. GitHub CI already provides exact-head frontend/backend build evidence. Public deployment would not close owner-host Redis, Firebase, WSS, device E2E or restore criteria and would spend deployment quota without proving those controls.

## 6. Stage and gate accounting

- Stage 1: **30/40 provisional = 75%**.
- Gate 10: **0/10 formally closed**.
- Remaining owner-evidence criteria: **8, 20, 25, 30, 31, 34, 35, 36, 38, 39**.
- Stage 2: preparatory only; not authorized.
- Stages 3–6: not scored/accepted.
- Overall project completion: not scored; no approved weighted denominator is recorded.

No Stage 1 percentage was increased by CI success alone. The ten remaining items need their own acceptance evidence.

## 7. Production WebSocket remains gated

ACK v1 remains disabled by default. CI validates the implementation path but does not prove:
1. real Firebase signed-ticket issuer/audience/expiry/revocation and instrument-entitlement behavior;
2. owner-host Redis TLS/ACL, certificate rotation, persistence and recovery;
3. durable receipt storage topology that remains correct across host failure and multi-host operation;
4. public HTTPS/WSS origin, proxy, timeout and reconnect behavior;
5. browser and Android WebView process-death, network-handover, replay, lease-takeover and restart E2E;
6. measured throughput, p95/p99 ACK latency, SQLite contention, retention and slow-consumer behavior.

SQLite WAL is not a multi-host shared database design. Do not enable production ACK across multiple hosts using independent local SQLite files or a network filesystem.

## 8. Android / APK boundary

The Android workflow is intentionally manual-dispatch only. Current HEAD has no Android APK workflow run. The earlier debug APK from `e7e9c9c` expires on 5 December 2026 and is not a final release APK. Refreshing a debug artifact should be scheduled after a stable frontend integration checkpoint; final release acceptance still needs an owner-controlled signing key, signature verification, installation and Android WebView E2E. Do not commit signing secrets.

## 9. Schedule and cost

From 29 November to 24 December 2026: **25 days by date difference** (26 calendar dates inclusive). Completing all six stages plus a release APK by the deadline is a high-risk schedule; it cannot be represented as guaranteed.

ZERO COST preserved in this batch:
- no paid tools/services;
- no billing or plan changes;
- no Vercel deployment;
- no new Cloudflare resources;
- no PR merge or force push;
- no application `main` modification;
- no recurring 10-minute automation.

No background execution is claimed. CI was queried to terminal state during this active work cycle.

## 10. Next parallel batch — still Stage 1

1. WebSocket: continue server/client contract review and add missing exact-head regression cases for receipt restart, lease takeover and resnapshot boundaries.
2. Backend: close remaining receipt-store correctness gaps using deterministic unit/integration tests; keep production ACK flag OFF.
3. Owner-host readiness: produce a non-secret, read-only preflight checklist and evidence format for Redis TLS/ACL, storage, backup/restore and process supervision.
4. Deployment: verify current route/origin and deployment configuration statically; no deploy until preflight evidence predicts a valid and necessary rollout.
5. Android: prepare exact-head debug artifact only after the next stable integration checkpoint; separately define release signing/device acceptance.
6. Gate 10: map each of the ten remaining criteria to a concrete evidence owner, artifact and pass/fail assertion; do not invent owner evidence.
7. Documentation/CI: preserve exact SHA references and keep all test claims bound to their actual tested commit.

**Acceptance rule:** no gate closure without exact evidence; no Stage 2 implementation before Stage 1 40/40 and explicit owner approval.


## Addendum — final documentation-head CI and repository read-back

After the source/test HEAD `ab92aabc354e6341fbd907203dec4dac025241e9` passed its exact 4/4 workflow set, the acceptance matrix was updated on the feature branch. That documentation-only head `b5a80f5f17a73d5bc4db72b2a9b3b1092901136b` also completed **4/4 workflows terminal SUCCESS**:

- Automated Tests [46212583772](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46212583772) — SUCCESS, **41/41 steps**; frontend 35 files / 343 tests passed; backend 1,509 passed, 1 skipped, 6 warnings; dedicated Redis TLS/ACL integration 1 passed; Redis AOF/TLS/ACL restart persistence passed; SQLite outbox and metrics collector benchmarks completed; backend image build, smoke test and scan completed.
- CodeQL [46212583789](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46212583789) — SUCCESS, JavaScript/TypeScript and Python.
- OCI ARM64 [46212583804](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46212583804) — SUCCESS.
- Full Git History Secret Audit [46212583838](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46212583838) — SUCCESS.

The later acceptance-matrix-only corrections use `[skip ci]` and do not change source/test files. The latest matrix blob SHA is `48a0a2e20eec6fdb3f0ee6c3b822d5412a03d8c1`; read-back confirmed the corrected current-PR wording, source/test SHA, and a single Markdown divider between the current checkpoint and historical checkpoints.

**Latest PR metadata at read-back:** PR #13 current HEAD `2fda2ce5167f3d662a054c2dca07ce839f03c568`; base `4979bd4a69dfd37b4571a125790150931c4154ee`; compare API **206 ahead / 0 behind**; PR remains OPEN and `mergeable=false`. The raw PR endpoint reports `mergeable_state=dirty` and `rebaseable=false`. The reason for this dirty state has not been proven from the available evidence; do not merge or force-push. No CI run is expected for the latest `[skip ci]` documentation-only correction; the unchanged source/test SHA remains covered by the successful exact-head CI above.

The latest acceptance matrix was read back successfully from the application feature branch. The Batch 106 runner report was read back successfully from runner `main`. Application `main` remains unchanged at `e3841681bc69b73619058deaf939df82ae5116a1`. No Vercel deployment, APK build, paid service, new Cloudflare resource, merge, or recurring automation was initiated in this cycle.


---

## Batch 107 — snapshot checkpoint ordering and exact-head verification (29 November 2026)

**Application source/test commit:** `8b9ed0ffc464aafd41c61f09d248d2faefab3452`  
**PR #13:** OPEN, unmerged; head `8b9ed0ffc464aafd41c61f09d248d2faefab3452`; base `4979bd4a69dfd37b4571a125790150931c4154ee`.  
**Exact-head CI:** 4/4 terminal SUCCESS; no active workflow remained in the repository-wide run list at read-back.

### Change delivered

The frontend WebSocket client previously wrote the cursor from an initial snapshot before calling the chart's `onSnapshot` consumer. If the consumer threw while applying that snapshot, the reconnect checkpoint could move past data the chart had not accepted. The ordering is now:

1. Parse and validate snapshot.
2. Build chart candles and sequence guard.
3. Call `onSnapshot`.
4. Only after the callback returns, persist the snapshot cursor.
5. Transition to subscribed state.

A regression test deliberately makes `onSnapshot` throw and asserts that `onCursor` is never called, the error callback is called once, and the connection closes. This complements the prior durable-ACK rule: replay/live ACK cursors still advance only after server durable acknowledgement.

### Exact verification

- Automated Tests [46213416557](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416557) — SUCCESS, 41/41 steps; frontend 35 test files passed; backend 1,509 passed, 1 skipped, 6 warnings; Redis TLS fixture, backend container build/smoke and image scan completed.
- CodeQL [46213416576](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416576) — SUCCESS.
- OCI ARM64 [46213416571](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416571) — SUCCESS.
- Full Git History Secret Audit [46213416600](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416600) — SUCCESS.

Read-back verified the changed source and regression test at the exact commit. Source blob: `a9993608be735d393139aff2a19913ed21c0726a`; test blob: `18e745bd8e6db974111f9eadd2187757080e7d82`.

### Five distinct parallel audit streams

1. **Frontend state correctness:** snapshot acceptance and durable reconnect checkpoint ordering — source change and regression test completed.
2. **Backend ACK/receipt/lease:** reviewed the durable receipt, fencing and Redis lease integration boundary. CI evidence is green; production enablement remains disabled pending owner-host and multi-instance durability proof.
3. **CI and supply-chain:** exact-head Automated Tests, CodeQL, secret-history audit and ARM64 readiness all terminal SUCCESS.
4. **Repository integration:** compared PR #13 with its base. Git reports 207 commits ahead / 16 behind and `status=diverged`; GitHub says `mergeable=false`. This proves branch divergence but does not identify a safe conflict resolution. No merge, rebase or force-push attempted.
5. **Stage/release governance:** rechecked Stage 1 remaining evidence, Android artifact status, Vercel quota discipline and indicator-stage boundary. No indicator development, deployment or APK build was started.

### Acceptance and schedule

Stage 1 remains **30/40 provisional (75%)** and Gate 10 remains **0/10 formally closed**. Remaining evidence criteria: 8 (owner-host secrets), 20 (real Firebase auth/entitlement E2E), 25 (owner-host Redis TLS/ACL/persistence), 30 (fresh-target DB restore), 31 (encrypted off-host backup and key recovery), 34 (persistent volume/restart/disk pressure), 35 (owner-host backend runtime/route), 36 (authenticated HTTPS/WSS with web and Android reconnect), 38 (durable monitoring/retention/alerts/recovery), 39 (zero-cost incident/alert acknowledgement drill). Stage 1 checklist criterion 25 is distinct from separately named project Gate 25.

No Stage 1 score was increased by this Batch 107 source fix or CI. Stage 2 remains unauthorized until Stage 1 is 40/40 and explicitly approved. No Vercel deployment, APK build, paid service, billing change, Cloudflare resource creation, merge, force-push, or recurring 10-minute automation occurred. Target date remains 24 December 2026, 25 days by date difference from this checkpoint; completion of all six stages plus a release APK is still a high-risk schedule target.

**Acceptance rule:** source/test CI success is necessary but not sufficient for production acceptance. Do not enable production ACK or advance the stage gate without the listed external evidence.
