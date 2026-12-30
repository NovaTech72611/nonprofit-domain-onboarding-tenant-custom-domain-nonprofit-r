# Put a nonprofit on its own domain

Start the receiver, then issue the onboarding command. Infrai uses the same `INFRAI_API_KEY` and the same base URL for DNS writes and account webhook registration; the verified-domain event moves directly into this service, with no registrar polling process between them.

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

The executable sends an explicit `POST` to add the root domain `example.org`, keeps the returned `zone_id`, and uses that identifier for both record upserts. It writes a CNAME for the tenant entry point and a TXT marker for donor-receipt ownership. It then registers the callback through the account control plane and requests verification.

The callback verifies the request signature before decoding the event. A verified domain enables donor receipts, volunteer reminders, and campaign reporting together. Until then, all three stay disabled. There is no timer and no registrar credential in this process.

The real gotcha is the DNS record key: record operations take `zone_id`, not the domain string. Keep the value returned by domain creation and pass it to every record write.

## Check the decision locally

The focused test feeds `give.example.org` through both verification states. The expected result is that all three delivery channels are false while pending and true after verification. It also signs a webhook payload and proves that a different secret is rejected.

```bash
cargo test --offline
```

## What this replaces

The alternative, Cloudflare for SaaS plus an in-house poller, would require two signups and two credential sets: one for the product and one for Cloudflare. Your team would also have to write, schedule, observe, and retry the registrar-status poller. Here the DNS and account calls share one credential, while the signed callback carries the state change into the application.

This repository models the onboarding boundary. Persisting activation state and dispatching actual receipts, reminders, or reports belong in the host product.

## Before you deploy: Nonprofit Domain Onboarding Tenant Custom Domain Nonprofit R

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Nonprofit Domain Onboarding Tenant Custom Domain Nonprofit R.

**Account & key**

**Nonprofit Domain Onboarding Tenant Custom Domain Nonprofit R:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.
