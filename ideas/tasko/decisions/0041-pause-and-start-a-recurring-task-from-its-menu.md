---
title: A recurring task is paused and started from its "…" menu; Start keeps a task already ahead
idea: tasko
lens: intelligence
kind: decision
status: draft
source: claude-opus-5.5 (claude-code)
evidence: weak
created: 2026-12-07
updated: 2026-12-07
inputs: ["./0024-recurring-tasks-run-on-a-schedule.md", "./0031-email-can-change-no-gantt-recurring-stop-in-menu.md", "./0012-division-leads-run-repeats-from-a-repeating-view.md", "../hacker/v2-f8-recurring-tickets.md"]
tags: [artifact, decision]
---

## Decision
A division lead pauses and starts a recurring task from its detail's "…"
menu, and Start never makes a second task for a date that already has one.
This extends the pause in [0024](./0024-recurring-tasks-run-on-a-schedule.md)'s
2026-12-01 amendment, and moves it out of the toolbar that
[0031](./0031-email-can-change-no-gantt-recurring-stop-in-menu.md) assumed.

- **Where.** The "…" menu reads **Pause** (or **Start** when paused),
  **Stop recurring**, **Delete**. The word is "Start", not "Resume", as
  the `recurring ! detail ! paused` frame draws ("Paused · no new tasks
  until started").
- **Who.** Only the division's leads see the menu. Members see the
  schedule and its state read-only (0024, amended).
- **Pause.** The schedule becomes Paused and stores `paused_at`; the cron
  makes nothing for it. Tasks already made stay as they are, open or not.
- **Start.** The schedule becomes Active again, with no catch-up:
  - if its latest task (not archived) is still ahead, that task stays the
    upcoming one and nothing is made;
  - otherwise it makes the next task at the first date after now;
  - or, if it has run out (end date or count), it ends instead.
- **Stop** still ends a schedule for good (0031). Pause is the one to undo.

## Context
The F8 tickets left Pause open until the owner settled it on 2026-12-07
("yes to all": Pause and Start in the "…" menu, no catch-up). The F8 demo
the same day then found Start making a second "Tue, Dec 8 · 10:30" task
beside the one the cron had already made (fixed in Tasko-API #123 and
Tasko-Flutter #197). 0024's "resuming sets `next_run_at` to the first step
after now" did not cover a task already waiting ahead.

## What each lens said
- **Hound:** no user input.
- **Hipster:** the frame puts Pause in the menu and labels the paused
  state "until started", so the button is Start.
- **Hacker:** Pause clears `next_run_at`, so Start has to look at the
  schedule's own tasks to find the upcoming one. One check in `runFrom`,
  which only Start uses; the fixture copies it.
- **Hustler:** not consulted.

## Options rejected
- **Catch up on Start** (make a task for each date missed while paused).
  Floods Home with overdue tasks nobody asked for; 0024 already ruled out
  catch-up for the cron.
- **Always make a task on Start.** That is the bug the demo found: two
  tasks for one date.
- **Pause as a toolbar button** (what 0031 assumed). The frames put it in
  the menu, and a menu item is harder to tap by mistake.

## How we will know we were wrong
- Leads pause and forget, and schedules sit paused for weeks. Then show
  paused ones first in the list, or remind the lead.
- Someone asks for the missed tasks after a pause. Then offer catch-up as
  a choice on Start, not as the default.

---
Part of [Tasko](../README.md)
