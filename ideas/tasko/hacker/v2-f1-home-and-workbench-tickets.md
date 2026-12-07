---
title: v2 F1 tickets — Home and My Workbench, data → logic → presentation
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-03
updated: 2026-12-03
inputs: ["./v2-plan-builds-ground-up.md", "./v2-domain-model.md", "./v2-stock-take-reshape-not-rewrite.md", "../decisions/0029-clone-and-cancel-a-project.md", "../decisions/0033-home-shows-all-tasks-and-a-chip-per-project.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets build feature **F1, Home and My Workbench**, in what order,
on the finished foundation?

## Short answer
- Seven tickets: three data (variants for home, `/tabs` leaving cancelled
  projects out, notifications sending what they point at), two logic
  (the build and the listeners, moved onto the fixture), two presentation
  (the screens checked against the frames, and the new notifications
  sheet).
- Home and My Workbench were built in the old phase 3 (B38–B42), so most of
  F1 is checking them against the variants, not new code. 0029's rule (a
  cancelled project leaves home, the calendar and the counts) is kept by
  the server, in `/tabs`, not by the app.
- Notifications become a sheet from the bell, drawn from the old activity
  sheet, and a row opens what it is about
  ([0038](../decisions/0038-notifications-open-as-a-sheet-from-the-bell.md)).

## Detail

Frames: `home ! empty`, `home ! default`, `home ! scrolled-down`,
`home ! my-workbench`, and `home ! notifications-sheet` (today
`home ! activity-log-sheet`, redrawn in v2-B11 per 0038). Not in F1: the create menu and sheet (F4), the
project actions menu behind a long press (F3), task detail (F5).

Demo: log in to staging as Mira. Home shows the variants' calendar rings and
groups, chips for her projects without the cancelled one, and the workbench
card's counts; the bell opens her notifications, and a row opens its task.

### Data

| ID | What | Needs |
|---|---|---|
| v2-A6-DM | **Home variants** (rule 9) in `seed/variants.json`: calendar days that mix kinds (overdue + open, review only, done only, all four, a day with 4+ tasks); a task in each list group (overdue, today, tomorrow, later, no date) and done ones for "Completed (n)"; the four workbench counts for Mira (in progress, to review, due soon, overdue); Mira's notifications, read and unread. The seed script fills and exports notifications too. Staging is seeded again | v2-A5 |
| v2-A7-SA | **`/tabs` leaves cancelled projects out** (0029), so they never reach Home's chips, All Tasks, the calendar, the counts or My Tasks. The database keeps them; Media, Discussion and task detail still show them read-only through their own routes (owner, 2026-12-03) | v2-A3 |
| v2-A8-SA | **`GET /notifications` sends what a row points at**: `taskId` for a task notification, `projectId` for "added you to a project" (both are already stored in `data`) (0038) | v2-A4 |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B8-HB | **Home and Workbench build on the fixture.** `FixtureTasksApi` leaves cancelled projects out of `myTabs`, as `/tabs` does (A7), so the home tests see what the app will; `HomeCubit` needs no filter of its own. It answers notifications from the variants, with their targets. `home_cubit_test`, `workbench_test` and `notifications_test` move from the old fake to the fixture | v2-A6, v2-A7, v2-A8, v2-B2 |
| v2-B9-HL | **Home's listeners, checked on the fixture:** pick a chip, pick a day, fold and unfold the calendar, search, open "Completed", open a task, open My Workbench from the card, the bell (open, mark all read) and **a notification row: it opens the task's detail, or Home on the project's chip, and marks the row read** (0038; this one is new). They exist; this ticket moves their tests onto the fixture and fixes what the variants expose. One ticket, not one per action, because none of them is new | v2-B8 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B10-AS | **Home and My Workbench against the frames**, with a widget test per variant in dark and light (rule 8): every ring mix, each group, the Completed fold, the folded week, the workbench counts, the empty state, the skeleton and Retry. `home_view_test` moves to the fixture. Restyles only where a variant shows a gap | v2-B9 |
| v2-B11-NS | **The notifications sheet** (0038). First the frame: in FigCraft, `home ! activity-log-sheet` becomes `home ! notifications-sheet`, titled NOTIFICATIONS, with an unread mark and no place chips. Then the sheet from the bell, built to it, with widget tests per variant (read, unread, today, earlier, empty, Load more) in dark and light. The v1 notifications screen is deleted | v2-B9 |

When the last of these merges, the old fake loses its home and
notifications tests, and the v1 notifications screen is gone.

### After the demo

The demo ran on 2026-12-03, on the Android emulator against a local API
seeded from `seed/variants.json`. Staging's API was checked on its own
(login, `/tabs`, `/notifications`). Every step above held. What it turned
up, and the owner's calls on the build's open design questions, landed in
Tasko-Flutter #146:

- **The folded week is named by its Thursday** (ISO 8601). The week of
  Nov 30 – Dec 6 read November, from its Monday; it now reads December,
  and unfolding opens December.
- **The workbench card shows only when there is work:** some task is
  assigned to the viewer, is their personal one, or was created by them.
  Otherwise it hides, as `home ! empty` draws it.
- **Avatars are the nav bar's:** a white circle with a black initial by
  default, a blue circle with a white initial for the viewer (inverted in
  light). This replaces the slate and blue tints in rows, pickers and the
  notifications sheet; discussion keeps its colours. The frames' fixed
  light-blue avatars are now out of date.
- **Kept as built:** the "Search tasks" placeholder (the frame's pill is
  empty), and past-due reviews under TODAY, since a review isn't overdue
  ([0004](../decisions/0004-checkbox-goes-to-review-only-when-needed.md)).
- **Left as is:** a drag that starts on the calendar doesn't scroll Home;
  only one that starts on the list does.

## What would change my mind
- If the variants expose more broken behaviour than B9 can fix in one PR,
  B9 splits into one listener ticket per action, as the conventions say.

## Open questions
- ~~**Notifications screen**~~: settled by
  [0038](../decisions/0038-notifications-open-as-a-sheet-from-the-bell.md).
- ~~**Cancelled projects in `/tabs`**~~: the server leaves them out; one
  filter on the server instead of five in the app (owner, 2026-12-03). The
  database keeps them either way.
- ~~**Design calls from B10 and B11**~~: settled after the demo; see
  [After the demo](#after-the-demo) (owner, 2026-12-03).
- ~~**Frames:**~~ redrawn to match the build (owner, 2026-12-03; done
  2026-12-07): avatars bound to tokens, the viewer's `action/primary` with
  `text/on-color`, everyone else's `icon/default` with `surface/pure`
  (Discussion keeps its colourful ones); "Search tasks" in the pill.

---
Part of [Tasko](../README.md)
