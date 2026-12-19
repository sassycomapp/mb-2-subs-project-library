---
title: "mb-2-subs-f-050-schema"
updated: "2026-12-19"
doc-id: "mb-e11f62d8"
---
# mb-2-subs-f-050 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `membership_plans`
The plans the client sells (f-050).

| Column | Type | Notes |
|---|---|---|
| `plan_id` | string | Unique id |
| `name` | string | |
| `slug` | string | Unique; public address `/join/{slug}` |
| `description` | string | |
| `kind` | string | `membership` / `box` / `retainer` |
| `price` | number | Per billing interval, in the system currency, excluding tax; other currencies through f-034 `storefront_prices` (`item_type` `plan`) |
| `billing_interval` | string | `week` / `month` / `quarter` / `year` |
| `joining_fee` | number | Charged once at joining; `0` = none |
| `intro_price` | number | Reduced price of the first periods; empty = none; `0` = free |
| `intro_periods` | number | Number of periods at `intro_price` |
| `minimum_term_periods` | number | `0` = none |
| `notice_days` | number | Notice before a cancellation takes effect; never longer than the member's country's rule set allows (f-037) |
| `booking_allowance` | number | Group-class bookings per period (f-031 `is_group`); empty = unlimited; `0` = none |
| `booking_service_ids` | simpleObject | Services the allowances cover; empty = every service |
| `one_to_one_allowance` | number | One-to-one sessions per period; `0` = none |
| `product_discount_percent` | number | Discount on selling-module products for members |
| `direct_debit_allowed` | bool | Members may pay by Direct Debit |
| `tax_code` | string | Stripe tax code |
| `stripe_product_id` | string | |
| `stripe_price_id` | string | The current Stripe price, with `currency_options`; a price change creates a new Stripe price |
| `scheduled_price` | number | The price from `scheduled_price_at` (f-037 `schedule_price_change`) |
| `scheduled_price_at` | datetime | At least 30 days after scheduling |
| `scheduled_stripe_price_id` | string | |
| `zones_not_allowed` | simpleObject | Rule-set zones where the plan cannot be sold to a consumer (f-037), set on save |
| `image_file_id` | link → files | From the media library (f-029) |
| `status` | string | `draft` / `on_sale` / `retired` |
| `sort_order` | number | On the pricing page |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `memberships`
One member on one plan (f-051). Never deleted; the status changes.

| Column | Type | Notes |
|---|---|---|
| `membership_number` | string | `MB-{year}-{sequence}` |
| `contact_id` | link → contacts | The member |
| `plan_id` | link → membership_plans | |
| `status` | string | `pending` / `active` / `past_due` / `paused` / `cancelling` (notice running) / `ended` |
| `payment_route` | string | `stripe` (card or Direct Debit by Stripe Billing) / `manual` (bank transfer or cash against Mybizz invoices) |
| `stripe_customer_id` | string | |
| `stripe_subscription_id` | string | |
| `currency` | string | The currency the member pays in |
| `current_period_start` | date | |
| `current_period_end` | date | |
| `started_at` | datetime | |
| `minimum_term_ends_on` | date | |
| `cancel_requested_at` | datetime | |
| `ends_on` | date | When the notice runs out; empty while active |
| `paused_from` | date | |
| `paused_until` | date | Empty = until resumed |
| `card_token` | string | Random token behind the membership card's QR code |
| `delivery_address` | simpleObject | `box` plans: where each box is sent |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `metadata` | simpleObject | Client-level attributes (common aspect 4) |

## `membership_events`
The history of every membership (f-051). Append-only.

| Column | Type | Notes |
|---|---|---|
| `membership_id` | link → memberships | |
| `event` | string | `joined` / `renewed` / `payment_failed` / `payment_recovered` / `paused` / `resumed` / `plan_changed` / `cancel_requested` / `cancel_withdrawn` / `ended` |
| `detail` | simpleObject | For example the old and new plan |
| `actor` | string | `user` / `member` / `system` / `stripe` |
| `actor_user_id` | link → users | When `actor` is `user` |
| `stripe_event_id` | string | When the event came from Stripe; duplicates ignored |
| `created_at` | datetime | |

## `membership_summary`
Membership figures per day, by the business's time zone, written through f-005's summary task (`shared-f-005` scope rule 3); shown by the cards `members`, `recurring_revenue` and `member_payments` and the alert `failed_member_payments` of its specification 1.2 and 1.3.

| Column | Type | Notes |
|---|---|---|
| `date` | date | Unique |
| `active_members` | number | |
| `new_members` | number | |
| `paused_members` | number | |
| `ended_members` | number | |
| `overdue_members` | number | (f-051) |
| `failed_payments` | number | Membership payments failed (f-051) |
| `recovered_payments` | number | Membership payments recovered (f-051) |
| `recurring_revenue` | number | Active memberships' prices as a monthly amount, in cents of the system currency |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

## `box_contents`
What each period's box holds (f-050, f-042). One row per plan, period and variant.

| Column | Type | Notes |
|---|---|---|
| `plan_id` | link → membership_plans | A `box` plan |
| `period_start` | date | |
| `variant_id` | link → product_variants | |
| `quantity` | number | |
| `created_at` | datetime | |
| `updated_at` | datetime | |
