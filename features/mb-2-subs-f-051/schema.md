---
title: "mb-2-subs-f-051-schema"
updated: "2026-12-24"
doc-id: "mb-6cd203a8"
---
# mb-2-subs-f-051 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `memberships`
One member on one plan. Never deleted; the status changes.

| Column | Type | Notes |
|---|---|---|
| `membership_number` | string | `MB-{year}-{sequence}` |
| `contact_id` | link → contacts | The member |
| `plan_id` | link → membership_plans | |
| `status` | string | `pending` / `active` / `past_due` / `paused` / `cancelling` (notice running) / `ended` |
| `first_payment_clearing` | bool | Direct Debit joined with access at once while the first payment clears (`membership_dd_access` `at_once`) |
| `pause_reason` | string | `non_payment` / `requested` |
| `payment_route` | string | `stripe` (card or Direct Debit by Stripe Billing) / `manual` (bank transfer or cash against invoices the client issues to the member) |
| `stripe_customer_id` | string | |
| `stripe_subscription_id` | string | |
| `currency` | string | The currency the member pays in |
| `current_period_start` | date | |
| `current_period_end` | date | |
| `paid_up_to` | date | From an upload of existing members: no invoice for a period starting on or before it; empty otherwise |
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
The history of every membership. Append-only.

| Column | Type | Notes |
|---|---|---|
| `membership_id` | link → memberships | |
| `event` | string | `joined` / `renewed` / `payment_failed` / `payment_recovered` / `paused` / `resumed` / `plan_changed` / `price_changed` / `cancel_requested` / `cancel_withdrawn` / `cooling_off_cancelled` / `ended` / `dispute_closed` |
| `detail` | simpleObject | For example the old and new plan, or the dispute outcome |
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
| `overdue_members` | number | |
| `failed_payments` | number | Membership payments failed |
| `recovered_payments` | number | Membership payments recovered |
| `recurring_revenue` | number | Active memberships' prices as a monthly amount, in cents of the system currency |
| `created_at` | datetime | |
| `updated_at` | datetime | When the row was last changed |

## `membership_charges`
Each period's charge, linking the membership to the common financial records.

| Column | Type | Notes |
|---|---|---|
| `membership_id` | link → memberships | |
| `period_start` | date | |
| `period_end` | date | |
| `stripe_invoice_id` | string | `stripe` route: the invoice Stripe Billing issued |
| `stripe_invoice_number` | string | The number the books record |
| `invoice_id` | link → invoice | `manual` route: the client's invoice to the member for the period (f-032) |
| `payment_ids` | links → payments | |
| `order_id` | link → sales_orders | `box` plans: the period's box order |
| `status` | string | `open` / `paid` / `failed` / `void` |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## Settings

Keys this feature keeps in f-004's `config` table:

| Key | Category | Value |
|---|---|---|
| `membership_sequence` | sequence | The last `MB-{year}-{sequence}` number |
| `membership_grace_days` | features | number, 0 to 60, default 14 |
| `membership_pause_last_run` | platform | Local date `pause_overdue_memberships` last acted |
| `membership_billing_last_run` | platform | Local date `bill_manual_memberships` last acted |
| `membership_prices_last_run` | platform | Local date `apply_scheduled_prices` last acted |
| `membership_dd_access` | features | `at_once` (default) / `on_clearing`: when a Direct Debit member's access starts (decision 37) |
