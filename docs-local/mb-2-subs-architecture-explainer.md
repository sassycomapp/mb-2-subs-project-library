---
title: "mb-2-subs-architecture-explainer"
updated: "2026-12-24"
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

Mybizz-Subs is its own application. Every feature it shares with other Mybizz applications (website, CRM, email, invoicing, accounts, AI, voice, booking, the selling module, shipping and the front desk) is designed once in `project-library-global`, and Mybizz-Subs builds its own instance of each from that design.

- Mybizz-Subs builds only the global features a membership business needs; session packages, orders for delivered work and time tracking are not among them.
- The membership features are then added: plans, recurring billing, member access and the membership website layouts.

**Why:** every shared feature has one design, so Mybizz-Subs spends its design effort only on what is new. Mybizz-Subs builds and keeps its own code, so a change to another application can never break it, and it needs no other application to exist.

---

## 4. How a Member Joins and Pays

1. A visitor opens the client's pricing page and presses Join on a plan.
2. The visitor ticks two boxes: the client's Terms and Privacy Policy, and the renewal consent.
3. Stripe Checkout opens, on the client's own Stripe account. The visitor pays by card, or sets up a Direct Debit where the plan allows it.
4. Stripe tells the client's copy that the payment succeeded. The copy starts the membership, records the charge in the books, and emails the member a link to set a password for the members' area.
5. At every renewal Stripe charges the member by itself, issues the invoice with the tax worked out, and tells the copy again. The copy records the charge and renews the membership.

**Why Stripe Billing:** Stripe already does recurring charges, retries, card updates and tax correctly. Mybizz-Subs records what Stripe does instead of doing it again. The money goes straight to the client; Mybizz never holds it and takes no share of it.

---

## 5. When a Payment Fails

- Stripe tells the copy the payment failed. The membership is marked overdue, the member receives a link to update the card, and the team gets a task to follow up.
- Stripe tries the payment again on its own schedule. If a retry succeeds, the membership is back in good standing and the recovery is counted.
- If the member is still unpaid after the client's grace period, the membership is paused, and the member's access pauses with it.

**Why:** a failed card is the most common reason a membership business loses money without noticing. Mybizz-Subs makes every failure visible at once and recovers as many as possible automatically.

---

## 6. Members Who Pay by Bank Transfer or Cash

Some clubs and services are paid by bank transfer or in cash. For these members the copy itself issues an invoice at each renewal, with the client's payment terms, and a team member records the payment when it arrives. Everything else about the membership works the same way.

---

## 7. What a Member Can Reach

- One check on the server decides every access: does this person have a membership in good standing on a plan that includes this item? The answer is worked out fresh every time.
- Members-only pages, posts, videos, downloads and courses each name the plans that include the item. A visitor who is not a member sees what the item is and which plans would unlock it.
- A member's membership card in the customer portal carries a QR code. At the door, a team member scans it with the tablet's or phone's camera, sees the member's status, and records the visit.

**Why:** access always follows the membership's status, never a setting someone has to remember to change. When a membership pauses or ends, access stops by itself.

---

## 8. Cancelling

A member who joined online cancels online, in the customer portal, at any time. The cancellation takes effect after the plan's notice period, never longer than the member's country allows. The member can withdraw the cancellation before the end date.

**Why:** consumer law in the UK, the EU and North America requires cancelling to be as easy as joining. Building it in protects the client.

---

## 9. Subscription Boxes

- A box plan says which of the client's products go into each period's box.
- When a box member's renewal is paid, the copy creates that period's box order and sets the products aside from stock.
- The team packs the box, buys the postage label through the client's own Easyship account, and prints it. The member receives the tracking link by email and can follow the parcel in the customer portal.

**Why Easyship:** one connection reaches many couriers with live rates and automatic tracking, and the client keeps its own account and its own postage rates.

---

## 10. Classes and Bookings

Classes are sessions with a set number of places, shown on the timetable. A member books in the customer portal. The plan says how many bookings a period includes, or that bookings are unlimited; a booking beyond the allowance, or by a non-member, is paid like any other sale. One-to-one appointments, such as personal training, use the global booking engine (f-031).

---

## 11. The Client's Data and Money

- The client's members, payments and history live in the client's own database. Backups, history and email go to the client's own Cloudflare storage: 7 daily and 4 weekly backups.
- Payments run on the client's own Stripe account; shipping on the client's own Easyship account. Mybizz never holds the client's money or card details.
- When a client leaves, a final backup and a full export go to the client's own storage, and the client keeps all of its data. Its Stripe subscriptions stay in its own Stripe account.

---

## 12. What Has to Happen Before Launch

- Every global feature Mybizz-Subs uses is built and passes its tests in Mybizz-Subs's own App 1.
- The Stripe Billing flow passes its tests in Stripe's test mode: joining by card and by Direct Debit, renewal, failed payment and recovery, pause, plan change and cancellation.
- The Easyship flow for box orders passes its tests.
- Sample data for membership trades is ready for the demo app and for new clients.
- Paddle accepts the Mybizz-Subs prices: £119 a month, £1,190 a year, and the Enterprise plan.
