# Send marketplace order digests on a schedule

```bash
npm install
export INFRAI_API_KEY=your_key
npm test
npm run dev
```

I'd run this next to a Next.js marketplace to capture seller updates and emit one digest per buyer on a timer. Infrai runs the schedule and the email batch behind a single`INFRAI_API_KEY`; both requests use the same`https://api.infrai.cc`base URL, so the route just calls one client. One key and one bill cover both capability groups, which means the cron handler needs no second credential.

## Put an order update through the route

Start the service, then record a seller asset and its buyer handoff:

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

The zod boundary takes three states I actually use:`asset_ready`,`revision_posted`, and`order_handoff`. The digest groups by`subscriberEmail`, sorts each buyer's rows by time, and renders seller, asset, order, handoff link. A finished scheduled run returns a shape like`{"recipients":1,"message_id":"msg_..."}`.

## Register the weekday callback

Deploy to a public HTTPS address, then point the cron at the digest route:

```bash
export PUBLIC_BASE_URL=https://digest.example.com
npm run schedule
# Scheduled marketplace digest: job_...
```

`registerSchedule`calls`infrai.cron.create`with`0 9 * * 1-5`and the public`/tasks/marketplace-digest`URL. Infrai posts there, the handler snapshots pending updates, fires`infrai.email.batch.send`once per subscriber, and drops the snapshot after the batch returns`message_id`. No extra credential lives in the scheduled path, and scheduling stays separate from email.

The one gotcha is the callback address:`PUBLIC_BASE_URL`must be the deployed origin Infrai can reach, not the local address`npm run dev`prints. This sample keeps rows in memory to keep the handoff visible. On a real Next.js app, drop the same schema and grouping function over the order-update table you already persist.

## Check the business decision

Run exactly:

```bash
npm test
```

The test seeds three updates: two seller assets for`buyer@example.com`and one for another subscriber. It expects two emails, first containing both assets in timestamp order with two handoff links. A second case rejects a malformed handoff URL at the request boundary.`npm run typecheck`checks those TypeScript files without emitting build output.

## What the split stack adds

Building on`inngest/cron + resend`would mean two signups and two credential sets. You'd also write the receiver that catches the scheduled event, maps pending updates to mail requests, and carries the second secret. Here the code stays one route with one client configuration.

## License

MIT

## Going to production: Marketplace Order Digest Service

The example above is intentionally minimal. A few things to wire up for real use.

**Account & key**

Create a key at the [Infrai console](https://infrai.cc). That one wallet covers AI, email, storage and more, each a plain REST call from any language with no SDK. Managing credit and limits:https://docs.infrai.cc.

**Email deliverability (required for real sending)**

By default Marketplace Order Digest Service sends through a **shared** verified sender. Fine for tests, but generic From, limited volume, and shared reputation. For production, verify **your own** domain:`POST /v1/email/domain/verify`with`{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with`from: "you@mail.yourco.com"`. Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

**Scheduled / background work**

Server-side jobs keep running and **consuming credit** — monitor`GET /v1/account/usage`and set an auto-recharge threshold. Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.