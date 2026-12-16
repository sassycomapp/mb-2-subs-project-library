---
title: "mb-2-subs-f-051-schema"
updated: "2026-12-16"
doc-id: "mb-6cd203a8"
---
# mb-2-subs-f-051 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `membership_charges`
Each period's charge (f-051), linking the membership to the common financial records.

| Column | Type | Notes |
|---|---|---|
| `membership_id` | link → memberships | |
| `period_start` | date | |
| `period_end` | date | |
| `stripe_invoice_id` | string | `stripe` route: the invoice Stripe Billing issued |
| `stripe_invoice_number` | string | The number the books record |
| `invoice_id` | link → invoice | `manual` route: the Mybizz invoice for the period |
| `payment_ids` | links → payments | |
| `order_id` | link → sales_orders | `box` plans: the period's box order |
| `status` | string | `open` / `paid` / `failed` / `void` |
| `created_at` | datetime | |
| `updated_at` | datetime | |
