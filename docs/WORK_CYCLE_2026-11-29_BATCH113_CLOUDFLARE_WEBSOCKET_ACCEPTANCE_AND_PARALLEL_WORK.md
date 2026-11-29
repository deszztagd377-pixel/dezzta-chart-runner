# Batch 113 — Cloudflare WebSocket architecture and current acceptance checkpoint

Date: 29 November 2026  
Application repository: `deszztagd377-pixel/dezzta-chart`  
PR: [#13](https://github.com/deszztagd377-pixel/dezzta-chart/pull/13)  
PR branch: `work/batch95-websocket-ack-protocol`  
Latest inspected PR HEAD: `a2d3d3e4eb0873d6f49d1c5ddd4cd61f2627709d`  
Integration base HEAD inspected: `106082a92b1876125ccdf24065b751c000f1de8a`

## Executive decision

Cloudflare remains the selected edge platform for this project. Do not replace it with OCI as an architectural pivot. OCI is not a prerequisite. The present Cloudflare Worker code is an isolated synthetic-only Durable Objects proof, not a production market-data service and not yet wired to the FastAPI/Firebase production identity path. The correct next step is to complete the Cloudflare edge/origin integration and production acceptance without converting synthetic proof code into a live market-data endpoint.

No application runtime code, Cloudflare resources, DNS, routes, secrets, billing, or deployment were changed in this audit. This report is a verified checkpoint, not a claim that production WSS is complete.

## 1. Six parallel workstreams

| Workstream | Verified state | Status |
|---|---|---|
| Frontend WebSocket protocol | Snapshot/cursor, replay, digest, reconnect and ACK behavior have source-level tests | GREEN — code/test evidence only |
| FastAPI identity and authorization | Firebase Admin verification, short-lived purpose-bound ticket and entitlement paths are implemented; tests use injected/fake identity | GREEN — code/test evidence only; real Firebase project E2E remains open |
| Durable ACK and storage | Bounded per-socket ledger, SQLite WAL receipts, Redis lease and fencing behavior have tests | GREEN — code/test evidence only; owner-host persistence/recovery remains open |
| Cloudflare Worker/DO | Synthetic-only Worker, Durable Object SQLite schema, tickets, replay, receipt ACK and lease proof are implemented and exercised in local workerd/Miniflare and DO runtime CI | GREEN — isolated proof only; production integration/deployment remains open |
| Branch/integration | PR #13 is open and GitHub reports it is not mergeable; 219 ahead / 16 behind at the last compare; `backend/app/main.py` has semantic divergence | YELLOW — reconcile before merge |
| Release/device | Existing APK is an older debug artifact; no final release signing or owner-device acceptance | YELLOW |

GREEN above is deliberately scoped to code and automated test evidence. It does not mean production acceptance or Gate 10 closure.

## 2. Cloudflare facts read from the application repository

At inspected PR HEAD:

- `cloudflare/proof/worker.mjs` explicitly describes itself as an isolated synthetic-only proof and says it is not wired into production FastAPI, Firebase, a market-data provider, or UI.
- Worker health/status responses declare `provider: none`, `providerConnected: false`, `liveProviderEnabled: false`, and `synthetic_only_not_market_data`.
- The Worker accepts only canonical `synthetic:` series identities in this proof path. It must not be represented as a production live market-data endpoint.
- The Worker includes ticket issuance/consumption, Durable Object coordination, SQLite-backed event persistence/replay, consumer registration, ACK receipts, fencing/leases, bounded replay, and compaction logic.
- `cloudflare/wrangler.jsonc` names the Worker `dezzta-chart-synthetic-proof`, sets `workers_dev: false`, `preview_urls: false`, and binds `SERIES_COORDINATOR` to `SeriesCoordinatorDO`. It has a SQLite Durable Object migration `v1`. No route, zone, or custom domain is declared in this file.
- `package.json` defines Node proof tests, a pinned local Miniflare/workerd runtime test, and a Cloudflare Durable Objects Vitest test. CI invokes all three proof layers. These are local/runtime CI tests, not proof of a deployed production Worker.

### Cloudflare account inventory observed through the connected account

- Worker script: `dezzta-chart-runner-relay`.
- Durable Object namespaces visible: 0.
- Worker Domains visible: 0.
- Zones visible: 0.
- Cloudflare Tunnel entries visible: 0.
- Runner Worker subdomain status: enabled, previews disabled.

This inventory applies only to the Cloudflare account connected during this session. It does not prove that another Cloudflare account or an external DNS provider has no zone or origin.


### Free-tier capacity guard (official Cloudflare documentation)

Cloudflare's current published free allowances are hard operational ceilings, not a promise of unlimited zero-cost production capacity:

- Workers Free: 100,000 requests/day and 10 ms CPU time per invocation; see [Workers limits](https://developers.cloudflare.com/workers/platform/limits/).
- Durable Objects Free: 100,000 requests/day and 13,000 GB-s/day; WebSocket inbound messages use a 20:1 request-billing ratio. If a Free allowance is exceeded, further operations of that type fail until the daily reset; see [Durable Objects pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/).
- SQLite-backed Durable Objects Free: 5 million rows read/day, 100,000 rows written/day, 5 GB total stored data, and 1 GB maximum storage per object; see [Durable Objects pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/) and [Durable Objects limits](https://developers.cloudflare.com/durable-objects/platform/limits/).
- Cloudflare recommends the WebSocket Hibernation API for idle persistent sockets. Hibernation keeps clients connected while the object is evicted from memory and avoids duration charges while eligible; see [Use WebSockets](https://developers.cloudflare.com/durable-objects/best-practices/websockets/).

Engineering consequence: before any production activation, estimate daily connections, incoming client messages, SQL reads/writes, storage growth and per-object hot-key load. Configure retention/compaction and graceful backpressure. Keep a zero-spend policy; do not rely on automatic overage billing. Because the proof Worker uses the hibernation API (`this.ctx.acceptWebSocket` plus serialized connection attachments), its architecture aligns with Cloudflare's recommended model, but the proof still does not establish production load or production endpoint acceptance.

### Cloudflare deployment decision

Keep Cloudflare as the edge platform. Do not deploy the synthetic proof Worker as though it were production. The production topology needs an owner-controlled hostname/zone and a deliberately configured WSS path to the supported application origin, with TLS, origin restrictions, authentication, reconnect semantics, and explicit routing. If the production origin is the FastAPI service, Cloudflare should proxy the WSS route to that origin; the synthetic Durable Object proof remains a separately labelled test harness unless a reviewed architecture decision explicitly promotes it.

Do not create paid resources, enable a paid plan, alter billing, create speculative DNS records, or deploy to obtain a green CI badge.

## 3. Latest exact-HEAD CI evidence

The following four GitHub Actions runs were queried for PR HEAD `a2d3d3e4eb0873d6f49d1c5ddd4cd61f2627709d` and reached terminal SUCCESS:

- [Automated Tests — run 46215566669](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215566669)
- [CodeQL — run 46215566600](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215566600)
- [OCI ARM64 readiness — run 46215566660](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215566660)
- [Full Git-history Secret Audit — run 46215566675](https://github.com/deszztagd377-pixel/dezzta-chart/actions/runs/46215566675)

The Automated Tests workflow includes:
1. Node syntax and unit tests for the synthetic Cloudflare Worker.
2. Local Miniflare/workerd WebSocket and Durable Object storage test.
3. Cloudflare Durable Object runtime tests for hibernation, alarms and per-series isolation.
4. Frontend unit/build and backend test/Redis TLS fixture paths.

These results apply to the exact SHA above. They do not validate a later rebased/merged SHA, a deployed Worker, the owner's live Firebase project, or a public WSS endpoint.

## 4. Branch integration boundary

Latest inspected values:
- PR HEAD: `a2d3d3e4eb0873d6f49d1c5ddd4cd61f2627709d`.
- Integration base HEAD: `106082a92b1876125ccdf24065b751c000f1de8a`.
- Merge base: `4979bd4a69dfd37b4571a125790150931c4154ee`.
- Compare: 219 commits ahead and 16 behind; GitHub reports the PR is not mergeable.
- `backend/app/main.py` has substantive differences: the PR side contains the durable consumer ACK/receipt/lease integration; the base side has a different status/auth-renewal handler shape. Do not overwrite either side wholesale.

Required integration procedure: classify all 16 base-side commits, review overlapping runtime files, reconcile `main.py` semantically on an isolated branch, run targeted backend/WebSocket tests, then require all exact-head CI workflows to reach terminal SUCCESS before proposing merge. Do not merge, rebase, force-push, or update application `main` blindly.

## 5. WebSocket production acceptance still required

Keep `WEBSOCKET_CONSUMER_ACK_ENABLED=false` until all relevant acceptance evidence is recorded:

1. Real Firebase project E2E for signed token, issuer/audience, revocation, expiry, UID and entitlement.
2. Owner-host Redis TLS/ACL, certificate rotation, restart and recovery.
3. Persistent receipt volume, SQLite WAL integrity, backup/restore and restart proof.
4. Public HTTPS/WSS route through Cloudflare to the supported origin, including TLS and origin policy.
5. Real browser and Android WebView reconnect, process restart, network handover, replay and lease-takeover tests.
6. Load/soak evidence for throughput, p50/p95/p99 ACK latency, queue pressure, SQLite contention, retention and recovery.
7. Operational runbook, rollback procedure, observability and cost ceiling under free-tier limits.

Cloudflare proof success is not a substitute for these acceptance tests.

## 6. Stage gates and release

- Stage 1: 30/40 provisional (75%).
- Remaining owner-evidence criteria: 8, 20, 25, 30, 31, 34, 35, 36, 38, 39.
- Gate 10: 0/10 formally closed at the previous recorded matrix checkpoint; re-evaluate only after WebSocket acceptance evidence is complete.
- Stage 2 remains unauthorized until Stage 1 is 40/40 and the owner explicitly approves.
- Indicator feature development remains out of scope during Stage 1.
- Existing debug APK artifact is from an older source SHA and is not the final release APK.

## 7. Cost and date

Target: 24 December 2026. On 29 November 2026, 25 calendar days remain by date difference.

Zero-cost constraints:
- No paid Cloudflare/Vercel/OCI plan, trial, usage, or billing change.
- No speculative deployment.
- Use existing CI and local workerd/Miniflare tests first.
- Confirm free-tier limits and resource availability before any Cloudflare activation.
- Do not create recurring jobs; the owner's 10-minute automation remains cancelled.

## 8. Next execution sequence

1. Reconcile the 16 base-side commits and `backend/app/main.py` on an isolated branch.
2. Run exact-HEAD frontend, backend, Cloudflare Worker, Durable Object, CodeQL and secret-audit workflows.
3. Complete Cloudflare hostname/zone/origin prerequisites with owner-controlled existing resources only.
4. Complete real Firebase, Redis/SQLite owner-host and public WSS acceptance.
5. Complete browser and Android WebView tests plus bounded load/soak evidence.
6. Close WebSocket acceptance, then Gate 10, then Stage 1 40/40.
7. Wait for explicit Stage 2 authorization; only then progress through Stages 2–6 and final signed APK.

No background execution or unattended CI waiting is claimed. All statuses must be re-queried against the exact source SHA before being promoted.
