---
title: "mb-2-subs-f-053-tests"
updated: "2026-12-24"
doc-id: "mb-378de318"
---
# mb-2-subs-f-053 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-053-AT-01 | A new client | Open the homepage | Studio layout in its order | 1 | LG |
| f-053-AT-02 | Studio with edited hero text | Change to Club | Club order; hero text kept | 1, 2 | LG |
| f-053-AT-03 | Pages → Homepage | Try to switch off Pricing | Not offered; optional sections switch off | 2 | BR |
| f-053-AT-04 | Three plans on sale, one retired | View the Pricing section | Three plans in `sort_order` with Join buttons; the retired plan absent | 3 | LG |
| f-053-AT-05 | A visitor in Germany; a GBP business | View Pricing | Prices in EUR as f-034 displays them | 3 | IN |
| f-053-AT-06 | No plan on sale | View the homepage | Pricing hidden | 3 | BR |
| f-053-AT-07 | Classes this week, one full | View the Timetable section | Next 7 days; places left; the full one marked Full | 3 | LG |
| f-053-AT-08 | An online class | Fetch the timetable data | No `call_link` in the response | 5 | SC |
| f-053-AT-09 | An About page in edit mode | Add a Pricing section | Shown on the About page after saving | 4 | LG |
| f-053-AT-10 | `/timetable` | Filter by one class and move a week on | Only that class; the next week shown | 5 | LG |
| f-053-AT-11 | `/timetable` open; a place booked elsewhere | Wait 60 seconds | Places left updated | 5 | IN |
| f-053-AT-12 | A request for 10 weeks | Call `get_timetable` | `invalid_range` | 5 | SC |
| f-053-AT-13 | Business language French | View the homepage defaults | Default texts in French | 1 | IN |
| f-053-AT-14 | A Staff member | Call `set_homepage_layout` | Refused | 2 | SC |
