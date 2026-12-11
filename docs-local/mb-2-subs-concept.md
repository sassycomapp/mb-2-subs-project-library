---
title: "mb-2-subs-concept"
updated: "2026-12-11"
doc-id: "mb-9c100f5e"
---
# Mybizz-Subs — Concept

**Subscriptions platform · mybizz.live**

---

## Purpose of this document

This document is the concept of Mybizz-Subs: what the business is, who it serves, what the product does, the rules it never breaks, and its price. Every statement in it is a decision.

Feature numbers are those of `mybizz-feature-register.md` in `project-library-global`: global features `G-nn`, Mybizz-Subs features `SUB-nn`. Which global features Mybizz-Subs uses, and in what form, is in `mybizz-features-matrix.md`. The suite rules are in `mybizz-suite-design.md`.

---

## 1. What Mybizz-Subs Is

Mybizz-Subs is a complete online business platform for businesses whose income is recurring memberships and subscriptions, sold as a subscription. Mybizz-Subs is one of the Mybizz businesses, with the slug `mb-2-subs`.

Every client receives its own isolated application instance with the Mybizz common part (website, CRM, email on the client's own domain, marketing, invoicing and payments, built-in accounts, the Clause Builder, reviews, AI and voice, the customer portal, the dashboard, backups and data ownership), the selling module, class booking, shipping by Easyship, and the subscription part: membership plans, recurring billing by Stripe Billing on the client's own Stripe account, and member access.

**Promise:** one subscription runs the whole membership business: the members, their payments, their access, the marketing and the books, with nothing extra to buy.

---

## 2. The Problem Mybizz-Subs Solves

- A membership business pays for a membership or billing tool, then for a website, an email marketing tool, a booking tool, an accounting package and business email, and links them by hand.
- Membership tools take a share of every payment on top of the payment provider's own fee.
- Failed card payments go unnoticed until a member has been using the service unpaid for months.
- Members' details, payments and attendance sit in different systems, so the business has no single view of a member.
- The business does not own its member data: leaving the tool means losing the history.

---

## 3. Who Mybizz-Subs Serves

- Gyms, fitness and yoga studios, martial arts and dance schools with memberships and class passes.
- Clubs and associations with annual or monthly membership fees.
- Membership communities, online courses and content creators with paid members-only content.
- Subscription box businesses that post a box of products to each subscriber on every renewal: food and drink, beauty, hobby, book and pet boxes.
- Service businesses billed on a monthly retainer: bookkeeping, IT support, maintenance plans, coaching programmes.
- Size: from one person to a team of about fifty, with unlimited team members.
- Markets: the United Kingdom, the European Union, the United States and Canada.

**The common workflow Mybizz-Subs serves:** visitor → member signs up to a plan → recurring payment → access and bookings → renewal, upgrade, pause or cancellation.

---

## 4. Names Used in This Document

The Mybizz nomenclature applies (`spec-nomenclature.md`).

- **Client:** the business that subscribes to Mybizz-Subs and receives its own client instance.
- **Customer:** a client's own customer. A **member** is a customer with an active, paused or past membership.
- **Team member:** a user with the role Owner, Manager, Admin or Staff.
- **Visitor:** someone viewing the client's public website without signing in.
- **Plan:** a membership the client sells, with its price, billing interval and the access it gives.

---

## 5. Hard Rules

1. **The client's own Stripe account.** Recurring payments run on Stripe Billing in the client's own Stripe account. Mybizz never holds a client's money and never sees card details. Stripe Connect is never used.
2. **No Mybizz transaction fee.** Mybizz takes nothing from a client's sales; the client pays only Stripe's own fees.
3. **Tax recorded once.** Every subscription charge has its tax worked out and recorded by Stripe Tax Basic exactly once, through Stripe Billing.
4. **Access follows payment.** A member's access is granted, paused and ended by the membership's status, never by hand-editing access rights.
5. **Cancelling is as easy as joining.** A member who joined online can cancel online, in the customer portal, at any time, with the notice the plan states. Consumer cancellation rights are never reduced below the member's country's rules (G-37).
6. **Nothing is overwritten.** Memberships, charges, pauses and cancellations are recorded as history; a membership is ended, never deleted.

---

## 6. The Product — Feature Set

### 6.1 Global features used

Mybizz-Subs uses every global feature in full (G-01 to G-41), except booking (G-31), which it uses in the reduced form below, and shipping (G-42), which it uses for subscription boxes and posted orders.

- **G-31 Booking and scheduling:** classes and group sessions with a set number of places, booked by members in the customer portal; a plan may include a number of bookings per period or unlimited bookings; one-to-one appointments for personal training or coaching, from the same booking engine as Mybizz-CS.
- **G-38 to G-41 Selling module:** a retail shelf (drinks, kit, merchandise) and digital downloads, sold online for collection or at the counter, on one order or invoice with a membership.
- **G-42 Shipping:** each renewal of a subscription box plan creates the box's order for the period, taking its products from stock; the team packs it, buys the label through the client's own Easyship account, and the subscriber receives the tracking link. Selling-module orders can be posted the same way.

### 6.2 SUB-01 Membership plans

- Plans with a name, description, price in the system currency, billing interval (weekly, monthly, quarterly or yearly), optional joining fee, optional free or reduced first period, minimum term and notice period.
- Each plan states the access it gives: members-only content, class booking allowance, one-to-one sessions, and discounts on selling-module products. A box plan states the products of each period's box and the delivery address it ships to.
- Plans are draft, on sale or retired. A retired plan stays with its existing members until each membership ends or moves to another plan.
- Plans are shown on the website's pricing page and on landing pages, with a Join button.

### 6.3 SUB-02 Recurring billing by Stripe Billing

- A visitor joins on Stripe Checkout in subscription mode; the member is created, or matched by email, as a contact in the CRM (G-16).
- Stripe Billing charges each renewal on the client's own Stripe account and issues the invoice for the charge, with tax by Stripe Tax Basic. Mybizz records every paid, failed and refunded charge in the client's books (G-35) under Stripe's invoice number, through Stripe's webhooks.
- Failed payments are retried by Stripe; the member receives a card-update link; the Owner sees overdue members on the dashboard and in a list. A membership still unpaid after the client's grace period is paused, and its access with it.
- Members update their card, view their invoices and cancel in the customer portal (G-25).
- Team members upgrade, downgrade, pause and resume a membership; plan changes are prorated by Stripe.
- Members pay by card or by Direct Debit through Stripe Checkout: Bacs Direct Debit in the UK, SEPA Direct Debit in the EU, ACH in the US and pre-authorised debit in Canada. Direct Debit is offered for recurring memberships only.
- A member who pays by bank transfer or cash is invoiced by Mybizz at each renewal (G-32) with the client's invoice terms; a team member records the payment.

### 6.4 SUB-03 Member access

- Members-only pages, videos and downloads on the client's website, shown to members whose plan includes them.
- Courses as ordered series of members-only pages and videos, with each member's progress.
- A membership card in the customer portal with a QR code; team members scan it at the door to check the member in, and attendance is recorded.
- Access is worked out from the membership status at every request, on the server.

### 6.5 SUB-04 Website layouts for membership businesses

- Homepage layouts for studios and gyms, clubs, communities and courses, and retainer-based services, built from the common website sections (G-27).
- A pricing page that compares the plans, and a class timetable page.

---

## 7. Price and Sales

- **£119 a month, or £1,190 a year** on the annual plan (two months free), with unlimited team members.
- **Enterprise plan:** £299 a month or £2,990 a year, on a dedicated server, for a client whose load outgrows a shared server.
- **Referral concession:** one free month on the next annual subscription per referred new annual client, up to 5.
- Month-to-month, no contract. Assisted setup costs one month's subscription, once.
- Sold and billed through Paddle by Mybizz-Live.
- **Costs outside the price, paid by the client:** Stripe's own payment, Billing and Tax fees; Easyship's own fees and postage; the client's domain name; Cloudflare R2 storage above the free tier.

---

## 8. What Mybizz-Subs Is Not

- Not a merchant of record: the client is the seller and accounts for its own tax.
- Not a shop: no cart, storefront, discounts, returns of shipped goods, product feeds or gift cards; those are Mybizz-Shop features.
- Not a learning management system: no quizzes, grading or certificates.
- Not an access-control hardware system: no turnstiles or door locks; check-in is by QR code.
- No native mobile apps; Mybizz-Subs runs in the browser on every screen size.

---

## 9. Architectural Parameters

- The five-app structure, one instance and one database per client, client data in the client's own R2 bucket, hosting on Hetzner, as `mybizz-suite-design.md` and the `project-library-global` specifications set out.
- Stripe Billing is reached with the official Stripe Python library and the client's restricted key from the Vault, with the permissions for products, prices, subscriptions, invoices, Checkout and the customer portal added to the key the common part already uses.
- Stripe webhooks for subscriptions and invoices are verified by signature and handled once by event id, as every Mybizz webhook is.
- Mybizz-Subs's tables are the subscription tables of `authoritative-schema.md` (SUB-01 to SUB-03), selected in `mb-2-subs-schema-scope.md`.

---

## 10. How Mybizz-Subs Is Built

Mybizz-Subs is built through PDLF after Mybizz-Shop, by the method in section 3 of `mybizz-suite-design.md`. It enters PDLF as a new application with context: this concept, its schema scope and the global documents.

---

## 11. Success Measures

- Time from sign-up to the first member paying online: under 7 days.
- Failed renewals recovered by retries and card updates: above 50%.
- Monthly client churn below 3%.

---

*End of `mb-2-subs-concept`*
