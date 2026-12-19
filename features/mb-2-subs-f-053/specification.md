---
title: "mb-2-subs-f-053-specification"
updated: "2026-12-19"
doc-id: "mb-264be90c"
---
# mb-2-subs-f-053 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 Homepage layouts (f-053.1)

1. The values of `business_profile.homepage_template` (f-004) in Mybizz-Subs are `studio` (default), `club`, `community` and `retainer`. Each layout's section order, with the sections always shown marked *:

| Layout | Sections, in order |
|---|---|
| `studio` | hero*, timetable, pricing*, features, testimonials, gallery, cta, map, contact* |
| `club` | hero*, text, features, pricing*, gallery, testimonials, cta, map, contact* |
| `community` | hero*, video, features, pricing*, testimonials, cta, contact* |
| `retainer` | hero*, features, pricing*, testimonials, text, cta, contact* |

2. Pages → Homepage (f-027 1.2 step 3) shows the four layouts with a preview and the on/off switch of each optional section. Changing the layout rebuilds the order and keeps the content of every section by its type (f-027 1.2 step 2).
3. Each layout's default texts (hero heading, call to action) are phrase keys in the five languages (f-006), shown until the client edits them; sample content follows f-015.

### 1.2 Pricing and Timetable sections (f-053.2)

1. f-053 registers two section types with f-027 `register_section_type(type, feature, label_key, data_fn)`: `pricing` and `timetable`.
2. `pricing` data: f-050's plans `on_sale` in `sort_order`; for each, name, price in the visitor's currency as f-034 displays it, the interval, the joining fee and first period where set, what it gives (f-050 1.2), and the Join button to `/join/{slug}`. Section settings: the plans to show (all by default) and the heading. With no plan on sale the section is hidden (f-027 1.2 step 4).
3. `timetable` data: f-031 `group_sessions` `scheduled` in the next 7 days, in the business's time zone: day, start and end time, class name, teacher's name, location, and places left (`place_limit` − `places_taken`), each linking to `/services/{slug}/sessions`. Section settings: the classes to show and the heading. `call_link` is never sent to the browser.
4. Both sections can be added to any page from the section picker of edit mode (f-027 1.3).

### 1.3 Timetable page (f-053.3)

1. `/timetable` is registered with f-027 `register_public_page("/timetable", "f-053", title_fn, in_menu=True)` and shows 4 weeks, a week at a time, filterable by class, with "Full" for a session with no place left and "Cancelled" for a cancelled one.
2. Its data is read on the server at each request through `get_timetable(from, to, service_ids)`, which returns only public fields; the page refreshes its places every 60 seconds while open (Subs architecture reference, real-time screens).

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `get_pricing_section` | Public | Section settings, visitor country | Plans with display prices | — |
| `get_timetable` | Public | Dates (at most 4 weeks), classes | Sessions, public fields only | `invalid_range` |
| `set_homepage_layout` | Owner, Manager | Layout | Page sections | `invalid_layout` |

Server-only: the section type registrations and the route registration.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `business_profile.homepage_template` (f-004) | Home page | `set_homepage_layout` |
| `pages.components` (f-027) | Every page | Edit mode, `set_homepage_layout` |
| `membership_plans` (f-050), `group_sessions` (f-031) | Pricing and Timetable | Their features |

## 4. Integrations

None of its own.

## 5. Security

- Public functions return only public fields; no member, booking or call-link data leaves the server.
- Layout changes are the Owner's and Managers', audited (f-001).

## 6. Text and languages

Default section texts and the timetable's fixed words in the visitor's language (f-006); class and plan names in the business language.
