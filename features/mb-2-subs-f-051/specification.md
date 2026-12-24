---
title: "mb-2-subs-f-051-specification"
updated: "2026-12-24"
doc-id: "mb-68946670"
---
# mb-2-subs-f-051 — Specification

Rule numbers are those of `scope.md`. Stripe calls and events follow [[[default:docs-platform/stripe-reference]]](C:/dev/project-library-global/docs-platform/stripe-reference.md) 3.5 and [[[default:docs-platform/stripe-config]]](C:/dev/project-library-global/docs-platform/stripe-config.md) 3.3 and 4.1.

## 1. Behaviour

### 1.1 Joining (f-051.1)

1. Join on a plan's page (f-050) calls `start_membership_checkout(plan, details, acceptances, utm)`. In one transaction it:
   - checks the plan is `on_sale` and f-037 `consumer_terms(contact, "subscription", plan)` allows it (`plan_not_allowed`);
   - finds or creates the contact (f-016 `find_or_create_contact`, `source` `membership`, with the `utm_*` values the page carried, f-028 1.3 step 1);
   - creates a `pending` membership with `membership_number` from `config.membership_sequence` (`MB-{year}-{sequence}`);
   - records both f-050 acceptances, the Terms and Privacy box and the renewal consent, with f-026 `record_acceptance` (refused `acceptance_needed` without them).
2. It then creates the Checkout Session in `subscription` mode: automatic tax; the plan's Price (with its `currency_options`) in the member's currency (f-034 `customer_currency`); the joining fee as a one-time line; `trial_end` for a free first period; the payment methods card and, where `direct_debit_allowed`, `bacs_debit`, `sepa_debit`, `us_bank_account` or `acss_debit` for the client's country; `metadata.membership_id` and `metadata.browser_language`.
3. A reduced first period is applied after Checkout by a Subscription Schedule created from the subscription: the reduced Price for `intro_periods` iterations, then the plan's Price.
4. `checkout.session.completed`:
   - card, `payment_status` `paid`: the membership becomes `active`;
   - Direct Debit, payment still clearing: with `config.membership_dd_access` `at_once` (default) the membership becomes `active` with `first_payment_clearing` true; with `on_clearing` it stays `pending`, and the member is told access starts when the payment clears;
   - in every case `stripe_customer_id`, `stripe_subscription_id`, the period dates and `minimum_term_ends_on` are stored, a `joined` event row written, and a member with no Customer account is given one with f-001 `create_customer_account(contact_id, browser_language)`, which emails the link to set a password for the customer portal (f-025).
5. `checkout.session.async_payment_succeeded` clears `first_payment_clearing` or makes a `pending` membership `active`. `checkout.session.async_payment_failed` makes the membership `past_due` and runs 1.2 step 3.
6. The first time a membership becomes `active`, `membership_joined` is fired (f-021 `fire_event`, occurrence `{membership_id}:{date}`).

### 1.2 Renewals and failed payments (f-051.2)

1. `invoice.paid` (applied once by Stripe event id, `webhook_log`): writes or completes the period's `membership_charges` row with Stripe's invoice id and number; writes the payment to `payments` with Stripe's fee (f-032); sets the period dates from Stripe; writes `renewed` (or `payment_recovered` after a failure, firing `membership_recovered`); sets `active` from `past_due` or `paused` for non-payment.
2. Renewals are charged by Stripe at the period's start; f-037 `send_subscription_notices` reads `current_period_end` for its reminder windows.
3. `invoice.payment_failed`: the membership becomes `past_due`; the member is emailed the payment-method update link (a Stripe customer portal session, 1.3 step 5); `create_task("Membership payment failed: {member}", front_desk_assignee or the first Owner, now + 1 day, contact, None, detail, "system")` (f-021); `payment_failed` is written and `membership_payment_failed` fired. Stripe retries on the client's retry settings.
4. `invoice.payment_action_required` (card authentication): the member is emailed the link to complete the payment.
5. The task `pause_overdue_memberships` (hourly in UTC, acting once per local date in `business_profile.timezone` at local 02:00 or later, `config.membership_pause_last_run`) pauses every membership `past_due` for longer than `config.membership_grace_days` (default 14): it sets the Stripe subscription's `pause_collection` (`behavior` `void`), the status `paused` with reason `non_payment`, writes `paused` and fires `membership_paused`. Access pauses with it (f-052).

### 1.3 Changes, pauses and cancellation (f-051.3)

