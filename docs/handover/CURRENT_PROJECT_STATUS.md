# CURRENT PROJECT STATUS (checkpoint) — 2026-12-07

**Project:** Resella / Reseller Bot (`reseller-bot`, working tree `reseller-core`, user's repo folder `/workspaces/Vendora`). Multi-tenant WhatsApp bot for wholesale resellers (ingest vendor posts -> reprice -> post to groups/status -> AI customer care -> orders/stock/reports/broadcast).

## Where we stopped
- **Latest release: Stage 6 complete, package version 0.3.0, `reseller-core-stage6.zip`.** `npm test` runs 119 automated checks, all green, all with fake WhatsApp sockets: 10+18+16+17+15+7+5 (stages 1–5.2 + deploy kit) + 16 (`smoke8`: price bands, order flow, item titles, stock, orders, assistant takes orders) + 15 (`smoke9`: subscribe/STOP, broadcast engine, reports + evening summary, every new dashboard screen).
- Verified only against fake sockets and a fake model. **Nothing in Stage 6 has been seen on a real phone.** Real-world state (🟡 user-reported, Nov 29): pairing works, Render + MongoDB deployment running with one paired customer; no pilot feedback recorded.

## What changed in the final Stage-6 pass (Dec 7)
Audit confirmed the docs matched the code (suites 10/18/16/17/15/7/5 passed; smoke8 failed at KI-01 only). Then:
- KI-01 fixed (test expectation). The never-run orders test passed without changes.
- smoke8 finished (parts D: 12 assistant-order scenarios); smoke9 written; both added to `npm test`.
- **Real bugs found by the new tests/reading and fixed:**
  1. Item titles were the first line of the caption: the assistant said "*Kenwood electric kettle ₦9,600* is ₦9,600", orders stored titles with a price, and the **broadcast digest sent customers the vendor's raw caption incl. the wholesale price**. New `lib/productTitle.ts` (`captionTitle`) strips prices/emoji clutter; used by the order flow, the dashboard and the digest; also the low-stock list.
  2. A subscriber typing "stop" mid-order was unsubscribed but the half-finished order stayed alive (the draft later asked for an address). Opt-out now drops the draft.
  3. A broadcast whose last job was skipped (customer unsubscribed meanwhile) never sent the "finished" notice.
  4. The manual-order and add-subscriber prompts accepted local numbers (0803…), creating a JID WhatsApp can't deliver to; they now require the country code.
  5. Orders created in the same millisecond listed in arbitrary order; the order number now breaks ties.

## Exact next steps
1. User decision (KI-07): keep stepped price bands, or add a monotonic "marginal" mode? Tell the client about the edge quirk.
2. Run the Day-4 pilot checklist (`docs/PILOT.md`) on a real phone; send back logs/screens. Pilot results decide the order of Stages 7–9 (proposals only, see DEVELOPMENT_ROADMAP.md).
3. Open design questions: KI-08 (reserve stock at order vs at payment), KI-09 (auto-send payment details), KI-13 defaults.

## Do NOT assume
- That Stage 6 works on real WhatsApp. That the Docker image builds (never built). That stages 7/8 are approved.

## Quick commands
`npm install` (`.npmrc` legacy-peer-deps; `npm ci --omit=optional` also works) · `npm run build` · `npm test` (all 9 suites) · `node scripts/smokeN.mjs` · `npm run doctor` · `npm run cli -- list`. Tests refuse to run if MONGO_URL/POSTGRES_URL/MYSQL_URL/DB_URL are set.
