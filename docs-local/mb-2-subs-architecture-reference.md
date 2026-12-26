---
title: "mb-2-subs-architecture-reference"
updated: "2026-12-26"
doc-id: "mb-a61f64ec"
---
# Mybizz-Subs — Architecture Reference

## 0. Authority

This document is the build standard for the architecture of Mybizz-Subs. Agents build from this document. Where `mb-2-subs-concept.md` or `mb-2-subs-architecture-explainer.md` differs from this document on a technical fact, this document is correct. Where this document differs from `mb-2-subs-concept.md` on intent (what the product does, for whom, under which rules), the concept is correct and this document is corrected.

Every feature carries the number it has in the suite feature register, `project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md`. Detail that has its own home is linked, not repeated:

| Subject | Home |
|---|---|
| Suite rules, build method, common design rules | [[[default:docs-platform/project-suite-scope/mybizz-suite-design]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-suite-design.md) |
| Which global features Mybizz-Subs uses, and in what form | [[[default:docs-platform/project-suite-scope/mybizz-feature-register]]](C:/dev/project-library-global/docs-platform/project-suite-scope/mybizz-feature-register.md) |
| Data tables and fields | [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md) (the suite rules); each table is in its feature's `schema.md` |
| Stripe, Stripe Billing and Stripe Tax | [[[default:docs-platform/stripe-reference]]](C:/dev/project-library-global/docs-platform/stripe-reference.md), [[[default:docs-platform/stripe-config]]](C:/dev/project-library-global/docs-platform/stripe-config.md) |
| Roles and access | [[[default:specifications-global/spec-security-architecture]]](C:/dev/project-library-global/specifications-global/spec-security-architecture.md) |
| The Vault | [[[default:shared-features/shared-f-002/specification]]](C:/dev/project-library-global/shared-features/shared-f-002/specification.md) |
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
| Mgmt | Mybizz management app, shared by every project | `mb-5-mgmt` | Mybizz's Anvil account | the Mybizz management app's address |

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
- Updated through the release image: Mgmt's Release action moves every client instance to each new release.
- The test client instance is a client instance of its own, holding test data only.
- Clients never have access to the container, the database, the server or any source code.

### App 5 — Mybizz management app
- One management app serves every Mybizz business. For Mybizz-Subs it registers clients, provisions, releases to, suspends and removes client instances, receives Paddle notifications, routes AI and voice requests, receives Help tickets and shows each client's health (f-012).
- Communicates with client instances through HTTP endpoints secured with a per-client Bearer token ([[[default:specifications-global/spec-api-specification]]](C:/dev/project-library-global/specifications-global/spec-api-specification.md)).
- Holds client-level records only. Mybizz does not copy a client's member or customer data into Mgmt.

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
| Tables applied | the tables of the features and parts the feature register gives it, each in its feature's `schema.md` |
| Startup form | `auth.LoginForm` in `master_template` |
| Anvil dependencies | `master_template`; through it, `m3` and Anvil Routing |
| Users service settings | f-001 |
| Python packages | `pyotp` (the Vault code), `reportlab` (invoices and quotes) |
| Container and address | `[client-name]-subs` at the client's own domain |

Scheduled tasks, in addition to those every App 3 holds:

| Task | Schedule (UTC) | Feature |
|---|---|---|
| Demo reset: as [[[default:shared-features/shared-f-014/specification]]](C:/dev/project-library-global/shared-features/shared-f-014/specification.md) section 1.3 | Daily at 00:30 | f-014 |
| Grace period: pauses each membership `past_due` longer than `membership_grace_days` | Hourly in UTC, once per local date | f-051 |
| Manual-route renewals: creates each period's invoice and `membership_charges` row | Hourly in UTC, once per local date | f-051 |
| Scheduled plan prices: moves each subscription to the plan's new Stripe price from its next renewal | Hourly in UTC, once per local date | f-051 |
| Overdue invoices: marks each overdue invoice and sends its reminder | Hourly in UTC, once per local date | f-032 |
| Exchange rates fetched when published; storefront prices in other currencies recalculated at the official rate | Hourly in UTC; prices once per local date | f-034 |
| Booking reminders: email, and the front desk channel the booking came from, at 24 hours and 1 hour before each confirmed booking | Every 15 minutes | f-031 |
| Stock holds: `release_expired_stock_holds` releases each stock hold past its checkout's expiry | Every 5 minutes | f-039 |
| Email sequences and broadcasts: sends each due sequence step and scheduled broadcast | Every 15 minutes | f-019 |
| Automation: runs each due automation rule and task reminder | Every 15 minutes | f-021 |
| Unpaid holds: `release_expired_holds` cancels each booking whose payment hold has expired | Every 5 minutes | f-031 |
| Calendar watches: `renew_calendar_watches` renews each team member's Google Calendar watch | Daily | f-031 |
| Quote expiry: `expire_quotes` | Hourly | f-017 |
| Review requests: `send_review_requests` | Hourly | f-024 |
| Blog: `publish_scheduled_posts` | Every 15 minutes | f-030 |
| Stripe status: `refresh_stripe_status` | Daily | f-032 |
| Stripe events: `retry_stripe_events` | Every 5 minutes | f-032 |
| Tax: `refresh_tax_display` (once per local date) and `refresh_tax_numbers` | Hourly | f-033 |
| Disputes: `remind_disputes` | Hourly | f-036 |
| Subscription notices: `send_subscription_notices` | Hourly | f-037 |
| Downloads: `release_downloads` | Hourly | f-041 |
| Shipment tracking: `check_tracking` | Daily at 05:30 | f-042 |
| Courier events: `retry_easyship_events` | Every 5 minutes | f-042 |
| Lead follow-up: `run_followups` | Hourly | f-021 |
| Device check: `check_sms_device` | Every 15 minutes | f-047 |

---

## 3. Data Isolation

- Each client instance is a separate App Server with a separate database. `app_tables` always resolves to the current client's data. Cross-client access is architecturally impossible.
- No table carries a client or workspace column.
- `master_template` holds no client data. All state lives in the client's own database, the client's own R2 bucket and the client's own Stripe and Easyship accounts.
- Each client's database has its own database user, which can reach that database only.

---

## 4. Hosting and Capacity (f-011)

- Hosting, capacity, resizing, fair use and the Enterprise plan: [[[default:shared-features/shared-f-011/scope]]](C:/dev/project-library-global/shared-features/shared-f-011/scope.md). Each instance also reports its active member count and its last renewal processed.
- Heavy jobs run as background tasks: imports, exports, backups, AI generation, briefings, campaign sending, inbound email processing, renewal box orders and manual-route renewal invoices.

---

## 5. Provisioning and Registration (f-003, f-012)

1. The client registers on mybizz.live and pays through Paddle checkout. Mgmt creates the client record and the client reference number. As part of registration, the client opens a free Cloudflare account in the client's own name, switches R2 on, adds the client's domain to Cloudflare DNS, and invites Mybizz's Cloudflare user as a member with the roles Cloudflare R2 Admin and DNS.
2. Mgmt's New client action creates the client's database and database user, the instance's `encryption_key`, Bearer token and container `[client-name]-subs` from the current release image; the App Server builds the client's tables.
3. Mgmt accepts the client's Cloudflare invitation, creates the client's R2 bucket and a token for that bucket only, creates the client's Amazon SES tenant, domain identity, receipt rule and scoped AWS keys, and writes every key into the client's settings file as platform credentials (f-002).
4. The client completes the onboarding wizard (f-003); when the wizard finishes, the instance loads the sample business of the client's trade (section 14). Its payment gateway step stores the client's Stripe restricted key, with the Mybizz-Subs permissions of [[[default:docs-platform/stripe-config]]](C:/dev/project-library-global/docs-platform/stripe-config.md) (products and prices, subscriptions, invoices, customer portal), and registers the subscription and invoice webhooks. Its domain step has Mgmt write the client's DNS records.
5. The client's Easyship API token is entered in Settings when the client first sells a box plan or posts an order (f-042); it is held in the Vault.

Procedure detail: [[[default:specifications-global/spec-client-activation-runbook]]](C:/dev/project-library-global/specifications-global/spec-client-activation-runbook.md).

---

## 6. Development Workflow

- Mybizz-Subs is built in its own App 1, by the build method of `mybizz-suite-design.md` section 3. Every global feature it uses, the selling module, the booking engine and shipping (f-042) included, is built from its one design in `project-library-global`. No design or code is taken from another application.
- The Mybizz-Subs features (f-050 to f-053) are built from this project library.
- Agents work in the local copy of App 1; the developer pushes to GitHub; Anvil syncs from GitHub.
- Changes made in the Anvil Designer are pulled into the local copy before any agent edits code.
- Server functions for a feature are written first; then `mb-form-builder` builds the feature's forms from the approved screen requirements; then Claude Code wires the forms to the server functions, and a helper reviews the wiring.
- This workflow applies to App 1 only (section 2).

---

## 7. Package Structure

Feature-based organisation: the packages of the global features Mybizz-Subs uses, the selling module and shipping included, plus the Mybizz-Subs packages.

```
client_code/
  analytics/      auth/           blog/           bookings/
  components/     crm/            dashboard/      invoices/
  landing_pages/  layouts/        onboarding/     public_pages/
  settings/       shared/         reviews/        portal/
  ai/             support/        inbox/          sales/
  accounts/       products/       inventory/      storefront/
  orders/         shipping/       knowledge/      webchat/
  queue/
  plans/          memberships/    member_access/

server_code/
  server_analytics/  server_auth/       server_blog/       server_bookings/
  server_customers/  server_dashboard/  server_marketing/  server_payments/
  server_settings/   server_shared/     server_reviews/    server_automation/
  server_ai/         server_storage/    server_inbox/      server_support/
  server_management/ server_sales/      server_accounts/   server_selling/
  server_shipping/   server_plans/      server_memberships/ server_access/
  server_knowledge/  server_webchat/    server_channels/   server_pipeline/
```

- `plans/` and `server_plans/` hold f-050: plans, box contents and the Stripe product and price for each plan.
- `memberships/` and `server_memberships/` hold f-051: joining, the Stripe Billing webhooks, renewals, pauses, plan changes, cancellations and the manual payment route.
- `member_access/` and `server_access/` hold f-052: the access check, members-only content, courses, the membership card and check-in.
- `server_payments/` holds invoices, payments, refunds and the Stripe gateway, as the global design of f-032 sets out; `server_memberships/` calls it and never calls Stripe for payments of its own outside Stripe Billing.
- `products/`, `inventory/`, `orders/`, `storefront/` and `server_selling/` hold the selling module (f-038 to f-041); `shipping/` and `server_shipping/` hold Easyship (f-042).
- `shared/translations/` holds one phrase file per app language (f-006).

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
  New order                        (always)
  Collections                      (always)
  Shipments                        (box plans or posted orders in use)
  Pipeline                         (always)
  Quotes                           (always)
▼ Customers & Marketing
  Contacts                         (always)
  Companies                        (always)
  Campaigns                        (marketing_enabled)
  Broadcasts                       (marketing_enabled)
  Segments                         (marketing_enabled)
  Capture forms                    (Owner / Manager)
  Knowledge                        (always)
  Tasks                            (always)
  Automations                      (marketing_enabled)
  Reviews                          (always)
▼ Content & Website
  Member content                   (always; Owner, Manager)
  Courses                          (always; Owner, Manager)
  Blog                             (blog_enabled)
  Pages                            (always)
  Landing Pages                    (always)
  Media                            (always)
▼ Finance & Reports
  Invoices                         (always)
  Payments                         (always)
  Disputes                         (Owner / Manager)
  Expenses                         (always)
  Accounts                         (always)
  Reports                          (always)
  Analytics                        (always)
Settings                           (Owner / Manager only)
Vault                              (Owner only; the Vault tab of Settings)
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
Withdraw                           (clients with EU consumers)
Account                            (always)
[Sign out — bottom of sidebar]
```

---

## 10. Startup and Authentication Routing

- The startup form is `auth.LoginForm`. Its `__init__` checks authentication and routes before `init_components()`: a team member → `DashboardForm` in AdminLayout; a customer → the customer portal in CustomerLayout; not signed in → the sign-in form. `open_form()` in `__init__` is always followed by `return`.
- Anvil Users service: f-001 ([[[default:shared-features/shared-f-001/specification]]](C:/dev/project-library-global/shared-features/shared-f-001/specification.md)).
- A visitor who joins a plan receives an emailed link to set the portal password (f-001).

---

## 11. Global Features

Every global feature is built to its one design in `project-library-global`, in the parts the feature register gives Mybizz-Subs. The table states the Mybizz-Subs form of each; "As designed" means the global design with no variation.

| No. | Feature | Mybizz-Subs form |
|---|---|---|
| f-001 | Accounts, roles and sign-in | As designed. |
| f-002 | The Vault | As designed; also holds the Easyship API token. |
| f-003 | Registration, onboarding and setup wizard | As designed; the contact import also maps existing members to a plan, created as memberships on the `manual` route until each member joins on Stripe. |
| f-004 | Settings hub and business profile | As designed; the `mb-2-subs` tabs, including Memberships and Shipping, are in [[[default:shared-features/shared-f-004/specification]]](C:/dev/project-library-global/shared-features/shared-f-004/specification.md) section 1.2. |
| f-005 | Dashboard and analytics | As designed, with the membership metrics of section 12.5. |
| f-006 | Ease of use, help and language | As designed. |
| f-007 | Help, support tickets and feedback | As designed. |
| f-008 | Data, backups and history | As designed; Stripe Billing and Easyship webhook payloads are written to R2 like every other. |
| f-009 | Security and compliance | As designed. |
| f-010 | Design system | As designed. |
| f-011 | Hosting | Section 4. |
| f-012 | Mybizz management app | Section 1 (Mgmt) and section 5. |
| f-013 | Plan, billing and referrals | As designed. |
| f-014 | Demo and trial | As designed, with Mybizz-Subs sample data; joining a plan runs on Stripe Billing in Stripe's test mode. |
| f-015 | Sample data | Section 14. |
| f-016 | CRM | As designed; the timeline also shows membership events, charges and check-ins. Members are contacts with status Customer. |
| f-017 | Sales pipeline, companies and quotes | As designed. |
| f-018 | Email | As designed (domain mailboxes and team inbox). |
| f-019 | Marketing email | As designed; membership status is a segment condition. |
| f-020 | Lead capture | As designed; the funnel's last step is a plan's Join page. |
| f-021 | Tasks and automation | As designed; membership events are triggers (section 12.5). |
| f-022 | AI layer and assists | As designed: Mybizz's keys through Mgmt. The service-description assist writes plan descriptions and the product-description assist writes product descriptions; the sentiment and booking-insight assists read members and classes. |
| f-023 | WhatsUp voice | As designed; Mybizz-Subs registers voice questions and briefing lines for renewals, overdue members and today's classes (f-023 specification 1.4, 1.7). |
| f-024 | Reviews and testimonials | As designed; Mybizz-Subs registers its review triggers, a completed class and 30 days after a membership starts (f-024 specification 1.1 step 1). |
| f-025 | Customer portal | As designed; Mybizz-Subs's own sections are those of section 9 (CustomerLayout navigation). |
| f-026 | Clause Builder | As designed; joining a plan is an acceptance point. |
| f-027 | Public website | As designed, with the layouts of f-053. |
| f-028 | Landing pages | As designed; a landing page may carry a plan's Join button. |
| f-029 | Visual and media presentation | As designed. |
| f-030 | Blog and content | As designed; a post may be members-only (f-052). |
| f-031 | Booking and scheduling | The reduced form of section 12.6. |
| f-032 | Invoicing and payments | As designed, for every sale except a `stripe`-route membership charge, which Stripe Billing invoices (section 12.2). |
| f-033 | Tax by Stripe Tax Basic | As designed; Stripe Billing calculates the tax of each membership charge with automatic tax. |
| f-034 | System and display currencies | As designed; each plan's Stripe price is in the system currency and carries a currency option for each other currency the website charges in. |
| f-035 | Built-in accounts | As designed; membership charges enter the books under Stripe's invoice number. |
| f-036 | Stripe disputes | As designed. |
| f-037 | Consumer protection rule sets | As designed; a plan's notice period and minimum term are checked against the member's country's rule set at joining. |
| f-038 to f-041 | Selling module | As designed; a plan's `product_discount_percent` applies to a member's product orders. |
| f-042 | Shipping by Easyship | As designed, for box orders and posted product orders (section 12.7). |
| f-043 to f-049 | Front desk: knowledge, webchat with voice, WhatsApp, SMS, enquiry handling, approval modes and the action queue | As designed, with AI on Mybizz's keys (f-022.1). |

---

## 12. Mybizz-Subs Feature Architecture

The specifications of Mybizz-Subs's own features, f-050 to f-053, are in their feature folders, `features/mb-2-subs-f-nnn/specification.md`.

Each feature's tables are in the `schema.md` of its feature folder.

### 12.5 Membership metrics and automation
- Membership figures are written to `membership_summary` (`mb-2-subs-f-051` schema) through f-005's summary task; their cards and alert are in [[[default:shared-features/shared-f-005/specification]]](C:/dev/project-library-global/shared-features/shared-f-005/specification.md) sections 1.2 and 1.3.
- Membership business events (f-021 specification 1.3): `membership_joined`, `membership_payment_failed`, `membership_recovered`, `membership_paused`, `membership_cancel_requested`, `membership_ended`. The welcome and win-back sequences are f-019's ready-made sequences; the task on a failed payment is created by `mb-2-subs-f-051`.

### 12.6 f-031 Booking, Mybizz-Subs form
- The one Mybizz booking engine ([[[default:shared-features/shared-f-031/scope]]](C:/dev/project-library-global/shared-features/shared-f-031/scope.md)), parts f-031.1 to f-031.5 (payment in full only), on `services`, `resources`, `group_sessions`, `availability_rules`, `availability_exceptions`, `bookings` and `calendar_connections`.
- Classes are group sessions with a place limit, usually created as a weekly series; the timetable shows classes by week.
- A member books in the customer portal. The server counts the member's bookings in the current membership period against the plan's `booking_allowance` (empty = unlimited) and one-to-one sessions against `one_to_one_allowance`, through f-031's price rule (f-031 specification 1.10); within the allowance the booking costs nothing further. Beyond it, or for a non-member, the service's price is paid by Stripe Checkout (f-032).
- One-to-one appointments, rooms and equipment, reminders, cancellation and the optional Google Calendar busy-time sync follow the global design of f-031.
- Not used: meeting at the customer's location, deposits and pay-on-the-day for members; packages (f-056), orders for delivered work (f-055) and time tracking (f-057).

### 12.7 f-042 Shipping for subscription boxes
- For each `box` membership paid for a period (on `invoice.paid`, or on the manual-route payment), a background task creates a `sales_orders` row with channel `online`, payment status `paid`, the period's `box_contents` as order items at no further charge, and the membership's `delivery_address`, and links it from the period's `membership_charges.order_id`; that link is what marks the order as a box order. Stock is reserved at once (f-039).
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
| AI text | The Mybizz AI layer, on Mybizz's keys through Mgmt |
| Speech | Groq Whisper (speech to text) and Amazon Polly in the listener's language (text to speech), through Mgmt; browser SpeechSynthesis in the same language if Polly does not answer |
| Storage, backups, history | Cloudflare R2 in the client's own account |
| Client billing | Paddle, through Mgmt |
| DNS | Cloudflare (the client's domain and mybizz.live) |

---

## 14. Sample Data (f-015)

Designed in [[[default:shared-features/shared-f-015/scope]]](C:/dev/project-library-global/shared-features/shared-f-015/scope.md). Mybizz-Subs has one sample business per trade group (decision 29): fitness studio, club or association, online community and courses, subscription box, and retainer service; the demo app uses the fitness studio. Each holds three months of plans, members on every status, membership events and charges, classes and bookings, check-ins, a course with progress, products and box orders. Sample memberships use the `manual` route and never reach Stripe.

---

## 15. Platform Constraints

The constraints of every Mybizz Anvil application apply ([[[default:adr-global/adr-anvil-platform-constraints]]](C:/dev/project-library-global/adr-global/adr-anvil-platform-constraints.md)). For Mybizz-Subs:

- Money, access and membership logic run in server modules only.
- Renewal work (box orders, manual-route invoices, the grace-period check) runs in scheduled tasks and background tasks, never on page load.
- Every HTTP endpoint of a client instance checks a signature or a token before acting; Stripe and Easyship webhooks are handled once by event id.
- Real-time screens (check-in, timetable places) refresh by client-side timer polling.
