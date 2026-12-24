---
title: "mb-2-subs-f-050-scope"
updated: "2026-12-24"
doc-id: "mb-24093fd2"
---
# mb-2-subs-f-050 — Scope

## Purpose

The plans a membership business sells: what each costs, how often it is paid, what it gives the member, and the terms on which it is joined and left. Paying for a plan is f-051's; the access it gives is f-052's.

## Parts

- .1 Plans
- .2 What a plan gives
- .3 Join pages and the pricing page

## Rules

1. A plan has a name, a description, a kind (`membership`, `box` or `retainer`), a price per billing interval (weekly, monthly, quarterly or yearly) excluding tax, an optional joining fee, an optional free or reduced first period, a minimum term and a notice period.
2. A plan is `draft`, `on_sale` or `retired`. Putting it on sale creates its Stripe Product and Price on the client's own account, with the prices of every currency charged. A retired plan takes no new members; its memberships continue until each ends or moves to another plan.
3. A plan gives any of: members-only content (f-052), a number of group-class bookings per period or unlimited bookings, a number of one-to-one sessions per period, and a percentage off the client's discountable products. The product discount applies only when the member is signed in, or on an order a team member builds for the member. A `box` plan's box for each period is made of the client's own products.
4. A price change is scheduled at least 30 days ahead, so every member receives notice 30 to 14 days before it takes effect (f-037); existing members move to the new price only on its date, never without that notice.
5. A plan can be sold to a consumer only where its minimum term and notice allow the exit that consumer's rule set requires (f-037); on saving, the plan shows the zones where it cannot be sold.
6. The Join page states, before the visitor commits: the price with tax as the business displays it, the interval, the joining fee, the first period, the minimum term, the notice, the reminders the member will receive, that cancelling is online at any time, and the member's own cancellation right. Joining needs the Terms and Privacy Policy box and express consent to the automatic renewal, both recorded (f-026).
7. Cancelling is as easy as joining (Subs Hard Rule 5): the Join page and the customer portal say how.
8. Only the Owner and Managers create, change, put on sale and retire plans.

## Limits

- At most 50 plans on sale. No plans shared between businesses. Payment, renewal, pause and cancellation are f-051's; access and check-in are f-052's.

## Depends on

- f-005 dashboard; f-012 usage; f-015 sample data; f-021 events; f-025 customer portal; f-026 acceptances; f-027 public pages; f-031 bookings; f-033 tax codes; f-034 currencies; f-037 consumer rules; f-038 products; f-040 orders; f-051 recurring billing; f-052 member access.
