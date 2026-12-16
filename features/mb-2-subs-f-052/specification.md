---
title: "mb-2-subs-f-052-specification"
updated: "2026-12-16"
doc-id: "mb-fd228072"
---
# mb-2-subs-f-052 — Specification

- One server function, `access_service.can_access(contact, item)`, decides every access: the contact has a membership in status `active` or `cancelling` on a plan named in the item's `member_content.plan_ids`. It runs on the server at every request (Hard Rule 4); the client side only hides what the server refuses.
- Members-only pages, blog posts, files and courses are each a `member_content` row. A non-member sees the item's title and the plans that include it, each with its Join button.
- Courses: `courses`, `course_lessons` (each lesson a page with text and video) and `lesson_progress`; a member marks a lesson complete, and the course shows the member's progress.
- Membership card: the portal shows a QR code holding the membership's `card_token`. The Check-in screen reads the code with the device camera, looks up the membership, shows the member's name, plan and status, and writes a `member_checkins` row; a booked class for that member today is marked attended. A team member can also check a member in by name.
- A paused, past-due-beyond-grace or ended membership fails the access check and the check-in shows its status in words and colour.
