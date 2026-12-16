---
title: "mb-2-subs-f-051-specification"
updated: "2026-12-16"
doc-id: "mb-68946670"
---
# mb-2-subs-f-051 — Specification

- **Joining (`stripe` route):** the Join button creates a Stripe Checkout Session in subscription mode with automatic tax, the plan's price, the joining fee as a one-off item, the introductory periods as a trial or coupon, card and, where `direct_debit_allowed`, the Direct Debit method of the client's country. The Terms and Privacy Policy acceptance is recorded (f-026) before Checkout opens.
- **Webhooks:** `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid` and `invoice.payment_failed`, verified by signature, recorded in `webhook_log` and applied once by Stripe event id, as `stripe-reference.md` 3.5 and `stripe-config.md` set out.
- **On `invoice.paid`:** the period's `membership_charges` row is written with Stripe's invoice id and number, the payment is written to `payments` with Stripe's fee, the membership becomes `active` and its period dates follow Stripe's, and a `membership_events` row `joined` or `renewed` is written.
- **On `invoice.payment_failed`:** the membership becomes `past_due`, the member is emailed the card-update link, a task is created for the team (f-021), and a `payment_failed` event is written. Stripe retries the payment. A later `invoice.paid` writes `payment_recovered`.
- **Grace period:** a scheduled task each night pauses every membership `past_due` for longer than the `config` value `membership_grace_days`, pausing its Stripe subscription's collection; access pauses with it.
- **Changes by team members:** upgrade, downgrade, pause, resume and cancel call the Stripe API on the member's subscription; Stripe prorates plan changes; the webhook that follows updates the membership. A pause sets `paused_from` and `paused_until`.
- **Cancellation by the member:** the portal's Cancel button opens the Stripe customer portal session (`POST /v1/billing_portal/sessions`) configured to cancel at the period end after the plan's notice; the membership becomes `cancelling` with `ends_on`, then `ended`. A cancellation can be withdrawn before `ends_on`.
- **`manual` route:** for a member paying by bank transfer or cash, a scheduled task creates each period's Mybizz invoice (f-032) with the client's invoice terms and writes the `membership_charges` row linked to it; a team member records the payment; an unpaid invoice past its terms and the grace period pauses the membership.
- **Numbering:** `MB-{year}-{sequence}`, from the `config` value `membership_sequence`.
- **History:** every change writes a `membership_events` row with its actor; memberships are never deleted (Hard Rule 6).
