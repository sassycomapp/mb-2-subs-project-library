---
title: "mb-2-subs-f-052-scope"
updated: "2026-12-19"
doc-id: "mb-1322a174"
---
# mb-2-subs-f-052 — Scope

## Purpose

Gives each member exactly what the member's plan includes, for as long as the membership is in good standing: members-only pages, blog posts, files and courses, and entry at the door by membership card. Access follows the membership's status by itself (Subs Hard Rule 4).

## Parts

- .1 The access check
- .2 Members-only content
- .3 Courses
- .4 Membership card and check-in

## Rules

1. One check on the server decides every access, fresh at every request: the contact has a membership on a plan that includes the item, in status `active` or `cancelling`, or `past_due` after at least one paid charge. A `pending`, `paused` or `ended` membership, or a first payment that failed, gives no access. The browser only hides what the server refuses.
2. A page, blog post, file or course is made members-only by naming the plans that include it. A visitor without access sees the item's title, its excerpt and the plans that include it, each with its Join button; never the content.
3. Members-only items are left out of the RSS feed and of search engines' view of the content; their titles stay in the sitemap.
4. Members-only files are kept private in the client's own Cloudflare storage and opened only through a short-lived signed address after the check (decision 36). Lesson and page videos are the client's YouTube videos, embedded on the members-only page; an unlisted video can be watched by anyone given its address.
5. A course is an ordered series of lessons; a member marks each lesson complete, and the course shows the member's progress.
6. The membership card in the customer portal carries a QR code. A team member scans it at the door with the device camera, sees the member's name, plan and status in words and colour, and records the check-in; a member may also be checked in by name. A booked class that day is marked completed.
7. Every check-in is kept as attendance, with or without a booking. A second scan within an hour shows the first check-in and records nothing new.

## Limits

- No turnstiles, door locks or access hardware (Subs concept). No video hosting: videos stay on YouTube (decision 33). At most 2,000 members-only items and 100 courses of up to 200 lessons each.

## Depends on

- f-008 storage; f-009 personal data; f-016 contact timeline; f-021 events; f-025 customer portal; f-027 pages; f-029 media; f-030 blog; f-031 bookings; f-050 plans; f-051 memberships.
