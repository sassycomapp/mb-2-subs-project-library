---
title: "mb-2-subs-f-050-specification"
updated: "2026-12-24"
doc-id: "mb-20f41f69"
---
# mb-2-subs-f-050 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Plans (f-050.1)

1. Plans (Owner, Manager) lists `membership_plans` by status and `sort_order`. `save_plan(plan)` validates the fields of the schema; on every save it calls f-037 `consumer_terms` for a consumer of each zone (`GB`, `EU`, `US`, `CA`) and stores in `zones_not_allowed` the zones where the minimum term or notice would give `plan_not_allowed`, shown on the plan.
2. `put_on_sale(plan)` creates the Stripe Product and the Price (`stripe-reference` 3.5 step 1): the plan's interval, `tax_behavior` and `tax_code` (f-033), and `currency_options` for each currency charged, from f-034 `storefront_prices` (`item_type` `plan`). It stores `stripe_product_id` and `stripe_price_id` and sets `on_sale`. At most 50 plans on sale (`limit_reached`).
3. Editing an on-sale plan: name, description, what it gives and `sort_order` change at once; the price, interval, joining fee, first period, minimum term and notice can change only through step 4 or as a new plan.
4. `change_plan_price(plan, new_price, effective_at)` calls f-037 `schedule_price_change(plan, new_price, effective_at)` (refused `notice_too_short` under 30 days), creates the new Stripe Price with its `currency_options`, and stores it in `scheduled_stripe_price_id`, `scheduled_price` and `scheduled_price_at`. f-037's `send_subscription_notices` sends each member's notice; on `scheduled_price_at`, f-051 moves each membership to the new Price at its next renewal and the plan's current price becomes the new one. New members join at the new price from that date.
5. `retire_plan(plan)` sets `retired`: the Join page shows "No longer available", and the Stripe Price is archived for new subscriptions; existing subscriptions continue.
6. `box_contents` (Box contents screen of a `box` plan) holds the variants and quantities of each period's box; a period with no contents set raises a task for the Owner 7 days before it starts (f-021 `create_task`, `source` `system`).

### 1.2 What a plan gives (f-050.2)

1. Members-only content: f-052 `member_content.plan_ids` names the plans; the plan screen lists the content it opens.
2. Bookings: f-050 registers `register_booking_price_rule("membership", "f-050", fn)` (f-031 1.10). `fn(contact, service, places, start_datetime)` finds the contact's membership in `active` or `cancelling` on a plan that covers the service (`booking_service_ids`, or every service when empty); the allowance is `booking_allowance` for group services (`is_group`) and `one_to_one_allowance` for one-to-one services; the used count is the contact's bookings of that kind in the current period (`memberships.current_period_start` to `current_period_end`) with `payment_option` `membership` that are not cancelled. It returns `membership` with the remaining allowance when at least `places` remain (always with an empty allowance, meaning unlimited), otherwise nothing.
3. A booking cancelled within the service's window (f-031) returns to the allowance because it is no longer counted.
4. Products: f-050 registers `member_discount_percent(contact)` with f-040 `register_line_discount`; it returns the `product_discount_percent` of the contact's `active` or `cancelling` membership (the highest when there are several), or 0, and f-040 `add_line` applies it to discountable variants (f-038), online only for a signed-in member and on a team member's order for the order's contact.

### 1.3 Join pages and the pricing page (f-050.3)

1. f-050 registers `/join/{slug}` and the pricing page `/pricing` with f-027 `register_public_page`. The pricing page lists every on-sale plan in `sort_order`, comparing price, interval and what each gives; a retired or draft plan is not listed.
2. The Join page shows the key pre-contract information of rule 6, worded from the plan's values and from f-037 `consumer_terms(contact or visitor's country, "subscription", plan)`: the price with tax as f-034 displays it in the visitor's currency, the reminder windows (f-037 1.2), the cancellation route, and the cooling-off right where the member's set has one.
3. The Join form shows f-026 `acceptance_box()` and a second, unticked box: "I agree that this membership renews automatically at {price} every {interval} until I cancel, and I can cancel online at any time." The Join button reads f-037's `join_and_pay` (f-037 specification 1.2 step 9) and calls f-051 to open Checkout; f-051's joining function calls `record_acceptance` for both boxes in the same transaction as the pending membership (f-026 1.4, f-037 1.2 practice 6). A plan with the visitor's zone in `zones_not_allowed` shows "This plan is not available in your country" and no Join button.
4. Each plan's image comes from f-029's media library through f-029 `register_image_place`.

### 1.4 Registrations

1. `register_usage("active_members", fn)` (f-012): memberships in `active`, `paused` or `cancelling`, no sample row.
2. `register_event("membership_joined", …)` and `register_event("membership_ended", …)` (f-021), with the fields `plan_id` and `kind`; f-051 fires them through `fire_event` when a membership first becomes `active` and when it becomes `ended`, with occurrence `{membership_id}:{date}`.
3. `register_portal_section("my_membership", …)` and `register_portal_section("membership_card", …)` (f-025): My Membership shows the plan, status, next payment date and amount, the allowance used and left, and the f-051 actions; Membership Card shows f-052's card. My Dashboard's summary is the plan, status and next payment.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `list_plans` | Team members | Filters | Plans | — |
| `save_plan` | Owner, Manager | Plan | Plan with `zones_not_allowed` | `invalid_field` |
| `put_on_sale` | Owner, Manager | Plan | Plan | `limit_reached`, `stripe_error` |
| `change_plan_price` | Owner, Manager | Plan, price, date | Plan | `notice_too_short`, `stripe_error` |
| `retire_plan` | Owner, Manager | Plan | Plan | — |
| `save_box_contents` | Owner, Manager | Plan, period, lines | Lines | `not_a_box_plan` |
| `get_join_page`, `get_pricing_page` | Public | Slug, country | Page data | `not_found` |

Server-only: `member_discount_percent`, the booking price rule function, the registrations of 1.4.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `membership_plans` | Pricing and Join pages, f-051, f-052, f-031 rule, f-040 discount | Plan screens |
| `box_contents` | f-051 box orders, f-042 | Box contents screen |
| `storefront_prices` (f-034) | `put_on_sale`, `change_plan_price`, Join page | f-034 |

## 4. Integrations

| Service | Use | When it fails |
|---|---|---|
| Stripe (client's restricted key, f-002) | Products, Prices with `currency_options`, archive | `stripe_error`; the plan stays as it was |

## 5. Security

- Plan changes are the Owner's and Managers'; every change is audited (f-001).
- Prices shown publicly are read from the plan and f-034, never from the browser.

## 6. Text and languages

Plan names and descriptions in the business language; the Join page's fixed texts, the renewal consent and the pre-contract information in the business language (f-006).
