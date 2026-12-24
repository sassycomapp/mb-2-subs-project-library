---
title: "mb-2-subs-f-051-tests"
updated: "2026-12-24"
doc-id: "mb-c999d593"
---
# mb-2-subs-f-051 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md). Stripe tests run in test mode with Stripe's test cards and test bank accounts.

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-051-AT-01 | A monthly plan with a joining fee | Join and pay by test card | Membership `active`; one charge with Stripe's invoice number; joining fee on the first invoice; `membership_joined` fired once | 1 | IN |
| f-051-AT-02 | Join form without the renewal box ticked | Press Join | `acceptance_needed`; no membership, no Checkout | 1 | SC |
| f-051-AT-03 | `membership_dd_access` `at_once`; a UK client | Join by Bacs test account | Membership `active` with `first_payment_clearing`; access works at once | 2 | BR |
| f-051-AT-04 | `membership_dd_access` `on_clearing` | Join by SEPA test account | Membership `pending`, no access; after the payment succeeds, `active` | 2 | BR |
| f-051-AT-05 | `at_once`; a Direct Debit joiner | The first payment fails | Membership `past_due`; access stops; task and email sent | 2 | BR |
| f-051-AT-06 | Settings › Memberships, a Staff member | Change the switch | Refused | 2 | SC |
| f-051-AT-07 | An active membership | Stripe test clock reaches renewal | Charge recorded once, at the period start, not before; `renewed` written | 3 | IN |
| f-051-AT-08 | The same `invoice.paid` event | Delivered twice | One charge, one payment | 3 | DM |
| f-051-AT-09 | An active membership | Renewal with a failing test card | `past_due`; update link emailed; task for the front-desk assignee; `membership_payment_failed` fired | 4 | LG |
| f-051-AT-10 | `past_due` for 15 days, grace 14 | Run `pause_overdue_memberships` | `paused`, reason `non_payment`; Stripe collection paused; `membership_paused` fired | 4 | LG |
| f-051-AT-11 | A paused-for-non-payment membership | The member updates the card and Stripe retries | `active`; `payment_recovered` and `membership_recovered` | 4 | IN |
| f-051-AT-12 | A monthly plan, notice 30 days, 12-month minimum term in month 3 | Member presses Cancel | `ends_on` is the end of month 12; Stripe `cancel_at` set; `cancelling` | 5 | BR |
| f-051-AT-13 | A monthly plan, notice 30 days, no minimum term, mid-period | Member presses Cancel | `ends_on` is the end of the period in which today plus 30 days falls | 5 | BR |
| f-051-AT-14 | A `cancelling` membership | Withdraw before `ends_on` | `cancel_at` removed; `active`; `cancel_withdrawn` | 5 | LG |
| f-051-AT-15 | A GB consumer 5 days after joining | Cancel | Ended at once with the refund f-037 gives; `cooling_off_cancelled` | 5 | BR |
| f-051-AT-16 | The Stripe portal session | Open Payment method | Only payment methods and invoices offered; no cancel or plan change | 5 | SC |
| f-051-AT-17 | A member on £40 | A Manager changes the plan to £60 | Stripe prorates; `plan_changed` with both plans | 6 | IN |
| f-051-AT-18 | A plan price change with its date reached | Run `apply_scheduled_prices` | Each subscription on the new Price from its next renewal, no proration | 6 | LG |
| f-051-AT-19 | A manual member, monthly | Period start | One invoice from the client to the member, dated that day, not before; `membership_charges` linked | 7 | LG |
| f-051-AT-20 | A box plan with contents set | A period is paid | One order with the box lines, stock reserved; a short line raises a task | 8 | LG |
| f-051-AT-21 | An order with a membership and a product | Pay | One Checkout in `subscription` mode; the product on the first invoice; `place_order` called once | 8 | IN |
| f-051-AT-22 | Charges in a month | Run the sales report (f-035) | Every charge listed under Stripe's invoice number | 9 | IN |
| f-051-AT-23 | A disputed membership charge | Build the evidence pack (f-036) | Plan, start, acceptances with renewal consent, charges, notices, terms and check-ins included | 9 | IN |
| f-051-AT-24 | A team member | Try to delete a membership | No delete exists; ending writes `ended` and keeps every row | 9 | DM |
| f-051-AT-26 | An Auckland client; a price change dated 1 March; a subscription renewing 28 February local time | Run `apply_scheduled_prices` every hour of 28 February UTC and local | The 28 February renewal is charged at the old price; the new Price applies from the next renewal | 6 | BR |
| f-051-AT-25 | Another customer's membership id | Call `request_cancellation` | Refused | 5 | SC |
| f-051-AT-27 | A file of two members on Gold: one paid up to 31 March, one with no date | Upload it on 10 January, then run `bill_manual_memberships` daily to 1 April | Both are `active` on the `manual` route; the second is invoiced on 10 January; the first has no invoice before 1 April and one on 1 April | 10 | LG |
| f-051-AT-28 | A file naming a plan that does not exist | Upload it | The row is refused with the reason; no membership is made | 10 | BR |
| f-051-AT-29 | A valid file; the confirmation not ticked | Upload it | `confirmation_needed`; no contact or membership is made | 10 | SC |
| f-051-AT-30 | An uploaded member of a monthly box plan, paid up to 31 March, uploaded on 10 January | Run `bill_manual_memberships` daily to 1 April | Box orders are made on 1 February and 1 March with no invoice; the first invoice is on 1 April | 8, 10 | LG |
| f-051-AT-31 | A client with a box plan | Open the member upload, upload, then open it again | The notice about boxes for paid-ahead time shows above the confirmation each time | 10 | LG |
