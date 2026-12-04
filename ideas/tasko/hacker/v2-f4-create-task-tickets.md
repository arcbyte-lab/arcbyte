---
title: v2 F4 tickets — Create task, data → logic → presentation
idea: tasko
lens: hacker
kind: spec
status: draft
source: claude-opus-5.5 (claude-code)
evidence: none
created: 2026-12-04
updated: 2026-12-04
inputs: ["../decisions/0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md", "./v2-plan-builds-ground-up.md", "./v2-stock-take-reshape-not-rewrite.md", "./v2-domain-model.md", "../decisions/0004-checkbox-goes-to-review-only-when-needed.md", "../decisions/0017-a-my-tasks-tab-gathers-the-users-tasks.md", "../decisions/0024-recurring-tasks-run-on-a-schedule.md", "../decisions/0030-v2-keeps-archive-and-proofs-can-be-files.md", "../decisions/0033-home-shows-all-tasks-and-a-chip-per-project.md", "../decisions/0036-a-task-that-needs-proof-has-one-named-reviewer.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets build feature **F4, Create task**, in what order, on F3?

## Short answer
- Three tickets: one data (create takes a proof rule, and reviewing
  follows [0040](../decisions/0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md)),
  one logic (the create sheet's cubit), one presentation (the create menu
  and sheet against their frames).
- The create sheet already exists in v2 (B43), with its tab picker, title,
  note and the due-date, priority, assignee and proof pickers. The stock-
  take keeps it. F4 checks it against the frames and fills the server's
  gap: it can't take a proof rule on create.
- **Who reviews changed** (0040, owner 2026-12-04, replacing 0036): no named
  reviewer. A project task is reviewed by its creator, the project's PIC or
  its owner; a division task by its creator or the division's admins and
  supervisors. The first decision counts, and self-review is allowed.
- The existing seed covers F4 (leads with join dates, projects with and
  without a PIC, private tasks), so there is no variants ticket.
- Recurring (the repeat icon, "New Recurring Task") is hidden until F8
  (owner, 2026-12-04).

## Detail

Frames (FigCraft, Frames v.2):
- `overlay ! create-menu`: New Project, New Task, New Recurring Task.
- `home ! create-task-sheet ! private`: where it goes ("Private"), New task,
  Add note, then calendar and flag, and Done.
- `home ! create-task-sheet ! division` and `! project`: the same, plus
  user (assignee) and paperclip (proof); a division lead also gets repeat.
- `… ! calendar-clicked ! due-date-picker-sheet`: DUE DATE, with a Time row.
- `… ! flag-clicked ! priority-options-sheet`: Low, Medium, High, Urgent.
- `… ! user-clicked ! assignee-options-sheet`: ASSIGNEE, Search members,
  "Me" first, each member's role under their name.
- `… ! paperclip-clicked ! proof-type-sheet`: PROOF TYPE: File, Image,
  URL link.
- `… ! recurring-clicked ! recurring-menu-sheet ! weekly` and `! monthly`:
  the schedule (0024): F8. F4 hides the repeat icon and "New Recurring Task"
  until then (owner, 2026-12-04).

Not in F4: task detail, sub-tasks and submitting proof (F5); the recurring
schedule (F8).

Demo: as Mira, create a private task with a due time and High priority; it
shows on Home under its day. In tasko-web, create a task for Budi with an
Image proof: it shows in the list, Budi is told. Budi finishes it to review, and Ana (the
PIC) or Mira (its creator and the owner) can approve it (0040). The create
menu shows no "New Recurring Task", and the sheet no repeat icon.

### Data

| ID | What | Needs |
|---|---|---|
| v2-A15-SA | **Create takes a proof rule; reviewing follows 0040** (0030, 0040). `POST /tabs/:kind/:id/tasks` takes `proofRule` (`image`, `file`, `link` or null); a private task refuses an assignee and a proof rule. Who may approve or reject: for a project task its creator, the project's PIC or its owner (the owner, not the project's creator: ownership moves by handover, 0023); for a division task its creator or the division's admins and supervisors. Each must still be a member. The first decision counts; a second one on a task no longer in review is refused, as today. `tasks.reviewer_id` (0036) goes unused: the seed drops `reviewer`, Duplicate stops copying it, and the task detail's `canReview` follows the new group | v2-A14 |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B21-HL | **The create sheet's cubit, on the fixture.** `CreateTaskCubit` holds where it goes (private, a division or a project, as 0017 and 0033 list them), the title, the note, a due date with its time, the priority (Medium to start), the assignee (from the tab's members, "Me" first) and the proof rule (None to start). There is no reviewer to pick (0040). The repeat icon is hidden, and "New Recurring Task" leaves the create menu, until F8 (owner, 2026-12-04). Changing the tab clears an assignee who isn't in the new one. Done is on once the title has more than spaces. Done creates it; the task shows on Home under its day and in its tab, and the assignee is told. A failure keeps the sheet and toasts. The fixture's `createTask` makes the server's checks, and its review rule follows 0040, as does the app's `canReview` | v2-A15, v2-B2 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B22-AS | **The create menu and sheet against their frames**, with a widget test per variant in dark and light: the menu as a lead and as a member (no "New Recurring Task"); the sheet for private (calendar and flag only), a division (no repeat icon until F8) and a project; each picker (due date with time, priority, assignee with roles, proof type); a long title; what is picked so far; saving and a failure. Restyles only where a variant shows a gap | v2-B21 |

When the last of these merges, a task can be created anywhere the viewer
works, with its proof rule and reviewer, and the create sheet matches
Frames v.2.

## What would change my mind
- If reviews stall because nobody in the group acts (0040's own test),
  a named reviewer comes back as a default, and B21 and B22 gain a
  REVIEWER sheet.

## Open questions
Settled by the owner on 2026-12-04:

1. ~~**Picking the reviewer on create**~~ and 2. ~~**a project with no
   person-in-charge**~~: replaced by a rule,
   [0040](../decisions/0040-a-task-is-reviewed-by-its-creator-or-the-managers-of-its-place.md).
   A project task is reviewed by its creator, the PIC or the owner; a
   division task by its creator or the division's admins and supervisors.
   The first decision counts, and self-review is allowed. There is no
   reviewer to pick.
3. ~~**Recurring in the create sheet**~~: hidden until F8 builds the
   schedule (0024), so nobody makes old-style repeats that F8 then has to
   migrate.

---
Part of [Tasko](../README.md)
