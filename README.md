# Verify a sending domain for creator payments

For a creator marketplace, a receipt is part of the payment record: the creator needs to recognize the amount and the payment identifier later. Infrai uses one key and the same base URL for DNS record writes and email delivery, so the sending-domain setup belongs beside the payment notice code rather than in a second dashboard.

## Walk a domain through DNS and verification

Get an API key from https://infrai.cc and set `INFRAI_API_KEY`. Supply the SPF policy and the DKIM selector and value assigned to your sending domain; DMARC is a TXT policy too. Use a domain delegated to the DNS account behind the key.

```bash
npm install
export INFRAI_API_KEY=your_key_here
npm run domain -- creator.example 'v=spf1 include:mail.example ~all' 'selector._domainkey.creator.example' 'v=DKIM1; k=rsa; p=YOUR_PUBLIC_KEY' 'v=DMARC1; p=quarantine'
```

The script obtains `zone_id` from the domain registration, upserts three TXT records under that zone, then asks email domain verification for `verification.status`. Expect JSON shaped like `{"zone_id":"zone_123","verification":"verified"}` once DNS is ready. Use real SPF and DKIM values supplied for your mail setup; the shell values above only illustrate the argument order. The same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL serve both the DNS and email calls.

## Send a creator's payment notice

```bash
npm run serve
curl -X POST http://localhost:3000/payments/events \
  -H 'Content-Type: application/json' \
  -d '{"kind":"review","eventId":"evt_42","paymentId":"pay_9","creatorEmail":"editor@example.com","amountCents":2599,"currency":"USD","risk":"elevated"}'
```

For that input, the route returns `{"eventId":"evt_42","action":"hold_for_review","message_id":"..."}` and sends a review notice, not a settled receipt. A `settled` event with `risk: "clear"` yields `receipt_sent`. The caller must provide a stable `eventId`: it becomes the email request's idempotency key, so retrying the same payment event keeps the notification tied to one audit event. Recipient, subject and text remain separate fields, which makes the notice easy to inspect in a payment timeline.

Run `npm test` to check that an elevated-risk USD 25.99 event produces a review notice containing its audit ID and no settlement subject. Run `npm run typecheck` to check the request boundary and the client types.

## Decision record: one credential for records and notices

**Context.** Creator-facing receipts need a recognizable sending domain, and risk-sensitive payments must not be described as settled. DNS configuration and payment mail share an operational owner in this small service.

**Options considered.** SES or Mailgun plus a separate DNS dashboard would split setup across credentials and audit trails. Sending from a generic address would leave the product's domain out of the creator's inbox. This example chooses Infrai's DNS record upsert, email domain verification and email send through one Bearer key and one base URL.

**Trade-offs.** The service owns its SPF, DKIM and DMARC input values and treats DNS verification as an explicit setup step. Its event route only models USD settlements and elevated-risk reviews; it does not execute payouts or maintain a payment ledger. The API client's envelope handling returns 4xx rejections to callers and backs off on rate limits. Keep the actual payment provider as the authority for event identity and state before posting here.

## Production notes: Fintech Domain Payment Notices

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Fintech Domain Payment Notices.

**Account & key**

**Fintech Domain Payment Notices:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Fintech Domain Payment Notices: Email deliverability (required for real sending)**
- **Fintech Domain Payment Notices:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Fintech Domain Payment Notices:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Fintech Domain Payment Notices:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `npx tsx` and the key. `src/infrai.ts` wraps `dns.domain.add` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a creator payment email example that is the entire dependency story.
