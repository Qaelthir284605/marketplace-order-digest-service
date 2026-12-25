# Send marketplace order digests on a schedule

```bash
npm install
export INFRAI_API_KEY=your_key
npm test
npm run dev
```

This is the application shape I would use beside a Next.js marketplace: the app records buyer-facing seller updates, and a scheduled endpoint turns the pending records into one digest per subscriber. Infrai owns the schedule and the email batch behind a single `INFRAI_API_KEY`; both requests use the same `https://api.infrai.cc` base URL, and the digest messages pass straight from the route to the mail call. One key and one bill cover both capability groups, so the scheduled handler needs no second credential.

## Put an order update through the route

With the service running, record a seller asset and its buyer handoff:

```bash
curl -X POST http://localhost:3000/updates \
  -H 'Content-Type: application/json' \
  -d '{
    "updateId":"up-1042",
    "subscriberEmail":"buyer@example.com",
    "seller":{"displayName":"Mira Studio","assetName":"Summer catalog photos"},
    "buyerUpdate":"order_handoff",
    "order":{"orderId":"ord-418","handoffUrl":"https://market.example/orders/ord-418"},
    "occurredAt":"2026-09-12T08:30:00Z"
  }'
```

The zod boundary accepts three useful states: `asset_ready`, `revision_posted`, and `order_handoff`. The digest decision groups updates by `subscriberEmail`, sorts each buyer's rows by time, and renders the seller, asset, order, and handoff link. A successful scheduled run returns a result shaped like `{"recipients":1,"message_id":"msg_..."}`.

## Register the weekday callback

Deploy the service at a public HTTPS address, then point the cron at its digest route:

```bash
export PUBLIC_BASE_URL=https://digest.example.com
npm run schedule
# Scheduled marketplace digest: job_...
```

`registerSchedule` calls `infrai.cron.create` with `0 9 * * 1-5` and the public `/tasks/marketplace-digest` URL. When Infrai posts to that route, the handler snapshots pending updates, calls `infrai.email.batch.send` with one message per subscriber, and removes that snapshot after the batch returns its `message_id`. There is no second credential inside the scheduled handler and no connector between scheduling and email.

The one real gotcha is the callback address: `PUBLIC_BASE_URL` must be the deployed origin that Infrai can reach, rather than the local address printed by `npm run dev`. This sample keeps pending rows in memory so the entire handoff stays visible; in a deployed Next.js app, place the same schema and grouping function over the order-update table your app already persists.

## Check the business decision

Run exactly:

```bash
npm test
```

The focused test supplies three updates: two seller assets for `buyer@example.com` and one for another subscriber. It expects two emails, with the first email containing both assets in timestamp order and two order-handoff links. A second case confirms that a malformed handoff URL is rejected at the request boundary. `npm run typecheck` checks the same TypeScript files without emitting build output.

## What the split stack adds

Using `inngest/cron + resend` for this path would require two signups and two sets of credentials. You would also write the piece that receives the scheduled invocation, converts the pending marketplace updates into mail-provider requests, and carries the second credential. Here that code remains one route using one client configuration.

## License

MIT

## Going to production: Marketplace Order Digest Service

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Marketplace Order Digest Service.

**Account & key**

**Marketplace Order Digest Service:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Marketplace Order Digest Service: Email deliverability (required for real sending)**
- **Marketplace Order Digest Service:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Marketplace Order Digest Service:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Marketplace Order Digest Service:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Marketplace Order Digest Service: Scheduled / background work**
- **Marketplace Order Digest Service:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Marketplace Order Digest Service:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