1. Team members (Owner, Manager, Admin) change a membership through `change_plan(membership, plan)` (Stripe subscription item update, prorated), `pause_membership(membership, until)` (`pause_collection`, with `paused_from` and `paused_until`), `resume_membership` and `cancel_membership(membership, when)`; each writes its event row with the user, and the webhook that follows updates the period and status.
2. A plan price change: the task `apply_scheduled_prices` (hourly in UTC, acting once per local date in `business_profile.timezone` at local 02:00 or later, `config.membership_prices_last_run`) updates, on and after the local date of the plan's `scheduled_price_at`, each subscription still on the old Price to `scheduled_stripe_price_id` with no proration, so the new price applies from the next renewal (f-050 1.1 step 4).
3. Member cancellation: My Membership's Cancel button calls `request_cancellation(membership)`. `ends_on` is the end of the billing period in which today plus `notice_days` falls, and not before `minimum_term_ends_on`; the Stripe subscription gets `cancel_at` at that moment; the membership becomes `cancelling`; `cancel_requested` is written, `membership_cancel_requested` fired, and the member emailed the end date. `withdraw_cancellation` before `ends_on` removes `cancel_at` and writes `cancel_withdrawn`.
4. Cooling-off: f-051 registers `register_withdrawal_handler("membership", fn)` (f-037). Within a cooling-off period the member's cancellation ends the membership at once and refunds in full, or in proportion to the service used, through f-032 `refund_payment`.
5. My Membership's Payment method button opens a Stripe customer portal session whose configuration allows payment method updates and invoice history only; cancellation and plan changes are made in Mybizz's portal, so the notice and minimum term are kept.
6. `customer.subscription.deleted` sets `ended`, writes `ended` and fires `membership_ended`. A membership is never deleted.

### 1.4 Manual payers (f-051.4)

1. A team member creates a membership with `payment_route` `manual` (Owner, Manager, Admin), recording the acceptances the member gave.
2. The task `bill_manual_memberships` (hourly in UTC, acting once per local date in `business_profile.timezone` at local 02:00 or later, `config.membership_billing_last_run`) creates each period's invoice from the client to the member (f-032 `issue_invoice`) on the period's start date, never before, and its `membership_charges` row; the payment is recorded by f-032 `record_manual_payment`.
3. An invoice unpaid past its terms plus `membership_grace_days` pauses the membership as 1.2 step 5, without Stripe.
4. Uploading existing members: `import_members(file, mapping, marketing_consent, terms_confirmed)` is refused `confirmation_needed` unless the team member has ticked that these members already agreed to the client's terms and to renewal; the confirmation, with the user and time, goes to the activity log (f-001). It runs as f-016 `import_contacts` does (specification 1.5), with the mapping also naming each row's plan, an optional "paid up to" date and, for a `box` plan, the delivery address. Each row whose plan name matches a plan that is `on_sale` or `retired` gets an `active` membership with `payment_route` `manual`, its period starting on the day of the upload, and a `joined` event row. With a "paid up to" date of that day or later, `paid_up_to` and `current_period_end` take it, and `bill_manual_memberships` raises no invoice for a period starting on or before it. For a `box` plan the same task calls `create_box_order` (1.5 step 1) for each prepaid period still to start: the start dates are counted back from the day after `paid_up_to` in the plan's intervals, and those on or after the day of the upload each get a box. Otherwise the first invoice is raised on the day of the upload. A row is refused, with the reason, for an unknown plan, a `box` plan with no address, or a contact already holding a live membership on that plan. The upload screen shows this notice at every upload, above the confirmation, in the reader's language (all five languages): "For box plans: boxes for time already paid follow the billing dates. Example, for a monthly plan: a customer uploaded on 10 January and paid up to 31 March gets boxes on 1 February and 1 March. The January box is taken as already sent." An upload records no f-026 acceptance for a member and does not fire `membership_joined`.

### 1.5 Boxes, orders and records (f-051.5)

