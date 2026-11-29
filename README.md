# DEZZTA CHART Runner

Zero-cost automation and validation scaffold for DEZZTA CHART. It does not provide autonomous background coding.

## Application repository and branch policy

- Application repository: `deszztagd377-pixel/dezzta-chart`.
- Approved integration base: `phase-2/market-data-foundation`.
- Active WebSocket PR: [#13](https://github.com/deszztagd377-pixel/dezzta-chart/pull/13), branch `work/batch95-websocket-ack-protocol`; OPEN and unmerged.
- Latest independently verified source/test SHA: `8b9ed0ffc464aafd41c61f09d248d2faefab3452`.
- Fresh compare of the current branch ref `work/batch95-websocket-ack-protocol` against the live integration base: DIVERGED, 219 ahead / 16 behind; current base SHA `106082a92b1876125ccdf24065b751c000f1de8a`. The compare response did not expose the current head SHA; do not invent one. Do not merge, rebase, force-push, or update application `main` without a reviewed conflict-resolution plan and exact-head CI.
- Never write directly to application `main`.

## Current verified engineering checkpoint — 29 November 2026

- Exact source/test SHA `8b9ed0ffc464aafd41c61f09d248d2faefab3452`: four required GitHub Actions workflows terminal SUCCESS.
- Automated Tests [46213416557](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416557): 41/41 steps; frontend 35 test files passed; backend 1,509 passed, 1 skipped, 6 warnings. Dedicated Redis TLS fixture, backend/container smoke and image scan steps completed.
- CodeQL [46213416576](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416576): SUCCESS.
- OCI ARM64 [46213416571](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416571): SUCCESS.
- Full Git-history Secret Audit [46213416600](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46213416600): SUCCESS.
- Stage 1 remains 30/40 provisional; Gate 10 remains 0/10 formally closed. Remaining owner-evidence criteria: 8, 20, 25, 30, 31, 34, 35, 36, 38, 39. Stage 2 is blocked until Stage 1 is 40/40 and the owner explicitly approves.
- Production WebSocket ACK remains disabled by default. Synthetic/source-level tests do not prove production Firebase identity, shared receipt durability, owner-host Redis recovery, public WSS, browser/Android WebView E2E, or load acceptance.
- Latest detailed review: [Batch 112 — WebSocket acceptance closure audit](docs/WORK_CYCLE_2026-11-29_BATCH112_WEBSOCKET_ACCEPTANCE_CLOSURE_AUDIT.md). Batch 112 supersedes earlier WebSocket acceptance and integration-count snapshots. [Batch 111 — WebSocket route audit](docs/WORK_CYCLE_2026-11-29_BATCH111_WEBSOCKET_ROUTE_AUDIT_AND_INTEGRATION_RECONCILIATION.md) remains as historical evidence.

## WebSocket acceptance boundary

- Frontend snapshot cursor is persisted only after the chart snapshot callback succeeds.
- In ACK mode, replay/live reconnect cursor advancement waits for the server's durable ACK response.
- Backend ACK ledger is connection-scoped and bounded; it resolves ACKs only against events sent on that socket.
- Durable receipts use file-backed SQLite WAL, serialized writes and monotonic fencing counters.
- Redis lease uses a hashed key, atomic NX/PX acquisition and token-checked ownership/renew/release.
- Production ACK must remain OFF until Firebase signed-ticket/entitlement E2E, supported shared receipt topology, owner-host Redis TLS/ACL and recovery, public HTTPS/WSS, browser/Android reconnect/restart/lease-takeover E2E, and throughput/contention/retention evidence are accepted.

## Workflow inventory and safe use

- `.github/workflows/preflight.yml`: manual, read-only preflight. It checks out the integration base; it does not install dependencies, run tests, edit files, push commits, or validate PR #13.
- `.github/workflows/batch89-runtime-gate.yml`: heavyweight manual validation for an older batch. Do not dispatch it for current PR #13 without an updated source/branch contract and explicit approval.
- `.github/workflows/ai-coding-runner.yml`: legacy gated scaffold. It references Batch 91 acceptance and the integration-base Project Brain SHA; it does not currently generate or apply code.
- `.github/workflows/ai-project-audit.yml` and `ai-agent-smoke-test.yml`: manual Cloudflare Workers AI calls. They require credentials and consume service quota; do not assume they are zero-cost or trigger them without separately verified free allowance and approval.

## Automation cancellation — owner instruction

**The recurring 10-minute automation is cancelled.** Do not create, enable, or replace any cron-job.org schedule, Cloudflare Cron Trigger, GitHub schedule, or recurring relay dispatch. Do not route the relay to Preflight, Batch 89, or AI coding. The existing relay configuration must remain untouched/inert unless the owner separately instructs otherwise. External cron-job.org account state is not accessible from this repository, so do not claim it was verified.

## Android APK status

- Existing artifact [15269955401](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46160839595/artifacts/15269955401) came from older source SHA `e7e9c9c93c7a9c61d580a326c2f5127535a7b21f`.
- It is a debug APK, package `com.dezzta.chart`, SHA-256 `a7fa473fb2b6d40b6939fc08f7711b0054d5806f69a94d0fa6e2ec3654ad2893`, and expires 5 December 2026.
- It is not a final release-signed or owner-device-accepted APK. A final release requires a separately approved signing process and device/WebView E2E.
- Delivery target: 24 December 2026. On 29 November, 25 days remain by date difference.

## Cost, deployment and secrets

- ZERO COST: no paid plans, trials, model APIs, paid services, infrastructure, or billing changes.
- Do not deploy to Vercel merely to obtain a green status; use exact-source CI unless deployment is an approved acceptance requirement.
- Do not create Cloudflare resources or change billing to test the application.
- Keep secrets in approved GitHub Actions or Cloudflare secret storage; never commit or paste values into chat.
- Do not read, print, rotate, delete, or repurpose relay secrets as part of ordinary project work.
- Do not claim workflows are running or successful without querying the exact commit and terminal status.
- Do not claim unattended waiting, autonomous background coding, or scheduled execution.
