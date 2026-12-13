---
title: "mb-2-subs-architecture-reference"
updated: "2026-12-13"
doc-id: "mb-a61f64ec"
---
# Mybizz-Subs — Architecture Reference

## 0. Authority

This document is the build standard for the architecture of Mybizz-Subs. Agents build from this document. Where `mb-2-subs-concept.md` or `mb-2-subs-architecture-explainer.md` differs from this document on a technical fact, this document is correct. Where this document differs from `mb-2-subs-concept.md` on intent (what the product does, for whom, under which rules), the concept is correct and this document is corrected.

Every feature carries the number it has in the suite feature register, `project-library-global/project-suite-scope/mybizz-feature-register.md`; the client-facing list is `mb-2-subs-feature-list.md`. Detail that has its own home is linked, not repeated:

| Subject | Home |
|---|---|
| Suite rules, build method, common design rules | [[[default:project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/project-suite-scope/mybizz-suite-design.md) |
| Which global features Mybizz-Subs uses, and in what form | [[[default:docs-platform/mybizz-feature-list]]](C:/dev/project-library-global/docs-platform/mybizz-feature-list.md) |
| Data tables and fields | [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (the tables Mybizz-Subs applies: `docs-local/mb-2-subs-schema-scope.md`) |
| Stripe, Stripe Billing and Stripe Tax | [[[default:docs-platform/stripe-reference]]](C:/dev/project-library-global/docs-platform/stripe-reference.md), [[[default:docs-platform/stripe-config]]](C:/dev/project-library-global/docs-platform/stripe-config.md) |
| Roles and access | [[[default:specifications-global/spec-security-architecture]]](C:/dev/project-library-global/specifications-global/spec-security-architecture.md) |
| The Vault | [[[default:specifications-global/spec-vault-system]]](C:/dev/project-library-global/specifications-global/spec-vault-system.md) |
| Hosting | [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) |
| Names | [[[default:specifications-global/spec-nomenclature]]](C:/dev/project-library-global/specifications-global/spec-nomenclature.md) |
| Anvil platform rules | [[[default:specifications-global/spec-anvil-platform-standards]]](C:/dev/project-library-global/specifications-global/spec-anvil-platform-standards.md) |
| UI rules | [[[default:specifications-global/spec-ui-standards]]](C:/dev/project-library-global/specifications-global/spec-ui-standards.md) |

---

## 1. The Five-App System

The five-app model is Mybizz-wide ([[[default:specifications-global/spec-five-app-architecture-model]]](C:/dev/project-library-global/specifications-global/spec-five-app-architecture-model.md)). This section is the Mybizz-Subs instance of that model.

| App | Role | Repository | Hosted on | Web address |
|---|---|---|---|---|
| App 1 | Development workspace | `mb-2-subs-app1` | Mybizz's Anvil account | `mb-2-subs-app1.mybizz.live` |
| App 2 | `master_template` — the published dependency | `mb-2-subs-app2` | Mybizz's Anvil account | none |
| App 3 | `blank_client_template` — the client app | `mb-2-subs-app3` | Mybizz's Anvil account | none |
| App 4 | Client instances, one per client | release image defined in `mb-2-subs-deploy` | Hetzner and Ubicloud: one container and one database per client | the client's own domain |
| App 5 | Mybizz management app, shared by every project | `mb-5-mgmt` | Mybizz's Anvil account | the Mybizz management app's address |

### App 1 — development workspace
- All feature development happens here. Holds every data table (development and test data), every form, every server module and all application code.
- Connected to GitHub as the shared source of truth between Anvil and the local copy agents work in.
- Each release is tagged here. Never a dependency for any client instance.

### App 2 — `master_template`
- The sole source of all server-side logic and all forms for every client instance.
- Receives App 1's tagged release.
- Stateless: holds no client data.
- Built into the release image with App 3.

### App 3 — `blank_client_template`
- The client app every client instance runs.
- Holds the full table definitions (no data), one startup module, the scheduled tasks and `master_template` as a dependency. Zero server modules, zero forms.
- Each client's App Server builds the client's tables from App 3's table definitions, and adds each release's new tables and columns.

### App 4 — client instances
- Each client instance runs on the Anvil App Server, at the one version Mybizz pins, as one container named `[client-name]-subs` on a Mybizz Hetzner application server, with its own database in Mybizz's Ubicloud managed PostgreSQL service.
- Runs the release image: App 3, `master_template` and the `m3` theme. Nothing else.
- Updated through the release image: App 5's Release action moves every client instance to each new release.
- The test client instance is a client instance of its own, holding test data only.
- Clients never have access to the container, the database, the server or any source code.

### App 5 — Mybizz management app
- One management app serves every Mybizz business. For Mybizz-Subs it registers clients, provisions, releases to, suspends and removes client instances, receives Paddle notifications, routes AI and voice requests, receives Help tickets and shows each client's health (G-12).
- Communicates with client instances through HTTP endpoints secured with a per-client Bearer token ([[[default:specifications-global/spec-api-specification]]](C:/dev/project-library-global/specifications-global/spec-api-specification.md)).
- Holds client-level records only. Mybizz does not copy a client's member or customer data into App 5.

---

## 2. Rule: No Forms or Server Modules in App 3

Every client instance runs App 3 on `master_template`. A form or server module added to App 3 silently overrides `master_template` for every client, and later fixes to that form or module stop reaching clients.

- App 3 holds only its startup module, table definitions and scheduled tasks.
- A change needed for one client is made in App 1, tested on the test client instance, and released into `master_template`; every client instance then receives it.
- App 3's repository and `mb-2-subs-deploy` carry a README stating this rule ([[[default:adr-global/adr-client-instance-readme-five-app-system]]](C:/dev/project-library-global/adr-global/adr-client-instance-readme-five-app-system.md)); the image build stops if App 3 holds a form or server module.

### App 3 and `mb-2-subs-deploy`

The method is [[[default:specifications-global/spec-client-app-and-deploy]]](C:/dev/project-library-global/specifications-global/spec-client-app-and-deploy.md). Mybizz-Subs's own contents:

| Item | Mybizz-Subs |
|---|---|
| Tables applied | 105, as [[[mb-2-subs-project-library:docs-local/mb-2-subs-schema-scope]]](C:/dev/dev-mb-2-subs/mb-2-subs-project-library/docs-local/mb-2-subs-schema-scope.md) sets out |
| Startup form | `auth.LoginForm` in `master_template` |
| Anvil dependencies | `master_template`; through it, `m3` and Anvil Routing |
| Users service settings | Email and password; two-factor authentication for every account holder, the Owner on FIDO2 |
| Python packages | `cryptography` (the Vault), `reportlab` (invoices and quotes) |
| Container and address | `[client-name]-subs` at the client's own domain |

Scheduled tasks, in addition to those every App 3 holds:

| Task | Schedule (UTC) | Feature |
|---|---|---|
| Demo reset: empties every table and reloads the sample data; acts only in a demo instance | Daily at 00:30 | G-14 |
| Email archive: bodies older than 90 days moved to R2, the row kept as an index | Daily at 03:30 | G-18 |
| Grace period: pauses each membership `past_due` longer than `membership_grace_days` | Daily at 04:00 | SUB-02 |
| Manual-route renewals: creates each period's invoice and `membership_charges` row | Daily at 04:15 | SUB-02 |
| Overdue invoices: marks each overdue invoice and sends its reminder | Daily at 04:45 | G-32 |
| Exchange rates: other currencies recalculated at the official rate | Daily at 05:00 | G-34 |
| Booking reminders: email at 24 hours and 1 hour before each confirmed booking | Every 15 minutes | G-31 |
| Email sequences and broadcasts: sends each due sequence step and scheduled broadcast | Every 15 minutes | G-19 |
| Automation: runs each due automation rule and task reminder | Every 15 minutes | G-21 |

---

## 3. Data Isolation

- Each client instance is a separate App Server with a separate database. `app_tables` always resolves to the current client's data. Cross-client access is architecturally impossible.
- No table carries a client or workspace column.
- `master_template` holds no client data. All state lives in the client's own database, the client's own R2 bucket and the client's own Stripe and Easyship accounts.
- Each client's database has its own database user, which can reach that database only.

---

## 4. Hosting and Capacity (G-11)

- Each client instance runs in its own container (1 GiB memory) on a Mybizz Hetzner application server, with its own database in Mybizz's Ubicloud service, as [[[default:specifications-global/spec-client-instance-hosting]]](C:/dev/project-library-global/specifications-global/spec-client-instance-hosting.md) sets out, sharing servers and the database service with the instances of every other Mybizz platform application.
- The Enterprise plan runs the client's instance alone on a dedicated application server.
- Usage reporting, automatic resizing, fair-use limits and notifications are those of every Mybizz platform application ([[[default:adr-global/adr-automatic-resizing]]](C:/dev/project-library-global/adr-global/adr-automatic-resizing.md), [[[default:adr-global/adr-fair-use-limits]]](C:/dev/project-library-global/adr-global/adr-fair-use-limits.md)). Each instance also reports its active member count and its last renewal processed.
- Heavy jobs run as background tasks: imports, exports, backups, AI generation, briefings, campaign sending, inbound email processing, renewal box orders and manual-route renewal invoices.

---

## 5. Provisioning and Registration (G-03, G-12)

1. The client registers on mybizz.live and pays through Paddle checkout. App 5 creates the client record and the client reference number. As part of registration, the client opens a free Cloudflare account in the client's own name, switches R2 on, adds the client's domain to Cloudflare DNS, and invites Mybizz's Cloudflare user as a member with the roles Cloudflare R2 Admin and DNS.
2. App 5's New client action creates the client's database and database user, the instance's `encryption_key`, Bearer token and container `[client-name]-subs` from the current release image; the App Server builds the client's tables.
3. App 5 accepts the client's Cloudflare invitation, creates the client's R2 bucket and a token for that bucket only, creates the client's Amazon SES tenant, domain identity, receipt rule and scoped AWS keys, and writes every key into the instance's Vault.
4. App 5 loads the sample data for the client's trade (section 14).
5. The client completes the onboarding wizard (G-03). Its payment gateway step stores the client's Stripe restricted key, with the Mybizz-Subs permissions of [[[default:docs-platform/stripe-config]]](C:/dev/project-library-global/docs-platform/stripe-config.md) (products and prices, subscriptions, invoices, customer portal), and registers the subscription and invoice webhooks. Its domain step has App 5 write the client's DNS records.
6. The client's Easyship API token is entered in Settings when the client first sells a box plan or posts an order (G-42); it is held in the Vault.

Procedure detail: [[[default:specifications-global/spec-client-activation-runbook]]](C:/dev/project-library-global/specifications-global/spec-client-activation-runbook.md).

---

## 6. Development Workflow

- Mybizz-Subs is built after Mybizz-Shop, by the build method of `mybizz-suite-design.md` section 3.1. App 1 starts from a copy of Mybizz-CS's App 1 code for the common part, the selling module and the booking engine, and from Mybizz-Shop's code for shipping (G-42). No code is shared at runtime.
- The Mybizz-CS features that Mybizz-Subs does not use (CS-01 to CS-05) are removed from the copy; the Mybizz-Subs features (SUB-01 to SUB-04) are added.
- Agents work in the local copy of App 1; the developer pushes to GitHub; Anvil syncs from GitHub.
- Changes made in the Anvil Designer are pulled into the local copy before any agent edits code.
- Server functions for a feature are written first; then `mb-form-builder` builds the feature's forms from the approved screen requirements; then the Anvil agent wires the forms to the server functions.
- This workflow applies to App 1 only (section 2).

---

## 7. Package Structure

Feature-based organisation, the packages of Mybizz-CS without its own features, plus the selling module, shipping and the Mybizz-Subs packages.

```
client_code/
  analytics/      auth/           blog/           bookings/
  components/     crm/            dashboard/      invoices/
  landing_pages/  layouts/        onboarding/     public_pages/
  settings/       shared/         reviews/        portal/
  ai/             support/        inbox/          sales/
  accounts/       selling/        shipping/
  plans/          memberships/    member_access/

server_code/
  server_analytics/  server_auth/       server_blog/       server_bookings/
  server_customers/  server_dashboard/  server_marketing/  server_payments/
  server_settings/   server_shared/     server_reviews/    server_automation/
  server_ai/         server_storage/    server_inbox/      server_support/
  server_management/ server_sales/      server_accounts/   server_selling/
  server_shipping/   server_plans/      server_memberships/ server_access/
```

- `plans/` and `server_plans/` hold SUB-01: plans, box contents and the Stripe product and price for each plan.
- `memberships/` and `server_memberships/` hold SUB-02: joining, the Stripe Billing webhooks, renewals, pauses, plan changes, cancellations and the manual payment route.
- `member_access/` and `server_access/` hold SUB-03: the access check, members-only content, courses, the membership card and check-in.
- `server_payments/` holds invoices, payments, refunds and the Stripe gateway, as in Mybizz-CS; `server_memberships/` calls it and never calls Stripe for payments of its own outside Stripe Billing.
- `selling/` and `server_selling/` hold the selling module (G-38 to G-41); `shipping/` and `server_shipping/` hold Easyship (G-42).
- `shared/translations/` holds one phrase file per app language (G-06).

---

## 8. Module Architecture

The three-tier module pattern (forms, client modules, server modules, pure logic modules) is defined in [[[default:specifications-global/spec-anvil-platform-standards]]](C:/dev/project-library-global/specifications-global/spec-anvil-platform-standards.md) section 3. Every server function checks the signed-in user's role before doing anything; every customer-portal function filters to the signed-in member's own records.

---

## 9. Navigation

Native M3 layouts (`NavigationRailLayout` / `NavigationDrawerLayout`) with `NavigationLink` items and lambda click handlers, as in every Mybizz platform application ([[[default:specifications-global/spec-ui-standards]]](C:/dev/project-library-global/specifications-global/spec-ui-standards.md) section 9). Public website pages use the Anvil Routing dependency.

### AdminLayout navigation
```
Dashboard                          (always)
Inbox                              (every team member; unread count)
▼ Members
  Members                          (always)
  Plans                            (Owner / Manager)
  Check-in                         (always)
  Overdue                          (always)
▼ Classes & Sales
  Timetable                        (always)
  Bookings                         (always)
  Services                         (always)
  Products                         (always)
  Orders                           (always)
  Shipments                        (box plans or posted orders in use)
  Deals                            (always)
  Quotes                           (always)
▼ Customers & Marketing
  Contacts                         (always)
  Companies                        (always)
  Campaigns                        (marketing_enabled)
  Broadcasts                       (marketing_enabled)
  Segments                         (marketing_enabled)
  Tasks                            (always)
  Automations                      (marketing_enabled)
  Reviews                          (always)
▼ Content & Website
  Member content                   (always)
  Courses                          (always)
  Blog                             (blog_enabled)
  Pages                            (always)
  Landing Pages                    (always)
  Media                            (always)
▼ Finance & Reports
  Invoices                         (always)
  Payments                         (always)
  Expenses                         (always)
  Accounts                         (always)
  Reports                          (always)
  Analytics                        (always)
Settings                           (Owner / Manager only)
Vault                              (Owner only)
Help                               (every team member)
[Sign out — bottom of sidebar, all roles]
```

### CustomerLayout navigation
```
My Dashboard                       (always)
My Membership                      (always)
Membership Card                    (an active membership)
My Bookings                        (the plan includes bookings)
My Content                         (the plan includes content)
My Orders                          (always)
My Invoices                        (always)
My Reviews                         (always)
Account                            (always)
[Sign out — bottom of sidebar]
```

---

## 10. Startup and Authentication Routing

- The startup form is `auth.LoginForm`. Its `__init__` checks authentication and routes before `init_components()`: a team member → `DashboardForm` in AdminLayout; a customer → the customer portal in CustomerLayout; not signed in → the sign-in form. `open_form()` in `__init__` is always followed by `return`.
- Anvil Users service: email and password; two-factor authentication for every account holder, the Owner on FIDO2 ([[[default:specifications-global/spec-security]]](C:/dev/project-library-global/specifications-global/spec-security.md)).
- A visitor who joins a plan receives an emailed link to set the portal password; no password is ever sent by email.

---

## 11. Global Features

Every global feature is built to its one design in `project-library-global`, in the form the features matrix gives Mybizz-Subs, starting from Mybizz-CS's proven code (section 6). The table states where Mybizz-Subs's form differs from Mybizz-CS's.

| No. | Feature | Mybizz-Subs form |
|---|---|---|
| G-01 | Accounts, roles and sign-in | As Mybizz-CS. |
| G-02 | The Vault | As Mybizz-CS; also holds the Easyship API token. |
| G-03 | Registration, onboarding and setup wizard | As Mybizz-CS; the contact import also maps existing members to a plan, created as memberships on the `manual` route until each member joins on Stripe. |
| G-04 | Settings hub | As Mybizz-CS, plus a Memberships tab (grace period, membership numbering, Direct Debit on or off) and a Shipping tab (Easyship token, parcel defaults). |
| G-05 | Dashboard and analytics | As Mybizz-CS, with the membership metrics of section 12.5. |
| G-06 | Ease of use, help and language | As Mybizz-CS. |
| G-07 | Help, support tickets and feedback | As Mybizz-CS. |
| G-08 | Data, backups and history | As Mybizz-CS; Stripe Billing and Easyship webhook payloads are written to R2 like every other. |
| G-09 | Security and compliance | As Mybizz-CS. |
| G-10 | Design system | As Mybizz-CS. |
| G-11 | Hosting | Section 4. |
| G-12 | Mybizz management app | Section 1 (App 5) and section 5. |
| G-13 | Plan, billing and referrals | As Mybizz-CS. |
| G-14 | Demo and trial | As Mybizz-CS, with Mybizz-Subs sample data; joining a plan runs on Stripe Billing in Stripe's test mode. |
| G-15 | Sample data | Section 14. |
| G-16 | CRM | As Mybizz-CS; the timeline also shows membership events, charges and check-ins. Members are contacts with status Customer. |
| G-17 | Sales pipeline, companies and quotes | As Mybizz-CS. |
| G-18 | Email | As Mybizz-CS (domain mailboxes and team inbox). |
| G-19 | Marketing email | As Mybizz-CS; membership status is a segment condition. |
| G-20 | Lead capture | As Mybizz-CS; the funnel's last step is a plan's Join page. |
| G-21 | Tasks and automation | As Mybizz-CS; membership events are triggers (section 12.5). |
| G-22 | AI layer and assists | As Mybizz-CS: Mybizz's keys through App 5. The service-description assist writes plan and product descriptions; the sentiment and booking-insight assists read members and classes. |
| G-23 | WhatsUp voice | As Mybizz-CS; voice queries and the briefing include renewals, overdue members and today's classes. |
| G-24 | Reviews and testimonials | As Mybizz-CS; the review request goes to a member after the first month and after a completed class. |
| G-25 | Customer portal | Section 9 (CustomerLayout) and section 12.3. |
| G-26 | Clause Builder | As Mybizz-CS; joining a plan is an acceptance point. |
| G-27 | Public website | As Mybizz-CS, with the layouts of SUB-04. |
| G-28 | Landing pages | As Mybizz-CS; a landing page may carry a plan's Join button. |
| G-29 | Visual and media presentation | As Mybizz-CS. |
| G-30 | Blog and content | As Mybizz-CS; a post may be members-only (SUB-03). |
| G-31 | Booking and scheduling | The reduced form of section 12.6. |
| G-32 | Invoicing and payments | As Mybizz-CS, for every sale except a `stripe`-route membership charge, which Stripe Billing invoices (section 12.2). |
| G-33 | Tax by Stripe Tax Basic | As Mybizz-CS; Stripe Billing calculates the tax of each membership charge with automatic tax. |
| G-34 | System and display currencies | As Mybizz-CS; each plan's Stripe price is in the system currency and carries a currency option for each other currency the website charges in. |
| G-35 | Built-in accounts | As Mybizz-CS; membership charges enter the books under Stripe's invoice number. |
| G-36 | Stripe disputes | As Mybizz-CS. |
| G-37 | Consumer protection rule sets | As Mybizz-CS; a plan's notice period and minimum term are checked against the member's country's rule set at joining. |
| G-38 to G-41 | Selling module | As Mybizz-CS; a plan's `product_discount_percent` applies to a member's product orders. |
| G-42 | Shipping by Easyship | As Mybizz-Shop, for box orders and posted product orders (section 12.7). |

---

## 12. Mybizz-Subs Feature Architecture

Tables and fields are in `authoritative-schema.md` section 27 and the tables of `mb-2-subs-schema-scope.md`.

### 12.1 SUB-01 Membership plans
- `membership_plans`: kind `membership`, `box` or `retainer`; price per billing interval excluding tax; joining fee, introductory price and periods, minimum term, notice days, allowances, product discount, Direct Debit flag, tax code; status `draft` / `on_sale` / `retired`.
- Putting a plan on sale creates its Stripe Product and Price (`stripe-reference.md` 3.5 step 1). A price change creates a new Stripe Price; existing members move to it only when a team member chooses, with notice to each member.
- A retired plan accepts no new members; its memberships continue.
- `box_contents` holds the variants and quantities of each period's box for a `box` plan; the plan's Box contents screen sets the contents per period.
- Public address `/join/{slug}` shows the plan and its Join button; the pricing page lists every plan on sale in `sort_order`.

### 12.2 SUB-02 Recurring billing
- **Joining (`stripe` route):** the Join button creates a Stripe Checkout Session in subscription mode with automatic tax, the plan's price, the joining fee as a one-off item, the introductory periods as a trial or coupon, card and, where `direct_debit_allowed`, the Direct Debit method of the client's country. The Terms and Privacy Policy acceptance is recorded (G-26) before Checkout opens.
- **Webhooks:** `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid` and `invoice.payment_failed`, verified by signature, recorded in `webhook_log` and applied once by Stripe event id, as `stripe-reference.md` 3.5 and `stripe-config.md` set out.
- **On `invoice.paid`:** the period's `membership_charges` row is written with Stripe's invoice id and number, the payment is written to `payments` with Stripe's fee, the membership becomes `active` and its period dates follow Stripe's, and a `membership_events` row `joined` or `renewed` is written.
- **On `invoice.payment_failed`:** the membership becomes `past_due`, the member is emailed the card-update link, a task is created for the team (G-21), and a `payment_failed` event is written. Stripe retries the payment. A later `invoice.paid` writes `payment_recovered`.
- **Grace period:** a scheduled task each night pauses every membership `past_due` for longer than the `config` value `membership_grace_days`, pausing its Stripe subscription's collection; access pauses with it.
- **Changes by team members:** upgrade, downgrade, pause, resume and cancel call the Stripe API on the member's subscription; Stripe prorates plan changes; the webhook that follows updates the membership. A pause sets `paused_from` and `paused_until`.
- **Cancellation by the member:** the portal's Cancel button opens the Stripe customer portal session (`POST /v1/billing_portal/sessions`) configured to cancel at the period end after the plan's notice; the membership becomes `cancelling` with `ends_on`, then `ended`. A cancellation can be withdrawn before `ends_on`.
- **`manual` route:** for a member paying by bank transfer or cash, a scheduled task creates each period's Mybizz invoice (G-32) with the client's invoice terms and writes the `membership_charges` row linked to it; a team member records the payment; an unpaid invoice past its terms and the grace period pauses the membership.
- **Numbering:** `MB-{year}-{sequence}`, from the `config` value `membership_sequence`.
- **History:** every change writes a `membership_events` row with its actor; memberships are never deleted (Hard Rule 6).

### 12.3 SUB-03 Member access
- One server function, `access_service.can_access(contact, item)`, decides every access: the contact has a membership in status `active` or `cancelling` on a plan named in the item's `member_content.plan_ids`. It runs on the server at every request (Hard Rule 4); the client side only hides what the server refuses.
- Members-only pages, blog posts, files and courses are each a `member_content` row. A non-member sees the item's title and the plans that include it, each with its Join button.
- Courses: `courses`, `course_lessons` (each lesson a page with text and video) and `lesson_progress`; a member marks a lesson complete, and the course shows the member's progress.
- Membership card: the portal shows a QR code holding the membership's `card_token`. The Check-in screen reads the code with the device camera, looks up the membership, shows the member's name, plan and status, and writes a `member_checkins` row; a booked class for that member today is marked attended. A team member can also check a member in by name.
- A paused, past-due-beyond-grace or ended membership fails the access check and the check-in shows its status in words and colour.

### 12.4 SUB-04 Website layouts
- Homepage layouts Studio, Club, Community and Retainer, composed from the common website sections (G-27); a layout is a section order and visibility set.
- A Pricing section, listing the plans on sale with a Join button each, and a Timetable section, listing the week's classes with places left, are added to the common sections and are available on any page.

### 12.5 Membership metrics and automation
- The nightly summary task adds to `daily_summary` the active, new, paused and ended members, overdue members, failed and recovered payments, and monthly recurring revenue (the sum of active memberships' prices converted to a monthly amount, in the system currency).
- Automation triggers (G-21): `membership_joined`, `membership_payment_failed`, `membership_recovered`, `membership_paused`, `membership_cancel_requested`, `membership_ended`. Ready-made rules: a welcome sequence on joining, a task on a failed payment, and a win-back sequence 30 days after a membership ends.

### 12.6 G-31 Booking, Mybizz-Subs form
- The one Mybizz booking engine, on `services`, `resources`, `group_sessions`, `availability_rules`, `availability_exceptions`, `bookings`, `recurring_series` and `calendar_connections`.
- Classes are group sessions with a place limit, usually recurring; the timetable shows classes by week.
- A member books in the customer portal. The server counts the member's bookings in the current membership period against the plan's `booking_allowance` (empty = unlimited) and one-to-one sessions against `one_to_one_allowance`; within the allowance the booking costs nothing further. Beyond it, or for a non-member, the service's price is paid by Stripe Checkout (G-32).
- One-to-one appointments, rooms and equipment, reminders, cancellation and the optional Google Calendar busy-time sync are as in Mybizz-CS.
- Not used: meeting at the customer's location, deposits and pay-on-the-day for members; packages (CS-03), orders for delivered work (CS-02) and time tracking (CS-04).

### 12.7 G-42 Shipping for subscription boxes
- For each `box` membership paid for a period (on `invoice.paid`, or on the manual-route payment), a background task creates a `shop_orders` row with channel `online`, payment status `paid`, the period's `box_contents` as order items at no further charge, and the membership's `delivery_address`, and links it from the period's `membership_charges.order_id`; that link is what marks the order as a box order. Stock is reserved at once (G-39).
- The team packs the order, buys the label through Easyship from the order and prints it; Easyship's tracking webhooks update the shipment; the member receives the tracking link by email and sees the parcel in My Orders.
- A box whose stock is short raises a task and holds the order until stock arrives.
- Product orders a member places for delivery are shipped the same way, with the courier rate charged at Checkout.

---

## 13. Technical Stack

| Layer | Technology |
|---|---|
| Platform | Anvil.works for Apps 1, 2, 3 and 5; Anvil App Server on Mybizz's Hetzner servers for App 4 |
| UI | `m3-custom-theme` (package `m3`) |
| Public routing | Anvil Routing |
| Database | Anvil Data Tables on PostgreSQL in Mybizz's Ubicloud service, one database per client |
| Authentication | Anvil Users service, role checks by custom decorators |
| Payments | Stripe Payments and Stripe Billing on the client's own Stripe account; Stripe Tax Basic |
| Shipping | Easyship, on the client's own Easyship account |
| Email | Amazon SES (sending, receiving, tracking), one tenant per client |
| AI text | The Mybizz AI layer, on Mybizz's keys through App 5 |
| Speech | Groq Whisper (speech to text); browser SpeechSynthesis and Groq speech (text to speech), through App 5 |
| Storage, backups, history | Cloudflare R2 in the client's own account |
| Client billing | Paddle, through App 5 |
| DNS | Cloudflare (the client's domain and mybizz.live) |

---

## 14. Sample Data (G-15)

- Provisioning loads three months of sample data for the client's trade, in the client's system currency and app language: plans, members on every status, membership events and charges, classes and bookings, check-ins, a course with progress, products and box orders.
- Sample memberships use the `manual` route and never reach Stripe; sample contacts use `example.com` addresses. The email, reminder, renewal, campaign, payment and shipping services and the accounts export skip every sample record.
- Every sample row is recorded in `sample_rows`; the banner, the Clear sample data button and the clearing task are as in Mybizz-CS.

---

## 15. Platform Constraints

The constraints of every Mybizz Anvil application apply ([[[default:adr-global/adr-anvil-platform-constraints]]](C:/dev/project-library-global/adr-global/adr-anvil-platform-constraints.md)). For Mybizz-Subs:

- Money, access and membership logic run in server modules only.
- Renewal work (box orders, manual-route invoices, the grace-period check) runs in scheduled tasks and background tasks, never on page load.
- Every HTTP endpoint of a client instance checks a signature or a token before acting; Stripe and Easyship webhooks are handled once by event id.
- Real-time screens (check-in, timetable places) refresh by client-side timer polling.
