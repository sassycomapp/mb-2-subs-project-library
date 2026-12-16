---
title: "mb-2-subs-f-052-schema"
updated: "2026-12-16"
doc-id: "mb-9ddfedbb"
---
# mb-2-subs-f-052 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `member_content`
Content shown only to members of named plans (f-052).

| Column | Type | Notes |
|---|---|---|
| `content_type` | string | `page` / `blog_post` / `file` / `course` |
| `page_id` | link → pages | |
| `blog_post_id` | link → blog_posts | |
| `file_id` | link → files | |
| `course_id` | link → courses | |
| `plan_ids` | links → membership_plans | Plans whose members may see it |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `courses`
An ordered series of members-only lessons (f-052).

| Column | Type | Notes |
|---|---|---|
| `title` | string | |
| `slug` | string | Unique |
| `description` | string | |
| `status` | string | `draft` / `published` / `archived` |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `course_lessons`

| Column | Type | Notes |
|---|---|---|
| `course_id` | link → courses | |
| `page_id` | link → pages | The lesson's page, with its text and video |
| `sort_order` | number | |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `lesson_progress`

| Column | Type | Notes |
|---|---|---|
| `lesson_id` | link → course_lessons | |
| `contact_id` | link → contacts | |
| `completed_at` | datetime | |
| `created_at` | datetime | |

## `member_checkins`
Attendance (f-052). Append-only.

| Column | Type | Notes |
|---|---|---|
| `membership_id` | link → memberships | |
| `method` | string | `qr` / `manual` |
| `booking_id` | link → bookings | When the check-in is for a booked class |
| `checked_in_by_id` | link → users | |
| `checked_in_at` | datetime | |
| `created_at` | datetime | |

---

*End of `authoritative-schema`*
