---
title: "mb-2-subs-f-052-schema"
updated: "2026-12-19"
doc-id: "mb-9ddfedbb"
---
# mb-2-subs-f-052 — Schema

The tables this feature owns. Every table follows the rules and column types of [[[default:docs-platform/authoritative-schema]]](C:/dev/project-library-global/docs-platform/authoritative-schema.md).

## `member_content`
Content shown only to members of named plans. No row = public.

| Column | Type | Notes |
|---|---|---|
| `content_type` | string | `page` / `blog_post` / `file` / `course` |
| `page_id` | link → pages | |
| `blog_post_id` | link → blog_posts | |
| `file_id` | link → files | |
| `course_id` | link → courses | |
| `plan_ids` | links → membership_plans | Plans whose members may see it; at least one |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `courses`
An ordered series of members-only lessons; its access is its `member_content` row.

| Column | Type | Notes |
|---|---|---|
| `title` | string | |
| `slug` | string | Unique |
| `description` | string | Shown in the teaser |
| `image_file_id` | link → files | From the media library (f-029) |
| `status` | string | `draft` / `published` / `archived` |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `course_lessons`

| Column | Type | Notes |
|---|---|---|
| `course_id` | link → courses | |
| `title` | string | |
| `slug` | string | Unique within the course |
| `content` | string | Sanitised HTML, as f-030 stores posts |
| `video_url` | string | YouTube address; empty for none |
| `sort_order` | number | |
| `created_at` | datetime | |
| `updated_at` | datetime | |

## `lesson_progress`

| Column | Type | Notes |
|---|---|---|
| `lesson_id` | link → course_lessons | |
| `contact_id` | link → contacts | |
| `completed_at` | datetime | One row per lesson and contact |
| `created_at` | datetime | |

## `member_checkins`
Attendance. Append-only; a red result writes no row.

| Column | Type | Notes |
|---|---|---|
| `membership_id` | link → memberships | |
| `method` | string | `qr` / `manual` |
| `booking_id` | link → bookings | The booked class completed by the check-in |
| `checked_in_by_id` | link → users | |
| `checked_in_at` | datetime | |
| `created_at` | datetime | |

