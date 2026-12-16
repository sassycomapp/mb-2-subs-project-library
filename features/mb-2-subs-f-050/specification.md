---
title: "mb-2-subs-f-050-specification"
updated: "2026-12-16"
doc-id: "mb-20f41f69"
---
# mb-2-subs-f-050 — Specification

- `membership_plans`: kind `membership`, `box` or `retainer`; price per billing interval excluding tax; joining fee, introductory price and periods, minimum term, notice days, allowances, product discount, Direct Debit flag, tax code; status `draft` / `on_sale` / `retired`.
- Putting a plan on sale creates its Stripe Product and Price (`stripe-reference.md` 3.5 step 1). A price change creates a new Stripe Price; existing members move to it only when a team member chooses, with notice to each member.
- A retired plan accepts no new members; its memberships continue.
- `box_contents` holds the variants and quantities of each period's box for a `box` plan; the plan's Box contents screen sets the contents per period.
- Public address `/join/{slug}` shows the plan and its Join button; the pricing page lists every plan on sale in `sort_order`.
