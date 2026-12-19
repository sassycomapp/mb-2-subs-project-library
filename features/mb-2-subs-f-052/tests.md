---
title: "mb-2-subs-f-052-tests"
updated: "2026-12-19"
doc-id: "mb-710605c8"
---
# mb-2-subs-f-052 — Acceptance tests

Rule numbers are those of `scope.md`; groups are those of [[[default:test-suite/ts-catalogue]]](C:/dev/project-library-global/test-suite/ts-catalogue.md).

| Test | Starting state | Action | Passes when | Rule | Group |
|---|---|---|---|---|---|
| f-052-AT-01 | A post members-only for plan Gold; an active Gold member | Open the post | Full post shown | 1 | LG |
| f-052-AT-02 | Same post; a visitor | Open the post | Title, excerpt, Gold with price and Join; no content in the page source or server response | 1, 2 | SC |
| f-052-AT-03 | A Silver member | Open the Gold post | Teaser only | 1 | BR |
| f-052-AT-04 | A Gold member `past_due` after paid renewals | Open the post | Full post | 1 | BR |
| f-052-AT-05 | A Direct Debit joiner whose first payment failed (`past_due`, no paid charge) | Open the post | Teaser only | 1 | BR |
| f-052-AT-06 | A `cancelling` member before `ends_on` | Open the post | Full post; on `ended`, teaser only | 1 | LG |
| f-052-AT-07 | A `paused` member | Open a course lesson | Teaser only | 1 | BR |
| f-052-AT-08 | A member signed out in another tab while viewing | Reload | Teaser; nothing served from cache | 1 | SC |
| f-052-AT-09 | Members-only posts and public posts | Fetch `/blog/feed.xml` and `/blog` | Feed has no members-only post; list shows it with a lock | 3 | LG |
| f-052-AT-10 | A members-only page | Fetch its full view | `noindex` present; the sitemap lists its address | 3 | LG |
| f-052-AT-11 | A members-only PDF; an active member | Open it | 5-minute signed address; it fails after expiry | 4 | SC |
| f-052-AT-12 | Same file; a visitor guessing the R2 address | Request it | Refused | 4 | SC |
| f-052-AT-13 | 61 file opens by one member in an hour | Open again | `rate_limited` | 4 | SC |
| f-052-AT-14 | A course of 5 lessons; a member | Complete 3 lessons | Progress 3 of 5 in the course and My Content | 5 | LG |
| f-052-AT-15 | The same member | Complete the last 2 | `course_completed` fired once | 5 | IN |
| f-052-AT-16 | An active member's card | Scan at Check-in | Green "Welcome"; one check-in row `qr`; contact timeline entry | 6 | LG |
| f-052-AT-17 | A paused member's card | Scan | Red with "Paused"; no row | 6 | BR |
| f-052-AT-18 | A member booked on today's 18:00 class | Scan at 17:50 | Check-in linked to the booking; booking `completed` | 6 | IN |
| f-052-AT-19 | A card reissued by the member | Scan the old QR | "Card not recognised" | 6 | SC |
| f-052-AT-20 | A member checked in 20 minutes ago | Scan again | Shows the earlier check-in; no new row | 7 | BR |
| f-052-AT-21 | A member with no card on them | Check in by name | Check-in row `manual` | 6 | LG |
| f-052-AT-22 | A member asks for erasure | Run f-009 erasure | Their check-ins and lesson progress deleted | 7 | DM |
