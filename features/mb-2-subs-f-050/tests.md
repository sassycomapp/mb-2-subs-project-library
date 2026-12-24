---
title: "mb-2-subs-f-050-tests"
updated: "2026-12-24"
doc-id: "mb-ba2a8a5d"
---
# mb-2-subs-f-050 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-050-AT-01 | A draft monthly plan, £40, joining fee £20, first month £10 | Save it | Saved with every value; `draft` | 1 | LG |
| f-050-AT-02 | The plan; Stripe in test mode; GBP and EUR charged | Put on sale | Stripe Product and Price with a EUR `currency_options` entry; `on_sale` | 2 | IN |
| f-050-AT-03 | A plan with members | Retire it | Not on the pricing page; Join shows "No longer available"; members continue | 2 | BR |
| f-050-AT-04 | 50 plans on sale | Put another on sale | `limit_reached` | 2 | BR |
| f-050-AT-05 | A plan allowing 8 classes a month; a member with 8 used | Book a class | No membership option offered | 3 | BR |
| f-050-AT-06 | Same member with 7 used | Book a class for 1 place | The membership option with 1 left; booking paid by membership | 3 | LG |
| f-050-AT-07 | Unlimited classes | Book a class | Membership option offered | 3 | LG |
| f-050-AT-08 | A member with 2 one-to-ones a month, 1 used; booking cancelled in the window | Book again | 1 left again after the cancellation | 3 | BR |
| f-050-AT-09 | A 10% product discount; a non-discountable variant | Add both a discountable and the other to an order | 10% off the discountable line only | 3 | BR |
| f-050-AT-10 | A `box` plan with no contents for next month | 7 days before the period | A task for the Owner | 3 | LG |
| f-050-AT-11 | A plan with members | Schedule a price change 20 days ahead | `notice_too_short` | 4 | SC |
| f-050-AT-12 | A price change 35 days ahead | Reach the date | Notices sent 30 to 14 days before; new joiners pay the new price from the date | 4 | LG |
| f-050-AT-13 | A plan with a 12-month minimum term and no exit | Save it | `zones_not_allowed` lists the zones that require an exit | 5 | BR |
| f-050-AT-14 | That plan; a visitor in a listed zone | Open its Join page | "Not available in your country"; no Join button | 5 | SC |
| f-050-AT-15 | A visitor in France; a business in GBP | Open a Join page | Price in EUR with tax as displayed, reminders, notice, cancellation right, in the business language | 6 | IN |
| f-050-AT-16 | The Join form | Press Join without the renewal box ticked | Refused; nothing recorded | 6 | SC |
| f-050-AT-17 | Both boxes ticked | Join | Both acceptances recorded in the joining transaction | 6 | DM |
| f-050-AT-18 | A Staff member | Try to save a plan | Refused | 8 | SC |
| f-050-AT-19 | Sample plans and members outside demo mode | Read the active-members usage figure | No sample member counted | 1 | DM |
| f-050-AT-20 | A member joins and later ends | Both transitions | `membership_joined` and `membership_ended` fired once each | 2 | IN |
| f-050-AT-21 | A plan on sale; a member signed in to the customer portal | Read the Join page; open My Membership | The Join page says how to cancel online; My Membership shows Cancel, which starts the cancellation without contacting the business | 7 | BR |
| f-050-AT-22 | A guest who types a member's email at checkout | Add a discountable product | No member discount | 3 | SC |
