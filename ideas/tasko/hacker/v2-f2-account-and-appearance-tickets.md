---
title: v2 F2 tickets — Account and appearance, data → logic → presentation
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-03
updated: 2026-12-03
inputs: ["../decisions/0039-photos-show-where-set-email-change-signs-out-one-division.md", "./v2-plan-builds-ground-up.md", "./v2-domain-model.md", "./v2-stock-take-reshape-not-rewrite.md", "../decisions/0031-email-can-change-no-gantt-recurring-stop-in-menu.md", "../decisions/0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets build feature **F2, Account and appearance**, in what order,
on the finished foundation?

## Short answer
- Seven tickets: two data (`PATCH /me` for name and email; a profile
  photo), two logic (saving the profile, changing the photo), three
  presentation (My Account and Appearance against their frames, and the
  new Edit profile page). Change password was built in the foundation
  (v2-A4, v2-B7).
- The photo needs Cloudflare R2, which staging lacks (Tasko-API #87). It is
  split into its own data and logic tickets, so the rest of F2 doesn't
  wait on R2.
- Appearance exists and stays on the device (B30, B31). F2 only checks it
  against its frame.
- [0039](../decisions/0039-photos-show-where-set-email-change-signs-out-one-division.md)
  settles the rest: a photo replaces the initial everywhere it is set;
  changing the email signs you out; a user is in one division.

## Detail

Frames: `account ! main`, `account ! edit-profile-page`,
`account ! appearence-setting-page`, and `account ! change-password-page`
(done in v2-B7). Not in F2: the forced change of password (0037, v2-B6).

Variants already in the seed cover F2: Rangga's long name and email, Hana
who must change her password. Citra is in two divisions, which 0039 rules
out for now; v2-A9 moves the empty division's lead to Indra, its only
member. The photo ticket adds a user with a photo.

Demo: on staging as Mira, rename yourself and change your email, see the new
name on Home and the new initial on the nav bar, log out, and log in with the
new email (changing it signs you out, 0039). Switch Appearance to Light
and back.

### Data

| ID | What | Needs |
|---|---|---|
| v2-A9-SA | **`PATCH /me`** with `name` and `email`, either or both (0031). Name is trimmed and not empty; email is a valid address and unique among users regardless of case, else 409. Answers the new `/me`. A changed email ends every session of the user, this one too (0039); a name alone doesn't. Role and division can't be changed here ("Set by your admin"). In the seed, Indra becomes design's lead and Citra leaves it, so each user is in one division (0039) | v2-A4 |
| v2-A10-SA | **Profile photo:** `PUT /me/avatar` takes a JPG or PNG up to 5 MB into R2 (0019), as Media does; `/me` and every user payload (members, assignees, comments, notification actors) send a signed `avatar` link, or null (0039). A variant user with a photo. No removal: the frame has none | v2-A9, Tasko-API #87 (R2) |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B12-HL | **Save the profile:** a `ProfileCubit` holds the name and email as typed. Save is enabled when either changed and both are valid. Save calls `updateMe`: on success the session's user is the new one, and Home and the nav bar show it; if the email changed, the app signs out to login with the new email filled in (0039); a taken email shows under the field (409); any other failure keeps the form and toasts. Cancel drops the changes. On the fixture, whose `updateMe` makes the server's checks | v2-A9, v2-B2 |
| v2-B13-HL | **Change photo:** pick a JPG or PNG from the phone, refuse one over 5 MB before sending, upload, and show it on Edit profile and the nav bar. `UserAvatar` draws a user's photo wherever it is set, else the initial (0039) | v2-A10, v2-B12 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B14-AS | **My Account and Appearance against their frames**, with a widget test per variant in dark and light: the title, name and role in the one division (0039); PROFILE (Edit profile, Change password) and PREFERENCES (Appearance with its current choice); Log out; a long name. Appearance's three choices and its note. Restyles only where a variant shows a gap | v2-B12 |
| v2-B15-NS | **Edit profile** (`account ! edit-profile-page`), from My Account: the photo row, FULL NAME, EMAIL, ROLE AND DIVISION (read-only, "Set by your admin"), Cancel and Save changes. Widget tests per variant in dark and light: as loaded, edited, saving, email taken, an email change (signs out), a long name and email, and with a photo once v2-B13 lands | v2-B12 |

When the last of these merges, `PATCH /me` and the photo are live and
Account matches Frames v.2.

## What would change my mind
- If R2 stays off for long, v2-A10 and v2-B13 move after F3, and F2 ships
  without a photo; the initial stays.

## Open questions
- ~~**Where a photo shows**~~, ~~**changing the email without the
  password**~~ and ~~**which role shows**~~: settled by
  [0039](../decisions/0039-photos-show-where-set-email-change-signs-out-one-division.md).

---
Part of [Tasko](../README.md)
