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
inputs: ["./v2-plan-builds-ground-up.md", "./v2-stock-take-reshape-not-rewrite.md", "./v2-domain-model.md", "../decisions/0004-checkbox-goes-to-review-only-when-needed.md", "../decisions/0017-a-my-tasks-tab-gathers-the-users-tasks.md", "../decisions/0024-recurring-tasks-run-on-a-schedule.md", "../decisions/0030-v2-keeps-archive-and-proofs-can-be-files.md", "../decisions/0033-home-shows-all-tasks-and-a-chip-per-project.md", "../decisions/0036-a-task-that-needs-proof-has-one-named-reviewer.md", "../assets/tasko-figcraft.figcraft"]
tags: [artifact]
---

## Question
Which tickets build feature **F4, Create task**, in what order, on F3?

## Short answer
- Three tickets: one data (create takes a proof rule, and a task that
  needs proof gets its reviewer), one logic (the create sheet's cubit), one
  presentation (the create menu and sheet against their frames).
- The create sheet already exists in v2 (B43), with its tab picker, title,
  note and the due-date, priority, assignee and proof pickers. The stock-
  take keeps it. F4 checks it against the frames and fills two gaps the
  server has: it can't take a proof rule on create, and it doesn't set the
  reviewer that 0036 asks for.
- The existing seed covers F4 (leads with join dates, projects with and
  without a PIC, private tasks), so there is no variants ticket.
- Three calls are the owner's before tickets are filed; see
  [Open questions](#open-questions).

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
  the schedule (0024). See open question 3.

Not in F4: task detail, sub-tasks and submitting proof (F5); the recurring
schedule (F8).

Demo: as Mira, create a private task with a due time and High priority; it
shows on Home under its day. In tasko-web, create a task for Budi with an
Image proof: it shows in the list, Budi is told, and its reviewer is Ana,
the project's PIC (0036). As Ana in tech, create a division task with a
Link proof: its reviewer is Ana, tech's first lead by join date.

### Data

| ID | What | Needs |
|---|---|---|
| v2-A15-SA | **Create takes a proof rule and sets the reviewer** (0030, 0036). `POST /tabs/:kind/:id/tasks` takes `proofRule` (`image`, `file`, `link` or null) and an optional `reviewerId`. With a proof rule and no reviewer, the server fills in the default: the project's person-in-charge, or for a division task its first lead by join date (see open question 2 for a project with no PIC). A picked reviewer must be a member of the task's project or division. Without a proof rule, there is no reviewer. A private task refuses an assignee, a proof rule and a reviewer. The answer carries `proofRule` and `reviewerId` | v2-A14 |

### Logic

| ID | What | Needs |
|---|---|---|
| v2-B21-HL | **The create sheet's cubit, on the fixture.** `CreateTaskCubit` holds where it goes (private, a division or a project, as 0017 and 0033 list them), the title, the note, a due date with its time, the priority (Medium to start), the assignee (from the tab's members, "Me" first) and the proof rule (None to start). Changing the tab clears an assignee who isn't in the new one. Done is on once the title has more than spaces. Done creates it; the task shows on Home under its day and in its tab, and the assignee is told. A failure keeps the sheet and toasts. The fixture's `createTask` makes the server's checks and sets the default reviewer. Repeat follows open question 3 | v2-A15, v2-B2 |

### Presentation

| ID | What | Needs |
|---|---|---|
| v2-B22-AS | **The create menu and sheet against their frames**, with a widget test per variant in dark and light: the menu as a lead and as a member; the sheet for private (calendar and flag only), a division and a project; each picker (due date with time, priority, assignee with roles, proof type); a long title; what is picked so far; saving and a failure. Restyles only where a variant shows a gap | v2-B21 |

When the last of these merges, a task can be created anywhere the viewer
works, with its proof rule and reviewer, and the create sheet matches
Frames v.2.

## What would change my mind
- If the reviewer must be picked on create after all (open question 1),
  B21 and B22 gain a REVIEWER sheet, and the frames need it drawn first.

## Open questions
1. **Picking the reviewer on create.** 0036 says the creator can change the
   reviewer on create, but no create frame draws a reviewer picker.
   Proposal: on create, the server fills in the default reviewer, and the
   sheet shows it in the "what is picked" line ("Proof: Image · Reviews:
   Ana"). Changing it happens in task detail's edit (F5), which does draw
   one.
2. **A project with no person-in-charge.** 0036's project default is the
   PIC, and a project may have none (old-site and infra in the seed).
   Proposal: the project's owner reviews. There is always exactly one
   owner (0023).
3. **Recurring in the create sheet.** The division variant shows the
   repeat icon, the create menu has "New Recurring Task", and the
   recurring menu sheet is drawn under the create sheet. All of that is
   the schedule of 0024, which replaces the old repeat rule. Proposal:
   F4 hides the repeat icon and "New Recurring Task" until F8 builds the
   schedule, so nobody makes old-style repeats that F8 then has to
   migrate.

---
Part of [Tasko](../README.md)
