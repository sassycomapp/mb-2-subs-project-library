---
title: "mb-2-subs-architecture-explainer"
updated: "2026-12-22"
doc-id: "mb-76427b4a"
---
# Mybizz-Subs — Architecture Explainer

This document explains, in plain language, how Mybizz-Subs is built and why it is built that way. It is written for the developer. The build does not depend on it: the build standard is `mb-2-subs-architecture-reference.md`.

---

## 1. The Big Picture

Mybizz-Subs is one Mybizz business. Like every Mybizz business, it is made of five apps.

- **App 1** is the workshop. All building and testing happens here, on Anvil.works.
- **App 2** is the finished product. When App 1 is ready, a copy of it is released into App 2. App 2 holds every screen and every piece of logic.
- **App 3** is the empty shell a client gets. It holds the list of tables, the startup routine and the scheduled jobs, and it relies on App 2 for everything else.
- **App 4** is a client's own running copy: App 3 and App 2 together, with the client's own data. Every client has one, and each one runs on Mybizz's own Hetzner servers.
- **Mgmt** is Mybizz's control room. One control room serves every Mybizz business. Mgmt signs up clients, starts each client's copy, updates every copy, and shows whether each copy is healthy.

**Why:** building once in App 1 and releasing to App 2 means every client gets every fix at the same moment. Keeping App 3 empty means no client copy can drift away from the product.

---

## 2. One Client, One Copy

Every client has its own copy of Mybizz-Subs, with its own database, on its own web domain. No client's data ever sits in the same database as another client's data.

**Why:** a mistake in one client's copy cannot leak into another client's copy. Data protection is built into the structure, not left to careful coding.

---

## 3. Built From the Global Designs

Mybizz-Subs is its own application. Every feature it shares with other Mybizz applications (website, CRM, email, invoicing, accounts, AI, voice, booking, the selling module and shipping) is designed once in `project-library-global`, and Mybizz-Subs builds its own instance of each from that design.

- Mybizz-Subs builds only the global features a membership business needs; session packages, orders for delivered work and time tracking are not among them.
- The membership features are then added: plans, recurring billing, member access and the membership website layouts.

**Why:** every shared feature has one design, so Mybizz-Subs spends its design effort only on what is new. Mybizz-Subs builds and keeps its own code, so a change to another application can never break it, and it needs no other application to exist.

---

## 4. How a Member Joins and Pays

A visitor joins a plan on the client's own website and pays on Stripe Checkout; Stripe then charges each renewal and the client's copy records it. Described in [[[mb-2-subs-project-library:features/mb-2-subs-f-050/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-050/scope.md) and [[[mb-2-subs-project-library:features/mb-2-subs-f-051/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-051/scope.md).

**Why Stripe Billing:** Stripe already does recurring charges, retries, card updates and tax correctly. Mybizz-Subs records what Stripe does instead of doing it again. The money goes straight to the client; Mybizz never holds it and takes no share of it.

---

## 5. When a Payment Fails

Described in [[[mb-2-subs-project-library:features/mb-2-subs-f-051/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-051/scope.md).

**Why:** a failed card is the most common reason a membership business loses money without noticing. Mybizz-Subs makes every failure visible at once and recovers as many as possible automatically.

---

## 6. Members Who Pay by Bank Transfer or Cash

Described in [[[mb-2-subs-project-library:features/mb-2-subs-f-051/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-051/scope.md).

---

## 7. What a Member Can Reach

Members-only content, courses, the membership card and check-in are described in [[[mb-2-subs-project-library:features/mb-2-subs-f-052/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-052/scope.md).

**Why:** access always follows the membership's status, never a setting someone has to remember to change. When a membership pauses or ends, access stops by itself.

---

## 8. Cancelling

Described in [[[mb-2-subs-project-library:features/mb-2-subs-f-051/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-051/scope.md).

**Why:** consumer law in the UK, the EU and North America requires cancelling to be as easy as joining. Building it in protects the client.

---

## 9. Subscription Boxes

Described in [[[mb-2-subs-project-library:features/mb-2-subs-f-051/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-051/scope.md) and [[[default:shared-features/shared-f-042/scope]]](C:/dev/project-library-global/shared-features/shared-f-042/scope.md).

**Why Easyship:** one connection reaches many couriers with live rates and automatic tracking, and the client keeps its own account and its own postage rates.

---

## 10. Classes and Bookings

Described in [[[default:shared-features/shared-f-031/scope]]](C:/dev/project-library-global/shared-features/shared-f-031/scope.md) and [[[mb-2-subs-project-library:features/mb-2-subs-f-050/scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/features/mb-2-subs-f-050/scope.md).

---

## 11. The Client's Data and Money

Backups and history are described in [[[default:shared-features/shared-f-008/scope]]](C:/dev/project-library-global/shared-features/shared-f-008/scope.md); leaving in [[[mb-5-mgmt-project-library:features/mb-5-mgmt-f-071/specification]]](C:/dev/dev-mb-5-mgmt/mb-5-mgmt-project-library/features/mb-5-mgmt-f-071/specification.md). Payments run on the client's own Stripe account and shipping on the client's own Easyship account. Mybizz never holds the client's money or card details.

---

## 12. What Has to Happen Before Launch

- Every global feature Mybizz-Subs uses is built and passes its tests in Mybizz-Subs's own App 1.
- The Stripe Billing flow passes its tests in Stripe's test mode: joining by card and by Direct Debit, renewal, failed payment and recovery, pause, plan change and cancellation.
- The Easyship flow for box orders passes its tests.
- Sample data for membership trades is ready for the demo app and for new clients.
- Paddle accepts the Mybizz-Subs prices: £119 a month, £1,190 a year, and the Enterprise plan.
