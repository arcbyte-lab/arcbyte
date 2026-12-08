---
title: A recurring task is a schedule that creates each task on its date, whether or not the last one is done
idea: tasko
lens: intelligence
kind: decision
status: adopted
source: claude-opus-5.5 (claude-code)
evidence: weak
created: 2026-11-30
updated: 2026-12-01
inputs: ["./0009-workspace-tasks-repeat-on-completion.md", "./0012-division-leads-run-repeats-from-a-repeating-view.md", "./0013-ended-repeats-stay-until-deleted.md", "../hacker/santian-rules-that-change-in-a-team-app.md", "../hacker/tasko-cloudflare-as-built.md", "../assets/sqlite-schema.sql"]
tags: [artifact, decision]
---

## Decision
"Repeat" becomes **recurring**. A recurring task is no longer a rule
stored on a task. It is a **schedule**, kept in its own row, that creates
tasks on fixed dates. Once adopted, this replaces the
finish-to-create model in [0009](./0009-workspace-tasks-repeat-on-completion.md),
and changes how [0012](./0012-division-leads-run-repeats-from-a-repeating-view.md)
and [0013](./0013-ended-repeats-stay-until-deleted.md) store their data.

**Words**
- **Recurring task:** the schedule. It holds a name, note, priority, proof
  rule, assignee, rule (every N days, weeks, months or years, with
  weekdays for weekly), a due time and an end (never, on a date, or after
  N times). One `recurring_tasks` row.
- **Occurrence:** one task the schedule created. It is an ordinary `tasks`
  row, linked by `tasks.recurring_task_id`.
- "Repeat" is not used in the UI any more. The toolbar icon keeps the
  `repeat` glyph, and its label becomes "recurring".

**Behaviour**
- **The schedule moves time forward, not the assignee.** Each occurrence
  is created on time. If last week's task isn't done, it stays open and
  goes overdue, and this week's task is created anyway.
- **There is always one upcoming occurrence.** Creating the schedule
  creates the first occurrence straight away (as in 0012). The next
  occurrence is created when the current one **comes due**. So the team
  always sees the next date, and never sees more than one future task.
- **A Cloudflare Cron Trigger runs the job.** Every 15 minutes it creates
  the next occurrence for each active schedule whose `next_run_at` has
  passed, then moves `next_run_at` on by one step. It skips steps that are
  already in the past, so there is no catch-up. Date maths stays on
  UTC+7.
- **Only workspace tasks, only leads.** The 0009 and 0012 limits stay: a
  schedule belongs to a division (`recurring_tasks.division_id`), and only
  that division's leads create, change, stop or delete it.
- **Change** edits the schedule. It affects occurrences created after the
  change. Ones already created keep their dates and fields.
- **Stop** sets the schedule to ended. Open occurrences stay as one-off
  tasks. Running out (the end date or count is reached) also ends it.
  Ended schedules stay listed until deleted (as in 0013).
- **Delete** deletes the schedule and any occurrence that is still
  `waiting`. Started and finished occurrences are kept and unlinked
  (`recurring_task_id` set to null).

**Schema** (one migration; the API copies the table it skipped)
- Copy `recurring_tasks` from `sqlite-schema.sql`, then:
  - add `"Ended"` to the `status` check;
  - add `ends_on date` and `ends_after integer`, plus `run_count integer`;
  - make `assignee_id` nullable, `on delete set null`, so a schedule
    survives a member leaving.
- Store the rule in the existing columns: `frequency` (`daily`, `weekly`,
  `monthly`, `yearly`), `schedule_days` (JSON: `{every, weekdays}`) and
  `due_time`. `schedule_day` is left unused.
- Copy `tasks.recurring_task_id`. It replaces `tasks.series_id`.
- Move each live `tasks.repeat` to a new schedule, and each
  `repeat_ended` to an ended one. Then drop `repeat`, `repeat_ended` and
  `series_id`, and delete `src/repeat.ts`'s finish hook.

## Context
On 2026-11-30 the owner asked to "rename to recurring; add schedule-driven
recurrence … there might be schema table needed to store the
'schedule'". 0009 named exactly this as its "how we'd know we were
wrong" signal: a weekly report that is due whether or not last week's was
done.

## What each lens said
- **Hound:** no user input.
- **Hipster:** H5 (repeat screen) and H8 (repeating view) need a rename
  pass, "repeat" → "recurring". H5 gets back an "at" row (the due time),
  because the schedule sets the time, not the first task's due date. The
  summary says "creates a task every week on Mon, due 17:00", not "when
  this task is done". In H8, a row's history can now show more than one
  open occurrence.
- **Hacker:** the schema already had this model; 0009 rejected it only
  because Tasko had no scheduled worker. Cron Triggers are built into
  Workers, so the worker is one `scheduled()` handler, not a new service.
  "Did they do it" still reads `status` and `completed_date` against
  `due_date`, now grouped by `recurring_task_id`.
- **Hustler:** not consulted.

## Options rejected
- **Keep both modes** (on completion and on schedule). Two paths for one
  feature, and the lead must choose between them for every task. Add it
  back only if a team asks for finish-to-create.
- **Create every future occurrence up front.** Breaks "after N times
  never" and clutters the tab with weeks of tasks.
- **Keep the rule on the task and add a schedule flag.** The rule would
  then live on whichever task is newest while the job reads it, which is
  the confusion 0013 had to fix with `repeat_ended`.

## How we will know we were wrong
- Teams pile up overdue occurrences nobody closes. Then add "skip" or
  auto-cancel the older open one.
- Someone wants the next task only after the last one is finished again.
- The 15-minute job is visibly late for "due at 09:00" tasks.

## Amended 2026-12-01
The owner adopted this decision in chat on 2026-12-01 and settled its open
questions. Frames v.2 draws a pause, so 0027 puts it in scope.

- **Pause.** A lead can pause a running schedule and resume it.
  - While it is paused (`status = Paused`), the job creates nothing. The
    occurrence already created stays.
  - Resuming sets `next_run_at` to the first step after now. Steps missed
    while paused are skipped, not caught up.
  - The list shows "paused since <date>", so the schedule stores
    `paused_at`.
- **No day after the 28th.** A monthly or yearly schedule can only use days
  1–28. The create and edit sheets offer nothing past 28, and the server
  refuses it. Every month has those days, so nothing ever needs clamping.
- **Who sees recurring.** Every member sees the Recurring tab in the nav
  bar, with its list and detail read-only. Only division leads create,
  edit, pause, resume or delete schedules (0012 kept for management;
  widened for viewing).

---
Part of [Tasko](../README.md)
