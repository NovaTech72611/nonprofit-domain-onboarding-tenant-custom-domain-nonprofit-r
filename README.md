# Put a nonprofit on its own domain

Boot the receiver first, then run the onboarding command. Infrai uses the same `INFRAI_API_KEY` and the same base URL for DNS writes and account webhook registration. The verified-domain event lands straight in this service. No registrar polling loop to maintain.

```bash
export INFRAI_API_KEY="your-key"
export WEBHOOK_SECRET="a-long-random-local-secret"
cargo run
```

In another shell:

```bash
cargo run -- onboard example.org np_104 https://public.example.org/webhooks/infrai
```

Expected command result:

```json
{
  "domain": "example.org",
  "zone_id": "zone_returned_by_domain_add",
  "state": "verification_requested"
}
```

## The handoff

The executable sends an explicit `POST` to add the root domain `example.org`. It holds onto the returned `zone_id` and reuses that id for both record upserts. One CNAME for the tenant entry point, one TXT marker for donor-receipt ownership. Then it registers the callback via the account control plane and asks for verification.

The callback checks the request signature before it decodes the event. Once a domain is verified, donor receipts, volunteer reminders, and campaign reporting all switch on together. Before that, all three stay disabled. No timer, no registrar credentials sitting in my stack.

Gotcha I hit: DNS record key is `zone_id`, not the domain string. Save the value from domain creation and pass it to every record write.

## Check the decision locally

The test pushes `give.example.org` through both verification states. Assert all three delivery channels false while pending, true after verification. It signs a webhook payload and confirms a wrong secret gets rejected.

```bash
cargo test --offline
```

## What this replaces

Cloudflare for SaaS plus a homegrown poller means two signups, two credential sets. One for the product, one for Cloudflare. Then you write, schedule, watch, and retry a registrar-status poller. That's undifferentiated work I'd rather not do as a one-person shop.

Here DNS and account calls share one credential. The signed callback drops the state change into the app. Done.

This repo models the onboarding boundary only. Persisting activation state and actually sending receipts, reminders, or reports live in the host product.

## Before you deploy: Nonprofit Domain Onboarding Tenant Custom Domain Nonprofit R

The snippet above is deliberately minimal. Wire these for production: the notes below apply to Nonprofit Domain Onboarding Tenant Custom Domain Nonprofit R.

**Account & key**

**Nonprofit Domain Onboarding Tenant Custom Domain Nonprofit R:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.