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
inputs: ["./v2-plan-builds-ground-up.md", "./v2-domain-model.md", "./v2-stock-take-reshape-not-rewrite.md", "../decisions/0031-email-can-change-no-gantt-recurring-stop-in-menu.md", "../decisions/0019-archiving-a-task-reuses-cancelled-date-and-media-files-live-in-r2.md", "../assets/tasko-figcraft.figcraft"]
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

## Detail

Frames: `account ! main`, `account ! edit-profile-page`,
`account ! appearence-setting-page`, and `account ! change-password-page`
(done in v2-B7). Not in F2: the forced change of password (0037, v2-B6).

Variants already in the seed cover F2: Rangga's long name and email, Citra
in two divisions, Hana who must change her password. The photo ticket adds
a user with a photo.

Demo: on staging as Mira, rename yourself and change your email, see the new
name on Home and the new initial on the nav bar, log out, and log in with the
new email. Switch Appearance to Light and back.

### Data

| ID | What | Needs |
|---|---|---|
| v2-A9-SA | **`PATCH /me`** with `name` and `email`, either or both (0031). Name is trimmed and not empty; email is a valid address and unique among users regardless of case, else 409. Answers the new `/me`. Role and divisions can't be changed here ("Set by your admin") | v2-A4 |
| v2-A10-SA | **Profile photo:** `PUT /me/avatar` takes a JPG or PNG up to 5 MB into R2 (0019), as Media does; `/me` and every user payload send a signed `avatar` link, or null. A variant user with a photo. No removal: the frame has none | v2-A9, Tasko-API #87 (R2) |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B12-HL | **Save the profile:** a `ProfileCubit` holds the name and email as typed. Save is enabled when either changed and both are valid. Save calls `updateMe`: on success the session's user is the new one, and Home and the nav bar show it; a taken email shows under the field (409); any other failure keeps the form and toasts. Cancel drops the changes. On the fixture, whose `updateMe` makes the server's checks | v2-A9, v2-B2 |
| v2-B13-HL | **Change photo:** pick a JPG or PNG from the phone, refuse one over 5 MB before sending, upload, and show it on Edit profile and the nav bar. `UserAvatar` draws the photo when a user has one, else the initial | v2-A10, v2-B12 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B14-AS | **My Account and Appearance against their frames**, with a widget test per variant in dark and light: the title, name and role; PROFILE (Edit profile, Change password) and PREFERENCES (Appearance with its current choice); Log out; a long name; Citra's role in two divisions. Appearance's three choices and its note. Restyles only where a variant shows a gap | v2-B12 |
| v2-B15-NS | **Edit profile** (`account ! edit-profile-page`), from My Account: the photo row, FULL NAME, EMAIL, ROLE AND DIVISION (read-only, "Set by your admin"), Cancel and Save changes. Widget tests per variant in dark and light: as loaded, edited, saving, email taken, a long name and email, and with a photo once v2-B13 lands | v2-B12 |

When the last of these merges, `PATCH /me` and the photo are live and
Account matches Frames v.2.

## What would change my mind
- If R2 stays off for long, v2-A10 and v2-B13 move after F3, and F2 ships
  without a photo; the initial stays.

## Open questions
- **Where a photo shows.** The frames draw one only on Edit profile and the
  nav bar. Should other people's photos replace their initials too (task
  rows, members, comments, notifications)? That puts `avatar` in every
  user payload, which v2-A10 assumes; say if it should stay on the viewer's
  own places only.
- **Changing the email needs no password.** The frame has no password field
  on Edit profile, and the session is the proof. Many apps ask for the
  current password before changing the login; say if Tasko should.
- **Which role shows** for someone in more than one division ("Manager
  @IT"). Home already shows one; F2 reuses its rule unless you want all of
  them listed.

---
Part of [Tasko](../README.md)
