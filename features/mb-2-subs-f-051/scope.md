---
title: "mb-2-subs-f-051-scope"
updated: "2026-12-22"
doc-id: "mb-3077ed38"
---
# mb-2-subs-f-051 — Scope

## Purpose

Takes and keeps a member's recurring payments on the client's own Stripe account, by card or by Direct Debit, and keeps each membership's status, history and charges in step with what Stripe does, so access follows payment without anyone doing it by hand.

## Parts

- .1 Joining
- .2 Renewals and failed payments
- .3 Changes, pauses and cancellation
- .4 Manual payers
- .5 Boxes, orders and records
- .6 Membership settings

## Rules

1. A member joins on Stripe Checkout in subscription mode, on the client's own account, with tax by Stripe Tax: the plan's price, the joining fee once, the free or reduced first period, by card or, where the plan allows, by the Direct Debit of the client's country (Bacs in the UK, SEPA in the EU, ACH in the US, pre-authorised debit in Canada).
2. The client chooses, by a switch in its membership settings, when a Direct Debit member's access starts: at once, as soon as the Direct Debit is set up (the default), or only when the first payment clears (decision 37). A card member's access starts when the card is paid. A first Direct Debit payment that fails stops access and runs the failed-payment steps.
3. Stripe charges each renewal at the start of its period, never before (f-037), issues the invoice with the tax, and retries a failed payment. Every charge is recorded once, by Stripe's event id.
4. A failed payment marks the membership overdue, sends the member a link to update the payment method, gives the team a task, and fires its event. A membership still unpaid after the client's grace period is paused with its access.
5. The member cancels online in the customer portal at any time (Subs Hard Rule 5). The membership ends at the end of the period in which the plan's notice runs out, never before the minimum term ends, unless the member exercises a cooling-off right (f-037), which ends it at once with the refund the rule set gives.
6. Team members upgrade, downgrade, pause, resume and cancel memberships; Stripe prorates plan changes. A price change of the plan reaches each member only at the renewal after its date (f-050).
7. A member paying by bank transfer or cash is billed by a Mybizz invoice each period, at the period's start; a team member records the payment.
8. Each paid period of a box plan creates that period's box order, reserving stock at once; a box that cannot be filled raises a task.
9. A membership is never deleted and nothing about it is overwritten: every change is a history row with its actor (Subs Hard Rule 6). Charges are kept 10 years (decision 34).
10. The contact import (f-016) can name each contact's plan and next payment date; each such contact gets a manual membership (rule 7), billed from that date, until the member joins on Stripe.
11. Every membership event and charge shows on the contact's timeline, and membership status is a segment condition (f-016 rule 13).
12. A team member can ask by voice (f-023) about renewals, overdue members and today's classes, within the member's role, and hears renewals and today's classes in the briefing.

## Limits

- Stripe Billing only for automatic payments; no other payment provider. Card and bank details are entered only on Stripe's pages.

## Depends on

- f-003 the onboarding import; f-023 voice; f-004 settings; f-005 summary task; f-016 contacts, import, timeline and segments; f-021 tasks and events; f-025 customer portal; f-026 acceptances; f-028 campaign values; f-032 invoices and refunds; f-033 tax; f-035 reports; f-036 disputes; f-037 consumer rules; f-039 stock; f-040 orders; f-042 shipping; f-050 plans; f-052 access.
