---
title: "mb-2-subs-f-052-specification"
updated: "2026-12-24"
doc-id: "mb-fd228072"
---
# mb-2-subs-f-052 — Specification

Rule numbers are those of `scope.md`.

## 1. Behaviour

### 1.1 The access check (f-052.1)

1. `can_access(contact, item_type, item)` returns True when the item has no `member_content` row, or when the contact has a membership on a plan in the row's `plan_ids` whose status is `active` or `cancelling`, or `past_due` with at least one `membership_charges` row `paid` (f-051). It reads the rows at every call and caches nothing.
2. f-052 registers `can_access` with f-027 `register_access_guard(fn)`. Every public render of a page (f-027) and a post (f-030), every members-only file request and every course or lesson request calls it on the server.
3. A refused item renders its teaser: title, excerpt (or the page's SEO description), the plans in `plan_ids` that are `on_sale` with their price and Join button (f-050), and "Already a member? Sign in".

### 1.2 Members-only content (f-052.2)

1. Content & Website → Member content (Owner, Manager) lists the `member_content` rows; `set_members_only(item_type, item, plan_ids)` creates or changes a row and `make_public(item)` deletes it. The page editor (f-027) and the blog editor (f-030) show the same Members-only switch and plan picker.
2. A post that is members-only is listed on `/blog` with its title, excerpt and a lock mark; it is left out of `/blog/feed.xml`. A members-only page or post carries `robots` `noindex` on its full view and stays in the sitemap with its teaser (f-027 1.5).
3. Files: `start_member_file_upload(name, size, type)` (Owner, Manager) takes the same size limit and type allow-list as f-041's downloads, uploads straight from the browser to `downloads/{file_id}/` (f-008) and creates the `files` row of kind `download` and its `member_content` row. `open_member_file(file)` checks `can_access` and `check_rate("member_file:"+contact, 60, 1 hour)` (f-009), then returns a 5-minute f-008 `signed_url`.
4. Videos are embedded from YouTube addresses through f-029's video component; f-052 stores no video.
5. f-052 registers My Content with f-025 `register_portal_section("my_content", …)`: every item the member's plans include, with the member's course progress. The summary line is the count of new items in the last 30 days.

### 1.3 Courses (f-052.3)

1. Content & Website → Courses (Owner, Manager): `save_course`, `save_lesson` (title, text in the rich text editor of f-030, stored sanitised the same way, and a YouTube address), `order_lessons`, `publish_course`, `archive_course`. A course's access is its `member_content` row; every lesson inherits it, and a lesson has no address outside its course.
2. Routes `/members/courses/:slug` and `/members/courses/:slug/:lesson`, registered with f-027 `register_public_page(…, in_menu=False)`.
3. `mark_lesson_complete(lesson)` (the member) writes one `lesson_progress` row; `course_progress(contact, course)` returns lessons completed of total. Completing the last lesson fires `course_completed` (f-021 `register_event`, fields `course_id`; occurrence `{course_id}:{contact_id}`).

### 1.4 Membership card and check-in (f-052.4)

1. Membership Card (f-050's portal section) shows the member's name, plan, status and a QR code of `{domain}/c/{card_token}`; `card_token` is 32 random bytes, URL-safe, set when the membership is created. `reissue_card(membership)` (the member or a team member) replaces it, so a shared screenshot stops working.
2. Members → Check-in (every team member) reads the QR code with the device camera in the browser (`BarcodeDetector`, else a bundled QR reader through `anvil.js`). `check_in_by_token(token)` finds the membership; an unknown token answers "Card not recognised".
3. The screen shows the member's name, plan and status: green "Welcome" for access under 1.1 step 1, amber "Payment overdue" for `past_due` with access, red with the status in words otherwise. Only a green or amber result writes a `member_checkins` row (`method` `qr`, the user, the time); a red result writes nothing.
4. `check_in_by_name(query)` searches members by name and checks in the chosen one the same way (`method` `manual`).
5. A booking of that member today for a group service, `confirmed`, is completed through f-031 `complete_booking` and linked in `booking_id`. A check-in of the same membership within 60 minutes shows the earlier one and writes nothing.
6. Each check-in adds f-016 `add_contact_event(contact, "checkin", checkin, {plan}, user)`; f-052 registers `member_checked_in` with f-021 (fields `plan_id`; occurrence `{checkin_id}`).

### 1.5 Personal data

1. f-052 registers `lesson_progress` and `member_checkins` with f-009 `register_personal_data`, found by contact; erase mode `delete`. It registers `lesson_progress`.`contact_id` and `member_checkins`.`contact_id` with f-016 `register_contact_link`.

## 2. Server functions

| Function | Roles | Inputs | Result | Errors |
|---|---|---|---|---|
| `set_members_only`, `make_public`, `list_member_content` | Owner, Manager | Item, plans | Row | `not_found`, `limit_reached` |
| `start_member_file_upload` | Owner, Manager | Name, size, type | Upload address | `file_too_large`, `type_not_allowed` |
| `open_member_file` | Customer | File | Signed address | `no_access`, `rate_limited` |
| `save_course`, `save_lesson`, `order_lessons`, `publish_course`, `archive_course` | Owner, Manager | Course, lessons | Course | `limit_reached` |
| `get_course`, `get_lesson` | Public (teaser) / Customer | Slug | Course or lesson, or teaser | `not_found` |
| `mark_lesson_complete` | Customer | Lesson | Progress | `no_access` |
| `reissue_card` | Customer (own), team members | Membership | Card | — |
| `check_in_by_token`, `check_in_by_name` | Team members | Token or name | Result, check-in | `not_recognised` |

Server-only: `can_access` and its registration; the registrations of 1.2 to 1.5.

## 3. Data flow

| Data | Read | Written |
|---|---|---|
| `member_content` | `can_access`, teasers, My Content | Member content, page and blog editors |
| `courses`, `course_lessons`, `lesson_progress` | Course pages, My Content | Courses screens, the member |
| `member_checkins` | Contact timeline, f-051 dispute evidence, reports | Check-in |
| `memberships`, `membership_charges` (f-051) | `can_access`, check-in | f-051 |

## 4. Integrations

| Service | Use | When it fails |
|---|---|---|
| Cloudflare R2 (client's own, f-008) | Members-only files | `open_member_file` answers "File unavailable, please try again"; the item stays listed |
| YouTube (embed only) | Lesson and page videos | The page shows the video's place with its address |

## 5. Security

- The access check runs on the server at every request; content of a refused item never leaves the server.
- Files only through 5-minute signed addresses; card tokens random and replaceable; check-in screens for signed-in team members only.

## 6. Text and languages

Teasers in the business language; the check-in results and the card in the viewer's language (f-006); content in the business language.