1. On each paid period of a `box` plan, `create_box_order(membership, period)` places an f-040 order holding the period's `box_contents` (f-050) at no extra charge, the box being paid within the membership charge, with the member's `delivery_address` and `delivery_method` `shipping`. f-039 `reserve` with `for_record` `order:{id}` runs at once; a line that cannot be reserved raises a task for the Owner (f-021). Shipping is in the plan's price or a `shipping` order line (f-042); the label is bought through f-042.
2. f-051 calls f-040 `register_order_item("membership", find_fn, on_placed, on_cancelled)`: an order holding a membership is paid by one Checkout Session in `subscription` mode with the order's other lines as one-time prices on the first invoice; f-051 handles that invoice's payment, which is the order's Paid Invoice (Stripe's), and calls f-040 `place_order`; `on_cancelled` cancels the subscription and, on a consumer's withdrawal, refunds the line as in 1.3 step 4.
3. f-051 calls f-035 `register_sales_documents("membership_charges", fn)`, so every charge enters the reports and exports under Stripe's invoice number.
4. f-051 calls f-036 `register_dispute_evidence("membership", fn, on_closed)`: the plan, start date, acceptances (with the renewal consent), charges, the notices sent (f-037 `consumer_rights`), cancellation terms and f-052 check-ins; `on_closed` writes the outcome as a `membership_events` row.
5. f-051 registers `membership_payment_failed`, `membership_recovered`, `membership_paused` and `membership_cancel_requested` with f-021 `register_event` (fields `plan_id`, `kind`), each fired with occurrence `{membership_id}:{date}`.
6. Within My Membership (f-050's portal section, f-025) f-051 provides Payment method, Cancel, Withdraw cancellation and the charges list.
7. f-051 writes `membership_summary` through f-005's summary task.
8. At start-up f-051 registers with f-023 `register_voice_question` and `register_briefing_line` the membership renewals and the overdue members.
9. f-051 registers `memberships` with f-009 `register_personal_data`, found through the contact; erase mode `anonymise` (`delivery_address` cleared; the row kept with its charges for the accounts, decision 34). It registers `memberships`.`contact_id` with f-016 `register_contact_link`.
10. Every `membership_events` row also calls f-016 `add_contact_event(contact, "membership", membership, {event}, actor)`.
11. At start-up f-051 registers the review triggers `membership_joined`, 30 days, `membership`, and `booking_completed` for group services, 0 days, `booking` (f-024 `register_review_trigger`); the cards `members`, `recurring_revenue` and `member_payments` (f-005 `register_card`); and the alert `failed_member_payments` (f-005 `register_alert`).
12. f-051 registers the segment rule `membership_status` with f-016 `register_segment_rule` and the built-in segments Active members (`active`, `cancelling`), Paused members (`paused`, `pause_reason` `requested`), Overdue members (`past_due`, or `paused` for `non_payment`) and Former members (`ended`) with `register_prebuilt_segment`; the names exist in the five languages.

### 1.6 Membership settings

1. Settings › Memberships (Owner, Manager) holds the switch "Direct Debit members get access: at once / when the first payment clears" (`membership_dd_access`, default at once, decision 37), the grace period in days (`membership_grace_days`) and the Stripe retry settings link. A change applies to members who join afterwards.
2. With `at_once`, the Join page says nothing extra; with `on_clearing`, the Join page tells a Direct Debit payer that access starts when the first payment clears, usually in 3 to 7 working days.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `start_membership_checkout` | Public | Plan, details, acceptances, `utm_*` | Checkout address | `plan_not_allowed`, `acceptance_needed`, `stripe_error` |
| `request_cancellation`, `withdraw_cancellation` | Customer (own membership) | Membership | Membership | `not_allowed` |
| `payment_method_link` | Customer (own membership) | Membership | Stripe portal address | `stripe_error` |
| `change_plan`, `pause_membership`, `resume_membership`, `cancel_membership` | Owner, Manager, Admin | Membership, values | Membership | `stripe_error` |
| `create_manual_membership` | Owner, Manager, Admin | Contact, plan, acceptances | Membership | — |
| `import_members` | Owner, Manager, Admin | File, mapping, `marketing_consent`, `terms_confirmed` | Task id | `confirmation_needed`, `not_allowed`, `file_invalid`, `imports_paused` |
| `save_membership_settings` | Owner, Manager | Settings of 1.6 | Settings | `invalid_field` |
| `list_memberships`, `get_membership` | Team members | Filters | Memberships with history | — |

Server-only: the Stripe event handlers of 1.1 to 1.3; the tasks `pause_overdue_memberships`, `bill_manual_memberships` and `apply_scheduled_prices` (hourly, once per local date); `create_box_order`; the registrations of 1.5.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `memberships`, `membership_events` | f-052 access, portal, lists, f-037 notices | This feature only |
| `membership_charges` | Reports (f-035), disputes (f-036), portal | Stripe handlers, manual billing |
| `membership_summary` | Dashboard (f-005) | f-005's summary task |
| `payments`, `invoice` (f-032) | Books | Through f-032 functions |

## 4. Integrations

| Service | Use | When it fails |
|---|---|---|
| Stripe Billing, Checkout, Subscription Schedules, customer portal (client's restricted key) | Joining, renewals, changes, payment-method updates | `stripe_error` shown; Stripe events retried by Stripe and applied once |

## 5. Security

- Card and bank details only on Stripe's pages; Mybizz stores no payment details.
- Every Stripe event is signature-checked and applied once by its id.
- A customer acts only on their own membership; team changes are role-checked and audited.

## 6. Text and languages

Member emails and portal texts in the member's language (f-006); Stripe Checkout in the language of the screen that opens it (f-006).
