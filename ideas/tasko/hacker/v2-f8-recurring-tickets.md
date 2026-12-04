---
title: v2 F8 tickets — Recurring, data → logic → presentation
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-04
updated: 2026-12-04
inputs: ["./v2-plan-builds-ground-up.md", "./v2-stock-take-reshape-not-rewrite.md", "./v2-f4-create-task-tickets.md", "../decisions/0009-workspace-tasks-repeat-on-completion.md", "../decisions/0012-division-leads-run-repeats-from-a-repeating-view.md", "../decisions/0013-ended-repeats-stay-until-deleted.md", "../decisions/0024-recurring-tasks-run-on-a-schedule.md", "../decisions/0031-email-can-change-no-gantt-recurring-stop-in-menu.md", "../decisions/0039-photos-show-where-set-email-change-signs-out-one-division.md", "../decisions/0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets build feature **F8, Recurring**, in what order, on F5?

## Short answer
- Seven tickets: four data (move the old repeat to schedules; recurring
  variants; the schedule routes; the cron that creates occurrences), one
  logic (Recurring on the fixture, and the create paths F4 hid), two
  presentation (the list and the create and rule sheets; the detail, edit,
  menu and an occurrence's detail).
- **This one is a rewrite, not gaps.** The stock-take marked it so: the
  app and API still run the old "repeat on finish" model (0009, 0012:
  `tasks.repeat`, `series_id`, `repeat_ended`, the finish hook, the
  `/divisions/:id/repeating` and `/series` routes and their screens).
  [0024](../decisions/0024-recurring-tasks-run-on-a-schedule.md) replaces
  it with a **schedule**: a `recurring_tasks` row that creates tasks on
  fixed dates, one upcoming occurrence at a time, by a Cron Trigger. The
  table already exists (migration 0009) but nothing uses it.
- Since F4, recurring is hidden (the repeat icon, "New Recurring Task").
  F8 brings both back, on schedules.
- Two calls are the owner's before tickets are filed; see
  [Open questions](#open-questions).

## Detail

Rules (0024, 0031, 0012, 0013, 0040):
- A schedule belongs to a division (workspace tasks only). Only the
  division's admins and supervisors create, change, stop or delete it.
- Creating it creates the first occurrence at once; the next is created
  when the current one comes due, even if it isn't done. No catch-up: past
  steps are skipped. Dates on UTC+7.
- Change applies from the next occurrence ("Changes apply from the next
  task. Tasks already created keep their dates and details.").
- Stop (in the "…" menu, above Delete) ends it: open occurrences stay as
  one-off tasks; it stays listed as Ended until deleted. Running out (an
  end date, or after N) ends it too.
- Delete removes the schedule and its waiting occurrences; started and
  finished ones are kept and unlinked.
- An occurrence is an ordinary task. Its reviewers are the schedule's
  creator and the division's leads (0040).

Frames (FigCraft, Frames v.2):
- `recurring ! setup-list ! schedule-rows` (with `create-recurring-sheet`):
  "5 ACTIVE · 1 ENDED", one row per schedule: the assignee, the name, "Dimas
  · Every weekday · next Thu, Oct 8", and "5 tasks", "Not started" or
  "Ended". The variants: every 2 weeks on Fri; "3 left"; "until Mar 1";
  "starts Tue, Jan 5" (Not started); "ended Sep 30".
- `recurring ! create-recurring-sheet`: the division, "New recurring task",
  Add note, "Every week on Mon · 09:00 · never ends", Done.
- `recurring ! detail`: the back pill (RECURRING), the name, "Every weekday
  · 09:00", the place, priority, "Next Thu, Oct 8, 09:00 · never ends", the
  assignee, reviewer and proof chips, the note, OCCURRENCES "5 tasks" (each
  date, code, who finished it and when, its status), "Stop recurring".
- `… ! more-menu` (Stop recurring, Delete); `… ! delete-confirm` ("Its 1
  waiting task is deleted too. The 4 finished tasks are kept. This can't
  be undone.").
- `… ! edit` with its rule, priority, assignee and proof sheets. The rule
  sheet: Every N (day, week, month, year), the weekdays, At, Starts, Ends
  (Never, On a date, After N occurrences), and a sentence ("Creates a new
  task every weekday at 09:00.").
- `… ! paused`: "Paused · no new tasks until started". See open question 1.
- `recurring ! occurrence ! task-detail` (and `! upcoming`): an occurrence
  is a task detail whose context strip names its schedule ("Standup notes ·
  Every weekday · 09:00 · @IT").
- `home ! create-task-sheet ! recurring-clicked ! recurring-menu-sheet !
  weekly` and `! monthly`: the create sheet's repeat icon opens the rule,
  and Done creates a schedule instead of a task.

Demo, on the local API: as Ana (tech's admin), open Recurring: active,
not-started and ended schedules. Create "Server backup check", every Monday
at 09:00, after 4: the first task shows on Home at once. Open "Standup
notes": its occurrences, newest first. Change its time; only the next task
moves. Run the cron (`wrangler dev --test-scheduled`): due schedules make
their next task. Stop one: its open task stays; it reads Ended. Delete one:
its waiting task goes, finished ones stay. As Mira (a member), the list
reads, with no create or menu (open question 2).

### Data

| ID | What | Needs |
|---|---|---|
| v2-A22-SA | **Move repeat to schedules** (0024). One migration: each live `tasks.repeat` becomes an Active `recurring_tasks` row (its fields, rule and next date), each `repeat_ended` an Ended one; `tasks.series_id` becomes `recurring_task_id`; then `repeat`, `repeat_ended` and `series_id` are dropped. The finish hook (`createNextOccurrence`), `assertCanRepeat`, `repeat` on create and edit, and the `/divisions/:id/repeating` and `/series` routes are removed; their tests go or move to A24 | v2-A21 |
| v2-A23-DM | **Recurring variants** (rule 9) in `seed/variants.json`: tech's schedules in every state the frames draw (daily on weekdays with five past occurrences; every 2 weeks on Fri; weekly with "3 left"; monthly "until" a date; one not started yet; one ended; open question 1's paused one), each with its occurrences (done, open, overdue); one in ops. The fixture is exported | v2-A22 |
| v2-A24-SA | **Schedule routes**, leads only for writes (0012): list a division's schedules with their next date, counts and state; one schedule with its occurrences, newest first; create (the first occurrence at once); change (from the next occurrence on); stop; delete (waiting occurrences deleted, the rest unlinked); and open question 1's pause and start. A task's detail names its schedule and rule. Reviewers follow 0040 | v2-A23 |
| v2-A25-SA | **The cron** (0024): a Cron Trigger every 15 minutes creates the next occurrence for each Active schedule whose `next_run_at` has passed, moves `next_run_at` on, skips steps in the past, and ends a schedule that has run out. The assignee is told. Date maths on UTC+7. Tested with `--test-scheduled` and unit tests on the date steps (weekdays, every N weeks, month ends, the year) | v2-A24 |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B32-HL | **Recurring on the fixture.** The fixture answers A24's routes and A25's step. Cubits for the list, the detail and the create and edit sheets: the rule sentence ("Every weekday · 09:00", "Every 2 weeks on Fri", "3 left", "until Mar 1", "starts Tue, Jan 5", "ended Sep 30"); create (the first task on Home at once); change from the next task; stop; delete; pause and start (open question 1); writes for leads only (open question 2). The create menu's "New Recurring Task" and the create sheet's repeat icon come back (hidden since F4) and make schedules. The old repeating cubits and screens go | v2-A25 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B33-AS | **The Recurring list and the create and rule sheets against their frames**, with a widget test per variant in dark and light: "n ACTIVE · n ENDED", each row's state, an empty division, a member's view; the create sheet from the tab and from the create sheet's repeat icon (weekly, monthly); the rule sheet (every N, weekdays, at, starts, ends never, on, after) and its sentence; loading and error | v2-B32 |
| v2-B34-AS | **The recurring detail, edit, menu and an occurrence's detail against their frames**, in dark and light: the header and chips, OCCURRENCES with each status, the next date or "never ends", paused (open question 1), ended; edit with its sheets and "Changes apply from the next task"; the "…" menu (Stop recurring, Delete) and the delete confirm with its counts; an occurrence's task detail with the schedule in its context strip | v2-B32 |

When the last of these merges, a division lead can set up work that
recurs on a schedule, see every occurrence, change, stop or delete it,
and the tasks appear on time whether or not the last one was done; the
screens match Frames v.2.

## What would change my mind
- If 15 minutes is too coarse for a due time (a 09:00 task appearing at
  09:14), the cron runs every 5 minutes; D1 cost is small either way.
- If teams need recurring tasks inside projects, 0024's "workspace only"
  is revisited with the owner.

## Open questions
1. **Pause.** `recurring ! detail ! paused` draws "Paused · no new tasks
   until started", and the table has a Paused status, but 0024 and 0031
   only have Stop, which ends a schedule for good. Proposal: build Pause
   and Start in the "…" menu: a paused schedule makes no new tasks and its
   open ones stay; Start picks up at the next date ahead, with no catch-up.
   The alternative is to drop the frame and keep Stop only.
2. **Who sees Recurring.** 0012 lets only a division's leads run
   schedules. Proposal: every member of the division sees the list and
   each schedule read-only (no create, edit or menu), so the team knows
   what's coming; leads change them. The alternative is a Recurring tab
   for leads only, with members seeing occurrences only on Home.

---
Part of [Tasko](../README.md)
