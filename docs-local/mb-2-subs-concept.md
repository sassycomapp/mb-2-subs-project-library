---
title: "mb-2-subs-concept"
updated: "2026-12-22"
doc-id: "mb-9c100f5e"
---
# Mybizz-Subs — Concept

**Subscriptions platform · mybizz.live**

---

## Purpose of this document

This document is the concept of Mybizz-Subs: what the business is, who it serves, what the product does, the rules it never breaks, and its price. Every statement in it is a decision.

Feature numbers (`f-nnn`), and which features Mybizz-Subs uses, are in `mybizz-feature-register.md` in `project-library-global`. The suite rules are in `mybizz-suite-design.md`. Mybizz-Subs's own features are scoped and specified in their feature folders, `features/mb-2-subs-f-nnn/`, and placed in the architecture by `mb-2-subs-architecture-reference.md`, which `mb-2-subs-architecture-explainer.md` explains.

---

## 1. What Mybizz-Subs Is

Mybizz-Subs is a complete online business platform for businesses whose income is recurring memberships and subscriptions, sold as a subscription. Mybizz-Subs is one of the four Mybizz applications (Mybizz-FDA, Mybizz-Subs, Mybizz-CS and Mybizz-Ecom), with the slug `mb-2-subs`. Each application is separate and shares nothing with another at runtime; features common to several applications are designed once ([[[default:project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/project-suite-scope/mybizz-suite-design.md) section 2).

Mybizz-Subs is built from two parts:

- **The common part**, designed once in `project-library-global` for every Mybizz application (the shared features of the suite feature register): website, blog and landing pages, CRM, email on the client's own domain with a team inbox, marketing sequences and broadcasts, invoicing and payments with invoice terms, built-in accounts, the Clause Builder, reviews, AI assists and voice, booking, the customer portal, the dashboard, backups and data ownership, security with two-factor authentication, design and support.
- **The Subs part:** the global selling module (catalogue, stock, orders including counter sales, collection and digital downloads: f-038 to f-041), shipping labels through Easyship for subscription boxes and posted orders (f-042.1), and the features that only Mybizz-Subs has (f-050 to f-053): membership plans, recurring billing by Stripe Billing on the client's own Stripe account, member access, and website layouts for membership businesses.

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
- **Sales model:** to private members, to business members (for example a retainer client), or both.
- **Size:** from one person to a team of about fifty, with unlimited team members. A client whose load outgrows a standard client instance moves to the Enterprise plan (section 7).
- **Markets:** the United Kingdom, the European Union, the United States and Canada.

**The common workflow Mybizz-Subs serves:** visitor → member signs up to a plan → recurring payment → access and bookings → renewal, upgrade, pause or cancellation.

---

## 4. Names Used in This Document

The Mybizz nomenclature applies (`spec-nomenclature.md`).

- **Mybizz:** the business that provides Mybizz-Subs to clients.
- **Client:** the business that subscribes to Mybizz-Subs and receives its own client instance.
- **Customer:** a client's own customer. A **member** is a customer with an active, paused or past membership.
- **Team member:** a user with the role Owner, Manager, Admin or Staff.
- **Visitor:** someone viewing the client's public website without signing in.
- **Provider:** an outside service the client connects with the client's own account: Stripe, Stripe Tax, Easyship, Cloudflare.
- **Plan:** a membership the client sells, with its price, billing interval and the access it gives.

---

## 5. Hard Rules

1. **The client's own Stripe account.** Recurring payments run on Stripe Billing in the client's own Stripe account. Mybizz never holds a client's money and never sees card details. Stripe Connect is never used.
2. **No Mybizz transaction fee.** Mybizz takes nothing from a client's sales; the client pays only Stripe's own fees.
3. **Tax recorded once.** Every subscription charge has its tax worked out and recorded by Stripe Tax Basic exactly once, through Stripe Billing.
4. **Access follows payment.** A member's access is granted, paused and ended by the membership's status, never by hand-editing access rights.
5. **Cancelling is as easy as joining.** A member who joined online can cancel online, in the customer portal, at any time, with the notice the plan states. Consumer cancellation rights are never reduced below the member's country's rules (f-037).
6. **Nothing is overwritten.** Memberships, charges, pauses and cancellations are recorded as history; a membership is ended, never deleted.
7. **One price, everything included.** No add-ons, no feature tiers, no per-user charges.
8. **The client owns the client's data,** kept in the client's own Cloudflare R2 storage, and leaves with all of the data at any time.
9. **One client, one instance, one database.** No client shares a database with another client.
10. **The client is responsible for the client's legal and tax obligations,** accepted at onboarding through the legal responsibility acknowledgement. Stripe Tax Basic calculates and records tax; tax registration, returns and payment are the client's own responsibility.

---

## 6. The Product — Feature Set

### 6.1 Global features used

Mybizz-Subs uses the shared features and parts the feature register gives it (f-001 to f-049). What each does is described only in its feature folder. Those that take a particular form in Mybizz-Subs:

| Feature | Described in |
|---|---|
| f-018 Email | [[[default:shared-features/shared-f-018/scope]]](C:/dev/project-library-global/shared-features/shared-f-018/scope.md) |
| f-031 Booking and scheduling | [[[default:shared-features/shared-f-031/scope]]](C:/dev/project-library-global/shared-features/shared-f-031/scope.md) and [[[mb-2-subs-project-library:features/mb-2-subs-f-050/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-050/scope.md) |
| f-043 to f-049 Front desk | [[[default:shared-features/shared-f-043/scope]]](C:/dev/project-library-global/shared-features/shared-f-043/scope.md), [[[default:shared-features/shared-f-044/scope]]](C:/dev/project-library-global/shared-features/shared-f-044/scope.md), [[[default:shared-features/shared-f-045/scope]]](C:/dev/project-library-global/shared-features/shared-f-045/scope.md), [[[default:shared-features/shared-f-046/scope]]](C:/dev/project-library-global/shared-features/shared-f-046/scope.md), [[[default:shared-features/shared-f-047/scope]]](C:/dev/project-library-global/shared-features/shared-f-047/scope.md), [[[default:shared-features/shared-f-048/scope]]](C:/dev/project-library-global/shared-features/shared-f-048/scope.md), [[[default:shared-features/shared-f-049/scope]]](C:/dev/project-library-global/shared-features/shared-f-049/scope.md) |
| f-038 to f-041 Selling module | [[[default:shared-features/shared-f-038/scope]]](C:/dev/project-library-global/shared-features/shared-f-038/scope.md), [[[default:shared-features/shared-f-039/scope]]](C:/dev/project-library-global/shared-features/shared-f-039/scope.md), [[[default:shared-features/shared-f-040/scope]]](C:/dev/project-library-global/shared-features/shared-f-040/scope.md), [[[default:shared-features/shared-f-041/scope]]](C:/dev/project-library-global/shared-features/shared-f-041/scope.md) |
| f-042 Shipping | [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md) and [[[mb-2-subs-project-library:features/mb-2-subs-f-051/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-051/scope.md) |

### 6.2 Mybizz-Subs's own features

Each is described in its feature folder, `features/mb-2-subs-f-nnn/`:

| Feature | Name |
|---|---|
| f-050 | Membership plans |
| f-051 | Recurring billing by Stripe Billing, with Direct Debit for memberships |
| f-052 | Member access |
| f-053 | Website layouts for membership businesses |

---

## 7. Price and Sales

- Prices, plans, terms, assisted setup and the Enterprise plan: [[[default:adr-global/adr-tiers-model]]](C:/dev/project-library-global/adr-global/adr-tiers-model.md); unlimited team members.
- Billing through Paddle and the referral credit: [[[default:shared-features/shared-f-013/scope]]](C:/dev/project-library-global/shared-features/shared-f-013/scope.md).

---

## 8. What Mybizz-Subs Is Not

- Not a marketplace: each client runs the client's own membership business on the client's own domain.
- Not a merchant of record: the client is the seller and accounts for its own tax.
- Not a shop: no cart, storefront, discounts, returns of shipped goods, product feeds or gift cards; those are Mybizz-Ecom features.
- Not a learning management system: no quizzes, grading or certificates.
- Not an access-control hardware system: no turnstiles or door locks; check-in is by QR code.
- No custom features or custom code for a client.
- No native mobile apps; Mybizz-Subs runs in the browser on every screen size.

---

## 9. Architectural Parameters

- `mb-2-subs-architecture-reference.md` states the architecture: the five-app structure, one instance and one database per client, client data in the client's own R2 bucket, hosting on Hetzner, and the Stripe Billing integration, as `mybizz-suite-design.md` and the `project-library-global` specifications set out.
- Mybizz-Subs's tables are those of the features and parts the feature register gives it, each in its feature's `schema.md`.

---

## 10. How Mybizz-Subs Is Built

Mybizz-Subs is built through PDLF, by the method in section 3 of `mybizz-suite-design.md`. It enters PDLF as a new application with context: this concept, its feature folders and the global documents.

---

## 11. Success Measures

- Time from sign-up to the first member paying online: under 7 days.
- Failed renewals recovered by retries and card updates: above 50%.
- Mybizz's business measures for Mybizz-Subs are in [[[data-mybizz-mgt:business/mybizz-subs/mybizz-subs-business-plan]]](C:/data-mybizz-mgt/business/mybizz-subs/mybizz-subs-business-plan.md).

---

## 12. Risks and How Mybizz-Subs Answers Them

| Risk | Answer |
|---|---|
| Renewal payments fail | Stripe retries the payment, the member receives a card-update link, the Owner sees overdue members, and a membership still unpaid after the grace period is paused with its access (f-051) |
| Consumer subscription law varies by country | Consumer protection rule sets per country (f-037), and online cancellation as easy as joining (Hard Rule 5) |
| Disputes, chargebacks and Direct Debit claims | Disputes arrive with deadlines, alerts and an evidence pack (f-036) |
| Providers change terms or prices | The client's own Stripe and Easyship accounts carry the providers' terms; Stripe is the one payment provider of every Mybizz application |
| Load spikes, such as members booking classes when a timetable opens | Each client runs in a separate container, and a client that outgrows a standard client instance moves to the Enterprise plan on a dedicated server |

---

*End of `mb-2-subs-concept`*
